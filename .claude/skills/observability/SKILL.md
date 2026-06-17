---
name: observability
description: Use this skill when working with logging, CloudWatch alarms, metric filters, structured log queries, or any monitoring/alerting concern. The infrastructure is already wired by Terraform — read this to understand what you already have and how to extend it.
---

# Skill: Observability

## 1. What is already wired

The `amplify` Terraform module provisions this observability infrastructure automatically. You do not need to create it — it exists from the first `terraform apply`.

### CloudWatch log group
```
/aws/amplify/{amplify_app_id}
```
Retention: 14 days. Every `console.log`, `console.error`, and structured log from the Next.js Lambda is routed here by the Amplify IAM role.

### Metric filters (namespace: `Forge/{project-name}-{env}`)
Two metric filters run continuously on the log group:

| Metric | Filter pattern | Fires when |
|---|---|---|
| `AppErrorCount` | `"level":"error"` | `@repo/logger` emits any `error`-level log |
| `Http5xxCount` | `"statusCode":5` | Any JSON log line contains `"statusCode":5xx` |

**These filters only match structured JSON.** `console.log("something went wrong")` produces unstructured text — the filters skip it entirely. This is why [[architecture]] section 4.4 mandates `@repo/logger` for all server-side logging.

### CloudWatch alarms
Two alarms watch those metrics over a 5-minute window:

| Alarm | Metric | Default threshold | Treat missing data |
|---|---|---|---|
| `{name}-app-error-rate` | `AppErrorCount` | `> 5` in 5 min | `notBreaching` |
| `{name}-http-5xx-rate` | `Http5xxCount` | `> 10` in 5 min | `notBreaching` |

`treat_missing_data = "notBreaching"` means periods with no log traffic (e.g. after deployment) do not trigger the alarm.

---

## 2. Structured logging with `@repo/logger`

Use `@repo/logger` for all server-side logging. It emits:
- **Development:** human-readable, coloured output
- **Production:** structured JSON matching the CloudWatch metric filter patterns

```typescript
import { createLogger } from "@repo/logger";

const logger = createLogger("invoice-service");   // appears as "service" in every line

// Info — normal events
logger.info({ invoiceId, userId }, "Invoice created");

// Warning — degraded but not failed
logger.warn({ attempt, maxAttempts }, "Retry attempt before giving up");

// Error — caught failures
logger.error(error, "Failed to send invoice email");
logger.error({ invoiceId, reason }, "Payment declined by processor");
```

JSON output shape in production:
```json
{
  "level": "error",
  "time": 1718000000000,
  "service": "invoice-service",
  "invoiceId": "clx...",
  "reason": "insufficient_funds",
  "msg": "Payment declined by processor"
}
```

`"level":"error"` in this output is what the `AppErrorCount` metric filter matches.

### Service naming convention
Name the logger after the module, not the file. One logger per service file:
- `createLogger("api-invoices")` in `app/api/invoices/route.ts`
- `createLogger("invoice-service")` in `lib/services/invoice.ts`
- `createLogger("cron")` in `app/api/cron/route.ts`

Do not pass the full file path — the service name appears in every log line and must be short and searchable.

---

## 3. Querying logs in CloudWatch Logs Insights

### Finding your Amplify app ID

```bash
# From the monorepo root
cd terraform/envs/dev && terraform output amplify_app_id
# Returns something like: d1abc123xyz
# Your log group is: /aws/amplify/d1abc123xyz
```

Alternatively, the app ID appears in the Amplify Console URL:
`https://eu-west-1.console.aws.amazon.com/amplify/apps/<app_id>/...`

Navigate to: **AWS Console → CloudWatch → Logs Insights → select `/aws/amplify/{app_id}`**

### Useful queries

**All application errors in the last hour:**
```
fields @timestamp, service, msg, @message
| filter level = "error"
| sort @timestamp desc
| limit 50
```

**All 5xx responses:**
```
fields @timestamp, statusCode, msg, @message
| filter statusCode >= 500
| sort @timestamp desc
| limit 50
```

**Error rate by service (last 24h):**
```
fields @timestamp, service, level
| filter level = "error"
| stats count() as errorCount by service
| sort errorCount desc
```

**Find errors for a specific user or resource:**
```
fields @timestamp, service, msg, userId, invoiceId
| filter level = "error" and userId = "clx_user_id_here"
| sort @timestamp desc
```

**Slow Lambda cold starts (start duration > 2s):**
```
filter @type = "REPORT"
| fields @duration, @initDuration, @memorySize
| filter @initDuration > 2000
| sort @initDuration desc
```

---

## 4. Adding a custom metric filter

When you need to track a specific business event as a CloudWatch metric (e.g. "number of failed payment attempts"), add a metric filter to the `amplify` Terraform module:

