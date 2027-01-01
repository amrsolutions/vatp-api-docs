# Changelog

All notable changes to VatPortal API are documented here.

## [9.2] - 2026-12-30

Updates the [download from e-taxes](./download-from-etaxes.md). **Check your integration against the points marked with ⚠️.**

### Changed
- ⚠️ **Send only one filter of each pair:** `inc_status` or `exc_status`, and `inc_kinds` or `exc_kinds`. The documentation used to say that `inc_` overrides `exc_`. Sending both returns error `21`.
- ⚠️ **`deleted`, `deletedBySystem` and `deactivated` are not in the standard status list.** Don't send them in `exc_status`. Our examples used to do this.
- **Error 21** in a download also means a wrong direction or filter: an array, an empty or unknown code, or a list that excludes every standard value.
- **Dates:** without a time, the start is `00:00` and the end is `23:59`. The range can be at most one calendar year.
- **`phone`** is optional for enterprise accounts when a download starts. Without it, the portal chooses an active number.
- **`/etx/delete`** also removes the qaime number from the linked ERP invoice.

### Added
- ⚠️ **Error 23:** the start of a download is not confirmed. The process may be running, so [check the process list](./download-from-etaxes.md#if-the-start-is-not-confirmed-error-23) before you try again.

---

## [9.1] - 2026-12-28

The documentation now follows version 9.1 of the Portal API guide. **Check your integration against the points marked with ⚠️.** They correct mistakes in the older documentation. The API itself did not change in these points.

### Changed
- ⚠️ **All reading and deleting endpoints use `POST`:** `/inv/read_invoices`, `/etx/read_invoices`, `/job/read_proc_status`, `/job/read_proc_data`, `/inv/delete` and `/etx/delete`. Only `/auth/reset_start.php` uses `GET`. Any other method returns error `1`.
- ⚠️ **`Is_signed`** in `/etx/delete` is written with a capital **I**. `is_signed` is ignored without an error, and the request looks for drafts.
- ⚠️ **`/etx/read_invoices` needs `phone` for every account**, and the page parameter is `page`, not `from`.
- ⚠️ **The secret API key is not the access token.** Set the key in the portal, use it to [get a token](./authentication.md#getting-your-api-token), and send only the token in `x-vatpapikey`. The key itself returns error `5`.
- ⚠️ **`/etx/delete` deletes from e-taxes only.** The qaime stays in the portal as unsubmitted and unsigned. The list is checked as a whole, but a started process can still fail partway, so check its result. See [After the Deletion](./delete-etaxes-invoices.md#after-the-deletion).
- ⚠️ **Error 17** does not always mean that an invoice is signed. Depending on your installation, one existing ERP ID can reject the whole request. See [Error 17](./error-codes.md#error-17-already-in-the-portal).
- **Resending:** check each invoice's signature first, then resend only the unsigned invoices with the same ERP IDs. This replaces the advice of 2026-12-14 to resend until status 2.
- **`err_code: 14`** returns a pair for each invoice: `[invoice code, item code]`.
- **Error codes** 6–12, 15, 16, 21, 22, 50–65 and 100 are described as they work now. Code 19 belongs to `/etx/delete` and means that the list doesn't match.
- **Advance references** use `main_serial` and `main_number`, or `main_qaime` on some installations. Send all fields of the sale.
- To import an advance invoice, `type` is `avans`. `advanceInvoice` is only a download filter.

### Added
- [Check each invoice's signature](./polling-guide.md#check-each-invoices-signature) with `/job/read_proc_data`, with a code example
- [Read invoices with qaime numbers](./import-upload-invoices.md#read-invoices-with-qaime-numbers) and [Delete unsubmitted invoices](./import-upload-invoices.md#delete-unsubmitted-invoices)
- [Deletion errors](./error-codes.md#deletion-errors)
- Process status `0` (waiting)
- Statuses `cancelationRefused` and `correctionRefused`
- Fields `exonerate_vat` and `upl_wo_pck`

### Fixed
- Examples used product codes and barcodes with letters. The API accepts only digits.

---

## Documentation Fixes - 2026-12-14

The documentation now matches how the API works.

### Fixed
- **Error codes 19 and 20 were swapped.** `19` is "Qaime Not Found"; `20` is "Phone Busy": a process is already running on this ASAN İmza number.
- **Error 17 (duplicate)** is returned only for an invoice that is already in the portal with its signed qaime attached. Sending the same ERP invoice ID again is not an error by itself.
- **Only process status 2 means success.** `invoice_signed: true` means the signature was confirmed on the ASAN phone, not that the qaime was confirmed in e-taxes. The example in Invoice Types said otherwise.

### Added
- **Resending a request** settles a process that ended in status 3: send the same request (same ERP invoice IDs) until the process ends in status 2. No second qaime is created. See [Polling Best Practices](./polling-guide.md#resending-a-request) and [Import & Upload Invoices](./import-upload-invoices.md#resending-a-request).
- **One process per ASAN İmza number**, with advice to send several invoices in one request.

---

## [8.0] - 2025-08-07

### Added
- **Filtering by invoice status** in download method (`/api/etx/import`)
  - New parameters: `inc_status` and `exc_status`
  - Download only specific invoice statuses (e.g., "approved", "onApproval")
  - Exclude unwanted statuses (e.g., "canceled", "deleted")
  
- **Filtering by invoice type/kind** in download method (`/api/etx/import`)
  - New parameters: `inc_kinds` and `exc_kinds`
  - Download only specific invoice types (e.g., "defaultInvoice", "advanceInvoice")
  - Exclude unwanted types (e.g., "returnInvoice")

### Use Cases
```json
// Download only approved default invoices
{
  "inc_status": "approved",
  "inc_kinds": "defaultInvoice"
}

// Download all except returns and canceled
{
  "exc_kinds": "returnInvoice,returnByAgent",
  "exc_status": "canceled"
}
```

### Breaking Changes
None - all new parameters are optional and backward compatible.

---

## [7.0] - 2025-06-27

### Added
- **Download qaimes from online system** (`/api/etx/import`)
  - Fetch invoices directly from e-taxes.gov.az
  - Returns process ID for monitoring
  - Requires ASAN phone authentication
  
- **Read raw qaime data** (`/api/etx/read_invoices`)
  - Get complete invoice details including all line items
  - Filter by process ID or date range
  - Returns full structured invoice data

### Use Cases
```json
// Start download
POST /api/etx/import
{
  "phone": "994501234567",
  "date_from": "01.01.2025",
  "date_to": "31.01.2025",
  "dir": 1
}

// Read downloaded data
POST /api/etx/read_invoices
{
  "phone": "994501234567",
  "procId": 123
}
```

### Breaking Changes
None - entirely new endpoints.

---

## [6.0] - 2024-11-01

### Added
- **Delete unsubmitted invoices by ERP ID** (`/api/inv/delete`)
  - Remove invoices that haven't been submitted to e-taxes
  - Bulk deletion support
  - Prevents accidental deletion of submitted invoices

### Use Cases
```json
// Delete draft invoices
POST /api/inv/delete
{
  "ids": ["INV-2024-001", "INV-2024-002"]
}
```

---

## [5.0] - 2024-10-19

### Added
- **Authentication chapter** in documentation
  - Comprehensive guide for both auth methods
  - Token renewal flow with examples
  - Security best practices

---

## [4.0] - 2024-10-04

### Added
- **Token-based authentication**
  - Use `x-vatpapikey` HTTP header instead of username/password
  - Improved security (no credentials in request body)
  - Easier credential rotation

### Migration Guide
```bash
# Old method (still supported)
curl -X POST /api/inv/read_invoices \
  -d '{"username":"user","password":"pass",...}'

# New method (recommended)
curl -X POST /api/inv/read_invoices \
  -H "x-vatpapikey: YOUR_TOKEN" \
  -d '{...}'
```

---

## [3.3] - 2024-08-13

### Fixed
- **Double quotes in sample request** corrected

### Added
- **Warehouse mapping parameter** (`wh_field`)
  - Map warehouses by code (`wh_field: 1`) or name (`wh_field: 2`)
  - Used for goods transfer invoices

---

## [3.2] - 2024-08-03

### Added
Four new optional fields for invoice import:
- Expanded data collection for goods transfer
- Better support for complex invoice scenarios

---

## [3.1] - 2024-07-22

### Added
Two additional optional fields for invoice import method:
- Enhanced invoice metadata support

---

## [3.0] - 2024-07-05

### Added
- **New API endpoints** (specific endpoints not documented)

---

## [2.6] - 2024-04-02

### Added
- **New error code** for better error handling

---

## [2.5] - 2024-03-14

### Added
- **Example for Read Invoices with Qaime Numbers API**
- **Example for request with no VAT** (simplified taxation)

---

## [2.4] - 2024-03-12

### Added
- **API call to retrieve invoice IDs with corresponding qaime numbers**
  - `/api/inv/read_invoices` endpoint
  - Map ERP invoice IDs to e-taxes qaime numbers

---

## [2.3] - 2024-03-04

### Added
- **Example request with result qaime**

---

## [2.2] - 2024-03-01

### Added
- **Localized descriptions** of input fields
  - Added Azerbaijani translations for parameter names

---

## [2.1] - 2024-01-20

### Added
- **Additional parameter** to import/upload method

---

## [2.0] - 2021-06-10

### Added
- **Error codes** for all API methods
- **Sample requests and responses with errors**

---

## [1.0] - 2021-06-01

### Initial Release
- **Import and upload invoices** to e-taxes
- **Read process status** endpoint
- **Read process data** endpoint
- **Username/password authentication**
- Basic invoice structure with VAT support

---

## Migration Guides

### Upgrading to v8.0 from v7.0

No breaking changes. If you use `/api/etx/import`, you can now add filters:

```diff
{
  "phone": "994501234567",
  "date_from": "01.01.2025",
  "date_to": "31.01.2025",
  "dir": 1,
+ "inc_status": "approved",
+ "inc_kinds": "defaultInvoice"
}
```

### Upgrading to v7.0 from v6.0

New endpoints available. No changes to existing endpoints.

### Upgrading to v4.0 from v3.x

**Recommended:** Switch to token authentication:

1. Generate token in portal (Profile → Access to API)
2. Replace username/password with header:
   ```bash
   -H "x-vatpapikey: YOUR_TOKEN"
   ```
3. Remove `username` and `password` from request body

Old method still works but token is more secure.

## Version Support Policy

- **Current version (8.0):** Fully supported
- **Previous version (7.0):** Supported for 6 months after 8.0 release
- **Older versions:** May work but not officially supported

## Deprecation Notices

**None currently.** Username/password authentication will continue to be supported alongside token authentication.

## Planned Features

🔮 Roadmap (subject to change):

- Webhook notifications for invoice status changes
- Batch operations API for bulk invoice processing
- Official SDKs (JavaScript, Python, C#)
- GraphQL endpoint alternative
- Enhanced error messages with detailed validation feedback

## Feedback & Feature Requests

Have suggestions for future versions?

- Contact your account manager
- Email: support@amr.az
- Use the thumbs down/up buttons in portal

---

[← Back to Documentation](./README.md)
