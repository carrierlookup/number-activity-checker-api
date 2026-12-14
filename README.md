# Number Activity Check API | CarrierLookup

Check whether phone numbers are active. Each number returns activated true or false. This is the official CarrierLookup example repository for synchronous single and multi checks (up to 100 numbers per request) and asynchronous bulk file tasks, with runnable clients in seven languages.

- **API documentation:** https://carrierlookup.online/api-docs
- **API base URL:** `https://api.carrierlookup.online`
- **Authentication:** `X-API-Key` header
- **Get an API key:** https://carrierlookup.online/register?utm_source=github&utm_medium=referral&utm_campaign=carrierlookup_number-activity-checker-api
- **Pricing:** https://carrierlookup.online/pricing

Here `activated` describes activity. The result provides no timestamp, frequency or observation window. Use [number validation](https://github.com/carrierlookup/phone-number-validation-api) for the separate validity signal.

## Products in this repository

| Product | Code | How it runs | Input | Product page |
|---|---|---|---|---|
| Number Activity Check | `number_activity` | Synchronous (single or multi) | phone number (E.164) | https://carrierlookup.online/products/number_activity |
| Number Activity | `number_activity_batch` | Bulk file task | phone number (E.164) | https://carrierlookup.online/products/number_activity |

## Number Activity Check (`number_activity`)

Check whether phone numbers are active. Each number returns activated true or false.

### Single check — `POST /api/v1/check`

```bash
curl -X POST "https://api.carrierlookup.online/api/v1/check" \
  -H "X-API-Key: sk_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{ "service_type": "number_activity", "identifier": "+15125550173" }'
```

**Active**

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "number_activity",
    "identifier": "+15125550173",
    "activated": true
  }
}
```

**Inactive**

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "number_activity",
    "identifier": "+15125550105",
    "activated": false
  }
}
```

| Field | Type | Description |
|---|---|---|
| `activated` | boolean | true: the number is active; false: not active. Same column as the bulk activity file. |

### Multi check — `POST /api/v1/batch-check`

Send 1–100 numbers with one `service_type`. Results keep the input order and each item is billed on its own.

```bash
curl -X POST "https://api.carrierlookup.online/api/v1/batch-check" \
  -H "X-API-Key: sk_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{ "service_type": "number_activity", "identifiers": ["+15125550173", "+15125550105", "12345"] }'
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "number_activity",
    "total": 3,
    "succeeded": 2,
    "failed": 1,
    "results": [
      {
        "identifier": "+15125550173",
        "exists": true,
        "activated": true
      },
      {
        "identifier": "+15125550105",
        "exists": true,
        "activated": false
      },
      {
        "identifier": "12345",
        "exists": false
      }
    ]
  }
}
```

| Field | Type | Description |
|---|---|---|
| `identifier` | string | Valid numbers are normalized to E.164. Invalid numbers retain the submitted value and return exists: false. |
| `exists` | boolean | Whether this number produced a result. false means the format was invalid, the result was undetermined, or the check failed; when false, none of the fields below are present. |
| `activated` | boolean | true: the number is active; false: not active. Same column as the bulk activity file. |

`exists: false` means the item has no result (invalid format, undetermined or failed). Never read it as a negative answer.

## Number Activity (`number_activity_batch`)

Get an activity signal for each number with Bulk check. Combine the true/false results with your own interaction records to review audience groups and follow-up priorities.

| Code | Entries per task | Minimum billable |
|---|---|---|
| `number_activity_batch` | 1–500,000 | 500 |

When a task has billable results, at least the minimum billable count is charged (0 = only the billable results). A task with no billable results is refunded in full.

### Submit a task — `POST /api/v1/bulk-tasks`

```bash
curl -X POST "https://api.carrierlookup.online/api/v1/bulk-tasks" \
  -H "X-API-Key: sk_your_api_key" \
  -F service_type=number_activity_batch \
  -F country=US \
  -F file=@numbers.txt
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "id": "3f9c2a7d8e4b4c1a9f0e6b2d5c8a7e13",
    "product": "number_activity_batch",
    "status": "processing",
    "country": "US",
    "submitted_lines": 509,
    "total": 509,
    "invalid_cnt": 0,
    "no_code_cnt": 0,
    "other_country_cnt": 0,
    "duplicate_cnt": 0,
    "preparing": true,
    "created_at": "2026-09-08T09:30:00Z"
  }
}
```

`country` is required and must come **before** `file` in the multipart body. Every number must carry its country code and belong to that country; other rows are left out and not charged.

### Check the task — `GET /api/v1/bulk-tasks/{id}`