```hcl
# In terraform/modules/amplify/main.tf
resource "aws_cloudwatch_log_metric_filter" "payment_failures" {
  name           = "${var.name_suffix}-payment-failures"
  log_group_name = aws_cloudwatch_log_group.amplify_app.name
  pattern        = "\"event\":\"payment_failed\""

  metric_transformation {
    name      = "PaymentFailureCount"
    namespace = "Forge/${var.name_suffix}"
    value     = "1"
  }
}
```

Then emit the matching log line in your service:
```typescript
logger.info({ event: "payment_failed", invoiceId, reason }, "Payment failed");
```

The metric filter matches against the JSON string representation of your log line, so filter patterns are JSON substring matches. Use double-escaped quotes: `"\"key\":\"value\""`.

---

## 5. Adding a CloudWatch alarm

To alert on a custom metric:

```hcl
# In terraform/modules/amplify/main.tf
resource "aws_cloudwatch_metric_alarm" "payment_failure_rate" {
  alarm_name          = "${var.name_suffix}-payment-failure-rate"
  alarm_description   = "More than 3 payment failures in 5 minutes"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = "PaymentFailureCount"
  namespace           = "Forge/${var.name_suffix}"
  period              = 300
  statistic           = "Sum"
  threshold           = 3
  treat_missing_data  = "notBreaching"
  alarm_actions       = var.alarm_sns_arn != null ? [var.alarm_sns_arn] : []
}
```

Pass `alarm_sns_arn` from the calling env module if you want SNS notifications. The default scaffold leaves `alarm_actions = []` (alarm fires but no notification is sent) — wire an SNS topic when you're ready for paging.

---

## 6. Alarm thresholds — defaults and when to change them

The default thresholds (`AppErrorCount > 5`, `Http5xxCount > 10` in 5 minutes) are conservative starter values. Tune them after you understand your baseline:

- **Too low:** alarm fires during normal load spikes or deployments (deployment always produces some transient errors as the Lambda cold-starts)
- **Too high:** real incidents go undetected for too long

Variables `var.error_alarm_threshold` and `var.http_5xx_alarm_threshold` in `terraform/modules/amplify/variables.tf` control these. Override them from the env module:

```hcl
# In terraform/envs/prod/main.tf
module "amplify" {
  # ...
  error_alarm_threshold   = 10   # stricter in prod
  http_5xx_alarm_threshold = 20
}
```

---

## 7. Common failures

### Alarm fires immediately after every deploy
**Symptom:** `app-error-rate` alarm triggers within minutes of every Amplify deployment, even when the app is healthy.
**Why:** Lambda cold-start creates a brief window where Amplify emits internal status messages that may match the `"level":"error"` pattern, or the new Lambda processes a burst of queued requests before warming up. The default `treat_missing_data = "notBreaching"` prevents quiet periods from alarming, but a burst of legitimate cold-start errors can cross the threshold.
**Fix:** Raise `error_alarm_threshold` in `terraform/envs/prod/main.tf` for the prod module, or extend the `evaluation_periods` to 2 so the alarm requires the threshold to be exceeded in two consecutive 5-minute windows.

### `AppErrorCount` is always zero despite real errors in the app
**Symptom:** The metric stays flat at zero even when you can see error-level logs in CloudWatch Logs.
**Why:** The metric filter matches `"level":"error"` as a JSON substring. If the logger emits a different level string (e.g. `"level":"err"` from a pino shorthand, or `"level":50` as a numeric value), the filter never matches.
**Fix:** Check the raw log output in CloudWatch Logs Insights: `fields @message | limit 10`. Confirm the JSON contains `"level":"error"` (lowercase string, not a number). If using `createLogger` from `@repo/logger`, this is handled correctly — the issue is likely a `console.error` call that produces unstructured text.

### "Log group not found" in CloudWatch Logs Insights
**Symptom:** The log group `/aws/amplify/{app_id}` does not appear in the log group selector.
**Why:** Either Terraform has not been applied yet (log group is created by `terraform apply`), or the Amplify app has never received a request (the Lambda hasn't initialised and produced any logs yet).
**Fix:** Run `terraform apply` in `terraform/envs/dev` to ensure the log group exists. Then trigger an Amplify build and make at least one request to the deployed URL. The log group will appear within 1–2 minutes of the first Lambda invocation.

---

## 8. Do not

| Antipattern | Why |
|---|---|
| Use `console.log` for application errors | `console.log` produces unstructured text; the `AppErrorCount` metric filter matches only `"level":"error"` in JSON — your error is invisible to alarms |
| Log PII (email, name, payment info) in any field | CloudWatch Logs has a 14-day retention; PII in logs creates a compliance exposure and cannot be selectively deleted |
| Add a metric filter without a matching `createLogger` call | A filter that never matches produces a flat zero line in CloudWatch — indistinguishable from "working correctly" vs "no logs arriving" |
| Change `treat_missing_data` to `breaching` on the error alarm | Deployments create a quiet period as the new Lambda cold-starts; `breaching` would fire the alarm on every deploy |
| Create metric filters outside the `amplify` Terraform module | Log group ARN and namespace must match what Terraform owns; hand-creating them causes Terraform to plan a destroy on the next apply |
