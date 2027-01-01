# Download Invoices from E-taxes

**Available since:** v7.0 (June 27, 2025)
**Enhanced in:** v8.0 (August 7, 2025)

## Overview

The VatPortal API allows you to download invoices (qaimes) directly from Azerbaijan's e-taxes.gov.az system into your portal. This is the **reverse direction** of the upload flow - instead of sending invoices TO e-taxes, you retrieve invoices FROM e-taxes.

This feature is useful for:
- Synchronizing invoices created outside your ERP system
- Retrieving invoices from business partners
- Backing up invoice data from e-taxes
- Reconciling invoice records between systems

## Two-Step Process

Downloading invoices from e-taxes involves two API calls:

1. **Start Download** (`POST /etx/import`) - Initiates the download process
2. **Read Downloaded Data** (`POST /etx/read_invoices`) - Retrieves the complete invoice data

---

## Authentication & Customer Context

### For Enterprise Customers
- **`phone` is optional when you start a download.** Without it, the portal uses the active ASAN İmza number of your account, or else an active number of your company. A wrong or inactive number returns error `15`. It is required when you [read the downloaded data](#step-2-read-downloaded-invoice-data)
- Use `username`/`password` or token authentication
- Subdomain format: `company.vatportal.az`

### For Partners and Accountants
- **`phone` parameter is REQUIRED** in all API calls, also with a token
- Identifies which customer you're operating on behalf of
- Format: `994XXXXXXXXX` (ASAN phone number)
- Subdomain format: `partnername.vatportal.az`

See the [Partner Integration Guide](./partner-integration.md) for more details.

---

## Step 1: Start Download Process

### Endpoint

```
POST https://<company>.vatportal.az/api/etx/import
```

### Request Parameters

| Parameter | Description | Required | Default |
|-----------|-------------|----------|---------|
| `username` | Portal username | Yes | - |
| `password` | Portal password | Yes | - |
| `phone` | Active ASAN phone number of the company (format: 994XXXXXXXXX) | Partners: Yes<br>Enterprise: No | - |
| `date_from` | Start date when qaime was created in e-taxes (dd.mm.yyyy or dd.mm.yyyy hh:mm) | Yes | Time: `00:00` |
| `date_to` | End date when qaime was created in e-taxes (dd.mm.yyyy or dd.mm.yyyy hh:mm) | Yes | Time: `23:59` |
| `dir` | Folder type: `0` = Incoming, `1` = Sent | No | `0` |
| `inc_kinds` | **[v8.0]** Include only these invoice types (comma-separated) | No | - |
| `exc_kinds` | **[v8.0]** Exclude these invoice types (comma-separated) | No | - |
| `inc_status` | **[v8.0]** Include only these statuses (comma-separated) | No | - |
| `exc_status` | **[v8.0]** Exclude these statuses (comma-separated) | No | - |
| `use_old_sys` | Keep `false` | No | `false` |

**Dates:** The start must not be later than the end, and neither can be later than today. The range can be at most one calendar year: if it starts on `29.02.2024`, the last possible end date is `28.02.2025`.

**Filters:** For invoice types, send either `inc_kinds` or `exc_kinds`. For statuses, send either `inc_status` or `exc_status`. Sending both filters of a pair returns error `21`. See [Filter Rules](#filter-rules).

This feature must be enabled for your portal. It doesn't approve or sign anything. If support gave you another address for this request, use only that one: don't send the same request to two addresses.

### Request Example

**Enterprise Customer:**
```json
{
  "username": "myusername",
  "password": "mypassword",
  "date_from": "01.08.2025",
  "date_to": "07.08.2025",
  "dir": 1,
  "inc_status": "approved,onApproval",
  "exc_kinds": "returnInvoice"
}
```

**Partner:**
```json
{
  "username": "partner_username",
  "password": "partner_password",
  "phone": "994501234567",
  "date_from": "01.08.2025",
  "date_to": "07.08.2025",
  "dir": 1,
  "inc_status": "approved,onApproval",
  "exc_kinds": "returnInvoice"
}
```

### Response

```json
{
  "res": 1,
  "err_code": 0,
  "err_msg": "",
  "data": {
    "id": 123
  }
}
```

`res: 1` means that the request was accepted, not that the download is finished. The `id` field contains the process ID. Use this to monitor the download progress with the [`POST /job/read_proc_status`](./polling-guide.md) endpoint. See [Polling Best Practices](./polling-guide.md) for recommended implementation.

If the process ends with an error, check the results of its tasks with [`POST /job/read_proc_data`](./polling-guide.md#check-each-invoices-signature).

### If the Start Is Not Confirmed (Error 23)

```json
{
  "res": 0,
  "err_code": 23,
  "err_msg": "Download not confirmed. Check existing processes before retrying."
}
```

The portal could not confirm that the process started. **It may be running.** Don't repeat the request automatically: check the process list in the portal first. Do the same when the response is empty or the connection times out.

---

## Step 2: Read Downloaded Invoice Data

### Endpoint

```
POST https://<company>.vatportal.az/api/etx/read_invoices
```

### Request Parameters

You can search by either **process ID** or **date range**:

| Parameter | Description | Required |
|-----------|-------------|----------|
| `username` | Portal username | Yes (not with a token) |
| `password` | Portal password | Yes (not with a token) |
| `phone` | ASAN phone number registered in the portal (format: 994XXXXXXXXX) | **Yes, for every account** |
| `procId` | Process ID from the download request | Yes, if there are no dates |
| `date_from` | Start date (dd.mm.yyyy) | Yes, if there is no `procId` |
| `date_to` | End date (dd.mm.yyyy) | Yes, if there is no `procId` |
| `dir` | Folder type: `0` = Incoming, `1` = Sent | No (default: 0) |
| `page` | Page number (starts at 1) | No (default: 1) |

With `procId`, the portal takes the folder from the process when it is known.

**Pagination:** Each page has up to 5,000 records. Read pages until you have `data.total` records.

### Request Example (by Process ID)

```json
{
  "username": "myusername",
  "password": "mypassword",
  "phone": "994501234567",
  "procId": 123,
  "page": 1
}
```

### Request Example (by Date Range)

```json
{
  "username": "myusername",
  "password": "mypassword",
  "phone": "994501234567",
  "date_from": "01.08.2025",
  "date_to": "07.08.2025",
  "dir": 1,
  "page": 1
}
```

### Response

```json
{
  "res": 1,
  "err_code": 0,
  "err_msg": "",
  "data": {
    "invoices": [
      {
        "id": 12345,
        "main_subject": "Contract A001",
        "add_subject": "Additional info",
        "serial": "MT2508",
        "number": "10000001",
        "qaime": "MT2508 10000001",
        "cmp_from": "Company LLC",
        "cmp_to": "Buyer Company",
        "tin_from": "1111111111",
        "tin_to": "0000000000",
        "datetime": "2025-08-07 14:30:00",
        "ini_amount": 1000.00,
        "ini_amount1": 1000.00,
        "ini_amount2": 1000.00,
        "excise_amount": 0,
        "apply_amount": 1000.00,
        "skip_amount": 0,
        "zero_amount": 0,
        "free_amount": 0,
        "vat_amount": 180.00,
        "transp_amount": 0,
        "net_amount": 1180.00,
        "status": "approved",
        "type": "default",
        "lines": [
          {
            "id": 1,
            "line": 1,
            "prod_code": "1234567890",
            "prod_name": "Product Name",
            "barcode": "1234567890000",
            "unit_name": "pcs",
            "unit_price": 10.00,
            "unit_qty": 100,
            "ini_amount": 1000.00,
            "ini_amount2": 1000.00,
            "grade": 0,
            "total_excise": 0,
            "apply_amount": 1000.00,
            "skip_amount": 0,
            "zero_amount": 0,
            "free_amount": 0,
            "vat_amount": 180.00,
            "transp_amount": 0,
            "net_amount": 1180.00
          }
        ]
      }
    ],
    "total": 1
  }
}
```

| Field | Note |
|-------|------|
| `id` | The qaime's ID in the portal, not your ERP invoice ID |
| `serial`, `number` | Keep both as text, so leading zeros are not lost |
| `status` | `pending approval`, `approved`, `rejected`, or a status code as text |
| `type` | For example `default`. The matching filter code is `defaultInvoice` |

If you only need the ERP ID and the qaime number, use [`POST /inv/read_invoices`](./import-upload-invoices.md#read-invoices-with-qaime-numbers).

---

## Filtering Options (v8.0)

### Filter by Invoice Status

Use `inc_status` or `exc_status` with these values:

| Status Code | Description |
|-------------|-------------|
| `approved` | Approved |
| `onApproval` | Waiting for approval |
| `updateApproval` | Update approved |
| `updateRequested` | Update requested |
| `cancelRequested` | Cancellation requested |
| `approvedBySystem` | System approved |
| `onApprovalEdited` | Sent for update |
| `canceled` | Canceled |
| `deleted` | Deleted |
| `deletedBySystem` | Deleted by system |
| `deactivated` | Deactivated |
| `cancelationRefused` | Cancellation refused |
| `correctionRefused` | Correction refused |

`deleted`, `deletedBySystem` and `deactivated` are not in the standard list, so a download doesn't include them by default and you don't need to exclude them. Only some installations accept these three codes, and only in `inc_status`. Ask support@amr.az before you use them.

**Example:** Download only approved and pending invoices:
```json
"inc_status": "approved,onApproval"
```

### Filter by Invoice Type

Use `inc_kinds` or `exc_kinds` with these values:

| Type Code | Description |
|-----------|-------------|
| `defaultInvoice` | Standard goods/services invoice |
| `agent` | Agent/commission invoice |
| `resale` | Agent resale invoice |
| `recycling` | Goods sent for processing |
| `taxCodex163` | Tax code 163 adjustment |
| `taxCodex177_5` | Tax code 177.5 |
| `returnInvoice` | Product return |
| `returnByAgent` | Agent return |
| `returnRecycled` | Return from processing |
| `exportNoteInvoice` | Export with export note |
| `exciseGoodsTransfer` | Excise goods transfer |
| `advanceInvoice` | Advance payment invoice |

**Example:** Exclude return invoices:
```json
"exc_kinds": "returnInvoice,returnByAgent"
```

---

## Filter Usage Examples

### Example 1: Download Only Approved Invoices

Download only invoices that have been approved, excluding those waiting for approval or updates:

**Enterprise Customer:**
```bash
curl -X POST https://company.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "myuser",
    "password": "mypass",
    "date_from": "01.01.2025",
    "date_to": "31.01.2025",
    "dir": 0,
    "inc_status": "approved"
  }'
```

**Partner:**
```bash
curl -X POST https://partnername.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "partner_user",
    "password": "partner_pass",
    "phone": "994501234567",
    "date_from": "01.01.2025",
    "date_to": "31.01.2025",
    "dir": 0,
    "inc_status": "approved"
  }'
```

### Example 2: Exclude Canceled Invoices

Download all invoices except those that have been canceled or whose correction was refused:

**Enterprise Customer:**
```bash
curl -X POST https://company.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "myuser",
    "password": "mypass",
    "date_from": "01.01.2025",
    "date_to": "31.01.2025",
    "dir": 1,
    "exc_status": "canceled,correctionRefused"
  }'
```

**Partner (add `phone` parameter):**
```bash
curl -X POST https://partnername.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "partner_user",
    "password": "partner_pass",
    "phone": "994501234567",
    "date_from": "01.01.2025",
    "date_to": "31.01.2025",
    "dir": 1,
    "exc_status": "canceled,correctionRefused"
  }'
```

> **Note for Examples 3-7:** For brevity, examples below show enterprise customer format only.
> **Partners:** Add `"phone": "994XXXXXXXXX"` parameter and use subdomain `partnername.vatportal.az`.

### Example 3: Download Only Standard Invoices

Download only standard goods/services invoices, excluding all other types:

```bash
curl -X POST https://company.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "myuser",
    "password": "mypass",
    "date_from": "01.01.2025",
    "date_to": "31.01.2025",
    "dir": 0,
    "inc_kinds": "defaultInvoice"
  }'
```

### Example 4: Exclude All Return-Related Invoices

Download all invoices except various types of returns:

```bash
curl -X POST https://company.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "myuser",
    "password": "mypass",
    "date_from": "01.01.2025",
    "date_to": "31.01.2025",
    "dir": 0,
    "exc_kinds": "returnInvoice,returnByAgent,returnRecycled"
  }'
```

### Example 5: Combine Status and Type Filters

Download only approved standard invoices and advance invoices:

```bash
curl -X POST https://company.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "myuser",
    "password": "mypass",
    "date_from": "01.01.2025",
    "date_to": "31.01.2025",
    "dir": 1,
    "inc_status": "approved,approvedBySystem",
    "inc_kinds": "defaultInvoice,advanceInvoice"
  }'
```

### Example 6: Download Pending Approvals (Incoming Invoices)

Get all incoming invoices that are waiting for your approval:

```bash
curl -X POST https://company.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "myuser",
    "password": "mypass",
    "date_from": "01.12.2024",
    "date_to": "31.12.2024",
    "dir": 0,
    "inc_status": "onApproval,onApprovalEdited"
  }'
```

### Example 7: Export Invoices (No Returns, No Canceled)

Download export invoices that are not canceled. You can combine a type filter with a status filter:

```bash
curl -X POST https://company.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "myuser",
    "password": "mypass",
    "date_from": "01.01.2025",
    "date_to": "31.03.2025",
    "dir": 1,
    "inc_kinds": "exportNoteInvoice",
    "exc_status": "canceled"
  }'
```

### Filter Rules

1. **One filter per pair.** Send `inc_status` or `exc_status`, not both. Send `inc_kinds` or `exc_kinds`, not both. A type filter and a status filter can go together:

   ```json
   {
     "inc_status": "approved",
     "exc_kinds": "agent"
   }
   ```

2. **Write codes as comma-separated text.** An invoice that matches any of the codes is selected. The letter case matters:

   ```json
   {
     "inc_status": "approved,onApproval,updateApproval"
   }
   ```

3. **Leave out the filters you don't use.** Don't send an array or an empty string.

These requests return error `21` and start no process: a wrong `dir`, an array, an empty or unknown code, both filters of a pair, or an `exc_` list that excludes every standard value.

---

## Complete Workflow Example

**Enterprise Customer:**
```bash
# Step 1: Start download process
curl -X POST https://mycompany.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "myuser",
    "password": "mypass",
    "date_from": "01.08.2025",
    "date_to": "07.08.2025",
    "dir": 1,
    "inc_status": "approved"
  }'

# Response: {"err_code": 0, "data": {"id": 123}}

# Step 2: Check process status
curl -X POST https://mycompany.vatportal.az/api/job/read_proc_status \
  -H "Content-Type: application/json" \
  -d '{
    "username": "myuser",
    "password": "mypass",
    "procId": 123
  }'

# Response: {"status": 2, "status_desc": "Process Finalized Successfully"}

# Step 3: Read downloaded invoice data
curl -X POST https://mycompany.vatportal.az/api/etx/read_invoices \
  -H "Content-Type: application/json" \
  -d '{
    "username": "myuser",
    "password": "mypass",
    "phone": "994501234567",
    "procId": 123,
    "page": 1
  }'
```

**Partner (add `phone` to every step):**
```bash
# Step 1: Include phone
curl -X POST https://partnername.vatportal.az/api/etx/import \
  -d '{"username": "...", "password": "...", "phone": "994501234567", ...}'

# Step 3: Include phone
curl -X POST https://partnername.vatportal.az/api/etx/read_invoices \
  -d '{"username": "...", "password": "...", "phone": "994501234567", "procId": 123, ...}'
```

---

## Important Notes

- **Phone Parameter:** Partners and accountants include `phone` in every request, to select the company. Every account needs it for `/etx/read_invoices`.
- **ASAN Configuration:** ASAN phone numbers must be configured in the portal before use
- **Authentication:** The download process will require PIN1 confirmation via SMS/ASAN login
- **Pagination:** Large result sets are returned in pages of 5000 records
- **Date Format:** Use `dd.mm.yyyy` or `dd.mm.yyyy hh:mm` format
- **Filters:** Send only one filter of each pair: `inc_*` or `exc_*`

---

## Error Handling

Common errors when downloading from e-taxes:

| Error Code | Description | Solution |
|------------|-------------|----------|
| 4 | Empty username or password | Provide credentials |
| 5 | Invalid username or password | Check credentials |
| 8 | No access to the company selected with `phone` | Check that the company is registered under your account |
| 6 | A date is missing, or the date range is wrong | See the date rules in [Step 1](#step-1-start-download-process) |
| 9, 10 | `date_from` / `date_to` is empty or invalid (starting a download) | Use `dd.mm.yyyy` |
| 10, 11, 12 | Process not found / belongs to another company / task not found (reading) | Check `procId` and `phone` |
| 15 | No usable ASAN number | Check the number in the portal and in `phone` |
| 20 | Phone Busy | Wait for the running process to end |
| 21 | The direction or a filter is wrong, or the process could not start | Check `dir` and the [filters](#filter-rules) |
| 22 | The login data of the process could not be saved | Contact support |
| 23 | The start of the process is not confirmed | Check the process list in the portal before you try again |
| 100 | The partner account's balance is not enough | Contact your account manager |

---

## Next Steps

- [Import & Upload Invoices →](./import-upload-invoices.md)
- [Error Codes Reference →](./error-codes.md)
- [Authentication Guide →](./authentication.md)

---

[← Back to Documentation](./README.md)
