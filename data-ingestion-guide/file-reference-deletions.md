<!-- markdownlint-disable no-duplicate-heading -->
# Deletion Requests: Customers and Orders

Use a deletion file to ask PostPilot to remove a customer or an order from our platform. There are two file types,
one per record type. They follow the same pattern: upload to the `deletions/` folder in your S3 bucket, one request per
line.

A deleted record is permanently excluded from PostPilot data. A deleted customer's orders are excluded as well. A deleted
record is not restored if it appears again in a later customer or order file.

## Which file to use

| To delete | Upload to | File name |
|---|---|---|
| Customers (and all of their orders) | `deletions/` | `customers-deletions_YYYYMMDD_HHMMSS.jsonl` |
| Individual orders (the customer stays) | `deletions/` | `orders-deletions_YYYYMMDD_HHMMSS.jsonl` |

* Do not put deletion requests in your `customers/` or `orders/` files.
* Deleting a customer already covers that customer's orders, so you don't need to send an order deletion for them.

## Where to upload

```text
s3://postpilot-data-feed-{PP_CUST_ID}/deletions/customers-deletions_YYYYMMDD_HHMMSS.jsonl
s3://postpilot-data-feed-{PP_CUST_ID}/deletions/orders-deletions_YYYYMMDD_HHMMSS.jsonl
```

* Name each file with the UTC date and time of the upload, e.g. `customers-deletions_20261204_101500.jsonl`. A file name
  that was already used replaces the earlier file, so its deletions may never be applied.
* Use the same folder layout for every file. After access is verified, PostPilot's transfer job moves files from your
  bucket for processing, keeping the folder.

## File format

* JSONL (one JSON object per line), UTF-8, built with a JSON serializer.
* Max file size: 1 GB.
* Each line is one deletion request.

### Customer deletion record

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | ✅ Required | The customer `id` used in your customer file. Must match exactly. |
| `deleted_at` | string | ✅ Required | ISO 8601 date-time with timezone, for example `2026-12-04T10:15:00Z` or `2026-12-04T03:15:00-07:00`. The time the deletion was requested. |

```jsonl
{"id":"cust_1001","deleted_at":"2026-12-04T10:15:00Z"}
{"id":"cust_1002","deleted_at":"2026-12-04T10:16:00Z"}
```

### Order deletion record

| Field | Type | Required | Notes |
|---|---|---|---|
| `id` | string | ✅ Required | The order `id` used in your order file. Must match exactly. |
| `deleted_at` | string | ✅ Required | ISO 8601 date-time with timezone, as for customers. |

```jsonl
{"id":"order_90001","deleted_at":"2026-12-04T10:15:00Z"}
{"id":"order_90002","deleted_at":"2026-12-04T10:16:00Z"}
```

Any other fields on a line are ignored.

## What happens after upload

1. PostPilot checks each line. A line is rejected if `id` is missing or empty, or if `deleted_at` is missing or is not a
   valid ISO 8601 date-time with a timezone. Rejected lines are logged and do not stop the rest of the file.
2. Valid deletions are applied on the next hourly data refresh. Expect the record (and, for a customer, their orders)
   to be excluded from PostPilot data within about 70 minutes of the file being processed.
3. The deletion is permanent. Uploading the same record again does not restore it.
4. A deletion for an `id` that PostPilot has not seen yet is still recorded, so a later upload of that record is
   excluded.

## Rules

* Deletions are scoped to your company. The same `id` used by another company is not affected.
* Sending the same deletion more than once is safe. Only the earliest `deleted_at` is kept.
* `id` values must follow the rule in [Validation Rules](validation-rules.md#other-checks): no personal data.
* Deletions cannot be reversed through these files. If a record was deleted by mistake, contact PostPilot support.
* `deleted_at` is the time you want recorded. It doesn't need to match the time you upload the file.

## Retention

Deletion files stay in your S3 bucket under the same 90-day policy as customer and order files. PostPilot keeps the
processed deletion record for as long as it's needed to keep the deletion in effect.