```bash
curl "https://api.carrierlookup.online/api/v1/bulk-tasks/TASK_ID" \
  -H "X-API-Key: sk_your_api_key"
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "id": "3f9c2a7d8e4b4c1a9f0e6b2d5c8a7e13",
    "product": "number_activity_batch",
    "status": "success",
    "country": "US",
    "submitted_lines": 509,
    "total": 500,
    "invalid_cnt": 3,
    "no_code_cnt": 0,
    "other_country_cnt": 0,
    "duplicate_cnt": 6,
    "preparing": false,
    "success_cnt": 495,
    "failure_cnt": 5,
    "result_url": "https://…/result.csv",
    "created_at": "2026-09-08T09:30:00Z"
  }
}
```

`status` is `processing`, `success` or `failed`. Poll no more often than every 30 seconds; when it is `success`, download `result_url`.

**Result columns**

| Column | Example | Description |
|---|---|---|
| `identifier` | 15125550173 | The submitted number as plain digits with the country code, no plus sign or spaces (e.g. 15125550173), used to write the activity result back to a list, customer or lead record. It provides matching and traceability only; it does not include activity time, frequency or interaction details. |
| `activated` | true | The activity decision returned by this service: true is a match and false an explicit negative. No activity date, count or time window is provided. Interpret it alongside your own interaction records; it does not predict a response. |

## Limits, timeouts and errors

- **5 requests in flight per user.** Single and multi checks share this limit; a multi request counts as one request. Only one multi check per account runs at a time.
- **Timeouts:** 60 seconds for a single check, 300 seconds for a multi check. A timed-out multi check fails as a whole and is refunded in full.
- Undetermined results return HTTP `422` with code `42200` and are not charged.
- **Bulk files:** `.txt` or `.csv`, one identifier per line, up to 20 MB. An optional `Idempotency-Key` header (up to 128 characters) returns the original task when a submit is replayed.
- Unused reserved balance is refunded when a task settles.
- `GET /api/v1/balance` returns the balance in USD micros (`data.balance_micros`, 1,000,000 = USD 1).

| Code | Meaning |
|---|---|
| `40000` | Unsupported service type or conflicting request fields |
| `40001` | Invalid JSON body |
| `40002` | Invalid number |
| `40100` | Missing or invalid API key |
| `40200` | Insufficient balance |
| `42200` | The number could not be determined at this time; no data, not charged |
| `42900` | A usage quota is exhausted, or there are too many unfinished orders |
| `42901` | All five in-flight slots are busy, or a multi check is already running; not charged, honor `Retry-After` |
| `50303` | At capacity right now; not charged, retry after `Retry-After` seconds |
| `50400` | Did not finish within its timeout; not charged |
| `50300` | Validation service maintenance |

Do not blindly repeat a request after an uncertain client-side timeout; check your balance or task first.

## Runnable examples in seven languages

Every client reads the key from `CARRIERLOOKUP_API_KEY` and supports `MODE` = `single`, `batch`, `bulk`.

| Language | Folder | Run |
|---|---|---|
| Python | [`examples/python`](examples/python) | `python3 client.py` |
| Node.js | [`examples/nodejs`](examples/nodejs) | `node client.js` |
| Go | [`examples/go`](examples/go) | `go run .` |
| Java | [`examples/java`](examples/java) | `java Client.java` |
| C# | [`examples/csharp`](examples/csharp) | `dotnet run` |
| PHP | [`examples/php`](examples/php) | `php client.php` |
| Shell / curl | [`examples/shell`](examples/shell) | `./client.sh` |

`examples/numbers.txt` contains reserved example identifiers that only show the file format. Use your own authorized list.

## Frequently asked questions

### How should I handle `exists: false` in a synchronous list?

The item has no determined result. Only read `activated` when `exists` is true. Keep missing results separate from an explicit false value.

### What does the minimum billable count mean?

If a task has billable results, at least the product's minimum is charged. A task with no billable results is refunded in full.

### Where is the price?

See the [CarrierLookup pricing page](https://carrierlookup.online/pricing). This repository does not hard-code prices.

## Official resources and responsible use

- Documentation: https://carrierlookup.online/api-docs
- Registration: https://carrierlookup.online/register?utm_source=github&utm_medium=referral&utm_campaign=carrierlookup_number-activity-checker-api
- Pricing: https://carrierlookup.online/pricing
- OpenAPI contract: [`openapi.yaml`](openapi.yaml) · Machine-readable facts: [`product.json`](product.json) · [`llms.txt`](llms.txt)
- License: [MIT](LICENSE) for the sample code

Process only identifiers you are authorized to check and follow applicable privacy laws and platform terms.

---

*Last reviewed: 2026-12-14 · Maintained by CarrierLookup.*
