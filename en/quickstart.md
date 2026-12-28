# Quick Start Guide

Get started with VatPortal API in 5 minutes.

## Choose Your Integration Type

**Are you an enterprise customer or a partner?**

- **Enterprise Customer** (Single company) → Continue below
- **Partner** (Multiple customers) → See [Partner Integration Guide](./partner-integration.md)

This guide covers **enterprise customer integration**. Partners should follow the [Partner Integration Guide](./partner-integration.md) which requires the `phone` parameter in all API calls.

## Prerequisites

- Active VatPortal subscription ([request access](https://vatportal.az/en/contact) if you don't have one)
- API credentials (username/password or token)
- ASAN phone number registered in portal (for e-taxes operations)
- Company VOEN number
- Your dedicated subdomain: `yourcompany.vatportal.az`

## Step 1: Get Your Credentials

Upon subscription, you'll receive:
- Username
- Password

To use a token instead of the password, set a secret API key in the portal and [get a token](./authentication.md#getting-your-api-token).

## Step 2: Make Your First Request

### Simple Invoice Import (Without Upload)

```bash
curl -X POST https://yourcompany.vatportal.az/api/inv/import_upload_invoices.php \
  -H "Content-Type: application/json" \
  -d '{
    "username": "your_username",
    "password": "your_password",
    "upload": false,
    "invoices": [{
      "id": "INV-2025-001",
      "main_info": "Test Invoice",
      "seller": "1234567890",
      "buyer": "0987654321",
      "sum_subtotal1": 100,
      "sum_subtotal2": 100,
      "sum_total": 100,
      "items": [{
        "id": "1000000001",
        "name": "Test Product",
        "unit": "pcs",
        "unit_price": 100,
        "quantity": 1,
        "barcode": "1000000001000",
        "subtotal1": 100,
        "subtotal2": 100,
        "total": 100
      }]
    }]
  }'
```

### Expected Response

```json
{
  "res": 1,
  "err_code": 0,
  "err_msg": "",
  "data": {
    "id": 12345
  }
}
```

The `id` field is your process ID. Use it to check status.

## Step 3: Check Process Status

```bash
curl -X POST https://yourcompany.vatportal.az/api/job/read_proc_status \
  -H "Content-Type: application/json" \
  -d '{
    "username": "your_username",
    "password": "your_password",
    "procId": 12345
  }'
```

### Response

```json
{
  "res": 1,
  "err_code": 0,
  "data": {
    "status": 2,
    "status_desc": "Process Finalized Successfully",
    "stats": {
      "imported": 1,
      "packet_created": 0,
      "login_done": false
    }
  }
}
```

**Status Codes:**
- `0` = Waiting
- `1` = Running
- `2` = Completed successfully
- `3` = Completed with error

## Step 4: Upload to E-taxes (Full Flow)

To upload and sign:

```bash
curl -X POST https://yourcompany.vatportal.az/api/inv/import_upload_invoices.php \
  -H "Content-Type: application/json" \
  -d '{
    "username": "your_username",
    "password": "your_password",
    "upload": true,
    "use_old_sys": false,
    "invoices": [{
      "id": "INV-2025-001",
      "main_info": "Real Invoice for Upload",
      "seller": "1234567890",
      "buyer": "0987654321",
      "sum_subtotal1": 118,
      "sum_subtotal2": 118,
      "sum_apply_vat_amount": 118,
      "sum_vat_amount": 21.24,
      "sum_total": 139.24,
      "items": [{
        "id": "1000000001",
        "name": "Product Name",
        "unit": "pcs",
        "unit_price": 118,
        "quantity": 1,
        "barcode": "1000000001000",
        "subtotal1": 118,
        "subtotal2": 118,
        "apply_vat_amount": 118,
        "vat_amount": 21.24,
        "total": 139.24
      }]
    }]
  }'
```

**Important:** When `upload: true`, you'll need to:
1. Confirm PIN1 code (sent to ASAN phone)
2. Confirm PIN2 code for signing

Monitor process status to see these steps. When the process ends, [check each invoice's signature](./polling-guide.md#check-each-invoices-signature).

## Step 5: Retrieve Qaime Number

After successful upload:

```bash
curl -X POST https://yourcompany.vatportal.az/api/inv/read_invoices \
  -H "Content-Type: application/json" \
  -d '{
    "username": "your_username",
    "password": "your_password",
    "ids": ["INV-2025-001"]
  }'
```

### Response

```json
{
  "res": 1,
  "err_code": 0,
  "data": {
    "invoices": [{
      "id": "INV-2025-001",
      "qaime": "MT2501 10000123",
      "status": "submitted"
    }],
    "total": 1
  }
}
```

## Using Token Authentication

Instead of username/password in body, use HTTP header:

```bash
curl -X POST https://yourcompany.vatportal.az/api/inv/import_upload_invoices.php \
  -H "x-vatpapikey: YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "upload": false,
    "invoices": [...]
  }'
```

## Common Errors

### Error 5: Invalid credentials
```json
{
  "err_code": 5,
  "err_msg": ""
}
```
**Fix:** Check username/password or token

### Error 14: Invalid invoice data
```json
{
  "err_code": 14,
  "err_msg": "",
  "data": {
    "invoices": [[37, 43]]
  }
}
```
**Fix:** The pair holds one invoice code and one item code. Here the invoice ID is missing (37) and the item name is empty (43). See [error codes](./error-codes.md)

### Error 6: Empty invoices array
```json
{
  "err_code": 6,
  "err_msg": ""
}
```
**Fix:** Include at least one invoice in the array

## Next Steps

### Learn More
- 📖 [Authentication Guide](./authentication.md) - Token management and security
- 🔍 [Import & Upload Invoices](./import-upload-invoices.md) - Complete endpoint reference
- ⏱️ [Polling Best Practices](./polling-guide.md) - Efficient process status monitoring
- 💡 [Examples](./examples.md) - Real-world use cases
- ⚠️ [Error Codes](./error-codes.md) - Troubleshooting guide

### Additional Features
- 📥 [Download from E-taxes](./download-from-etaxes.md) - Retrieve invoices from e-taxes.gov.az
- 🗑️ [Delete E-taxes Invoices](./delete-etaxes-invoices.md) - Delete invoices from portal and e-taxes
- 📋 [Invoice Types](./invoice-types.md) - All supported invoice types
- 🤝 [Partner Integration](./partner-integration.md) - Multi-customer integration guide

## Need Help?

- **Stuck on authentication?** → [Authentication Guide](./authentication.md)
- **Invoice validation errors?** → [Error Codes](./error-codes.md)
- **Want complete examples?** → [Examples](./examples.md)
- **Multi-customer integration?** → [Partner Guide](./partner-integration.md)

---

[← Back to Documentation](./README.md)
