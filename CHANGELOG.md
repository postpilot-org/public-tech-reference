# `public-tech-reference` Changelog

_The following sections summarize the changes made throughout this project (by topic) and include the approximate date_
_each of the changes were made._

## `Data Ingestion Guide`

### [12/04/2026]

* Adds `Deletion Requests: Customers and Orders` documentation (`deletions/` folder, `customers-deletions_*.jsonl` and `orders-deletions_*.jsonl`).
* Adds `Bucket Folders and File Processing` to `Data Exchange via Amazon S3`, and the `deletions/` upload paths to the example IAM role.
* Adds deletion request skip rules to `Validation Rules`. Readme updates to link the new page.

### [06/22/2026]

* Adds `Data Ingestion FAQ` section to address common customer issues.

### [05/05/2026]

* Adds `Customers Schema` documentation.
* Adds `Orders Schema` documentation.
* Readme updates to include links to new schema documentation and example scripts.

### [04/28/2026]

* Adds `Data Exchange via Amazon S3` documentation.
* Adds Ruby/Python example scripts for S3 file uploads via AWS cross-account configuration.
* Adds Ruby/Python example scripts for S3 file uploads via GCP ServiceAccount OIDC federated identity.

## `Handwrite.io API`

### [07/07/2026]

* Adds `Handwrite.io API` reference, covering the `handwriting`, `stationery`, `send`, and `order` endpoints.
* Includes the `Handwrite.io API` Postman collection under `handwrite-api/resources/`.
* Root `README.md` updated to link to the new API reference.

## `Customer Data & Targeting API`

### [05/06/2026]

* Adds `Customer Data & Targeting API` reference, covering the `api_email_contact`, `api_full_contact`, and
  `shopify_customer_event` endpoints, plus the legacy `send_to_customer` flow trigger.
* Includes the `PostPilot — Customer Data & Targeting` Postman collection under
  `customer-data-api/resources/`.
* Root `README.md` updated to link to the new API reference.
