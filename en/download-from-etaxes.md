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
- **`phone` is not needed to start a download**, but it is required when you [read the downloaded data](#step-2-read-downloaded-invoice-data)
- Use `username`/`password` or token authentication
- Subdomain format: `company.vatportal.az`

### For Partners and Accountants
- **`phone` parameter is REQUIRED** in all API calls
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
| `phone` | ASAN phone number (format: 994XXXXXXXXX) **[Partners only]** | Partners: Yes<br>Enterprise: No | - |
| `date_from` | Start date when qaime was created in e-taxes (dd.mm.yyyy or dd.mm.yyyy hh:mm) | Yes | - |
| `date_to` | End date when qaime was created in e-taxes (dd.mm.yyyy or dd.mm.yyyy hh:mm) | Yes | - |
| `dir` | Folder type: `0` = Incoming, `1` = Sent | No | `0` |
| `inc_kinds` | **[v8.0]** Include only these invoice types (comma-separated) | No | - |
| `exc_kinds` | **[v8.0]** Exclude these invoice types (comma-separated) | No | - |
| `inc_status` | **[v8.0]** Include only these statuses (comma-separated) | No | - |
| `exc_status` | **[v8.0]** Exclude these statuses (comma-separated) | No | - |
| `use_old_sys` | Use the old e-taxes system | No | `false` |

**Note:** `inc_kinds` overrides `exc_kinds`. `inc_status` overrides `exc_status`.

The date range can be up to one year and must not include future dates. This feature must be enabled for your portal. It doesn't approve or sign anything.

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

The `id` field contains the process ID. Use this to monitor the download progress with the [`POST /job/read_proc_status`](./polling-guide.md) endpoint. See [Polling Best Practices](./polling-guide.md) for recommended implementation.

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

The filters `deleted`, `deletedBySystem` and `deactivated` don't work on every installation.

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

### Example 2: Exclude Canceled and Deleted Invoices

Download all invoices except those that have been canceled or deleted:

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
    "exc_status": "canceled,deleted,deletedBySystem"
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
    "exc_status": "canceled,deleted,deletedBySystem"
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

Download export invoices that are active (not canceled or deleted):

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
    "exc_status": "canceled,deleted,deletedBySystem,deactivated"
  }'
```

### Filter Priority Rules

**Important:** When using filters, remember:

1. **`inc_*` parameters override `exc_*` parameters**
   - If both `inc_status` and `exc_status` are provided, only `inc_status` is used
   - If both `inc_kinds` and `exc_kinds` are provided, only `inc_kinds` is used

2. **Example of override behavior:**
   ```json
   {
     "inc_status": "approved",
     "exc_status": "canceled"
   }
   ```
   Result: Only `inc_status` is applied, `exc_status` is ignored. You will get only approved invoices.

3. **Comma-separated values:**
   ```json
   {
     "inc_status": "approved,onApproval,updateApproval"
   }
   ```
   Result: Invoices matching ANY of these statuses will be included (OR logic).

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
- **Filter Priority:** `inc_*` parameters override `exc_*` parameters

---

## Error Handling

Common errors when downloading from e-taxes:

| Error Code | Description | Solution |
|------------|-------------|----------|
| 4 | Empty username or password | Provide credentials |
| 5 | Invalid username or password | Check credentials |
| 8 | No access to the company selected with `phone` | Check that the company is registered under your account |
| 9, 10 | `date_from` / `date_to` is invalid (starting a download) | Use `dd.mm.yyyy` |
| 10, 11, 12 | Process not found / belongs to another company / task not found (reading) | Check `procId` and `phone` |
| 15 | No usable ASAN number | Check the number in the portal and in `phone` |
| 20 | Phone Busy | Wait for the running process to end |
| 21, 22 | The process could not be created / the login data could not be prepared | Check existing processes, then try again |
| 100 | The partner account's balance is not enough | Contact your account manager |

---

## Next Steps

- [Import & Upload Invoices →](./import-upload-invoices.md)
- [Error Codes Reference →](./error-codes.md)
- [Authentication Guide →](./authentication.md)

---

[← Back to Documentation](./README.md)
