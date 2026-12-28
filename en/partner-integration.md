# Partner Integration Guide

**Available for:** Partner Program
**Subdomain Format:** `partnername.vatportal.az`

## Overview

The VatPortal Partner Program allows integration partners to manage multiple end-customers through a single API integration. Partners act as intermediaries, handling e-taxes operations on behalf of their customers.

## Partner vs Enterprise Model

| Feature | Enterprise Customers | Partners |
|---------|---------------------|----------|
| **Subdomain** | `company.vatportal.az` | `partnername.vatportal.az` |
| **Customer Context** | Single company (implicit) | Multiple customers (explicit via `phone`) |
| **Authentication** | Username/password or token | Username/password or token |
| **Phone Parameter** | Only for reading downloaded qaimes | **Required in every invoice, qaime and process request** |
| **Use Case** | Direct integration for one company | Service provider managing multiple companies |

## How Partner Integration Works

### 1. Customer Registration Flow

```
┌─────────────┐
│   Partner   │
└──────┬──────┘
       │
       │ 1. Register customer in portal
       ├──────────────────────────────────────┐
       │                                      │
       │                              ┌───────▼────────┐
       │                              │  VatPortal     │
       │                              │  Admin Review  │
       │                              └───────┬────────┘
       │                                      │
       │ 2. Customer approved                 │
       │◄─────────────────────────────────────┤
       │                                      │
       │ 3. Add ASAN phone numbers            │
       │      for customer                    │
       ├──────────────────────────────────────►
       │                                      │
       │ 4. Use phone in API calls            │
       │      to operate on behalf            │
       │      of customer                     │
       └──────────────────────────────────────┘
```

### 2. Phone Number Management

- Each customer registered by a partner can have **one or more ASAN phone numbers**
- Phone numbers must be registered in the VatPortal before use
- The `phone` parameter in API calls identifies which customer the operation is for
- Format: `994XXXXXXXXX` (Azerbaijan ASAN format)

### 3. API Authentication

Partners use the same authentication methods as enterprise customers:

**Option 1: Username/Password in Request Body**
```json
{
  "username": "partner_username",
  "password": "partner_password",
  "phone": "994501234567",
  ...
}
```

**Option 2: Token in HTTP Header**
```bash
curl -X POST https://partnername.vatportal.az/api/inv/import_upload_invoices.php \
  -H "x-vatpapikey: PARTNER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "phone": "994501234567",
    "invoices": [...]
  }'
```

**Key Difference:** Partners **always include the `phone` parameter** in invoice, qaime and process requests.

## Required Changes to API Calls

### For Enterprise Customers (Current)
```json
{
  "username": "company_user",
  "password": "company_pass",
  "invoices": [...]
}
```

### For Partners (With Phone Parameter)
```json
{
  "username": "partner_user",
  "password": "partner_pass",
  "phone": "994501234567",  // ← REQUIRED: Identifies customer
  "invoices": [...]
}
```

## Endpoints That Need the Phone Parameter

Include `phone` in every invoice, qaime and process request, also when you use a token. The same rule applies to accountants who work for several companies:

### Invoice Operations
- ✅ `POST /inv/import_upload_invoices.php` - Include `phone`
- ✅ `POST /inv/read_invoices` - Include `phone`
- ✅ `POST /inv/delete` - Include `phone`

### E-taxes Integration
- ✅ `POST /etx/import` - Include `phone`
- ✅ `POST /etx/read_invoices` - Include `phone`
- ✅ `POST /etx/delete` - Include `phone`

### Process Monitoring
- ✅ `POST /job/read_proc_status` - Include `phone`
- ✅ `POST /job/read_proc_data` - Include `phone`

### Authentication Token Renewal
Token renewal is for your own partner account, so it needs only your `login`, not `phone`. See [Authentication](./authentication.md#token-renewal-2fa-flow).

## Error Handling

Errors return `res: 0` and an `err_code`. `err_msg` can be empty, so use the code:

```json
{
  "res": 0,
  "err_code": 8,
  "err_msg": ""
}
```

| Code | Meaning | What to check |
|------|---------|---------------|
| `8` | Your account has no access to the company selected with `phone` | The company is registered under your partner account and approved |
| `15` | The number was not found among the registered ASAN İmza numbers, or can't be used | The number is added in the portal and written as `994XXXXXXXXX` |
| `100` | Your partner balance is not enough for the download | Your balance, or contact your account manager |

See [all error codes](./error-codes.md).

## Complete Example: Partner Upload Invoice

```json
{
  "username": "partner_integration",
  "password": "secure_password",
  "phone": "994501234567",
  "upload": true,
  "invoices": [
    {
      "id": "CUST001-INV-2024-001",
      "main_info": "Sale to Customer A",
      "seller": "1234567890",
      "buyer": "0987654321",
      "sum_subtotal1": 1000.00,
      "sum_subtotal2": 1000.00,
      "sum_apply_vat_amount": 1000.00,
      "sum_vat_amount": 180.00,
      "sum_total": 1180.00,
      "items": [
        {
          "id": "1000000001",
          "name": "Product Name",
          "unit": "pcs",
          "unit_price": 10.00,
          "quantity": 100,
          "barcode": "1000000001000",
          "subtotal1": 1000.00,
          "subtotal2": 1000.00,
          "apply_vat_amount": 1000.00,
          "vat_amount": 180.00,
          "total": 1180.00
        }
      ]
    }
  ]
}
```

## Best Practices for Partners

### 1. Customer Identification
- Always validate phone numbers before making API calls
- Store customer-to-phone mapping in your system
- Handle multiple phone numbers per customer if needed

### 2. Error Handling
- Implement retry logic for phone number validation errors
- Log all API calls with associated phone numbers for audit
- Provide clear error messages to your end-users

### 3. Security
- Store partner credentials securely
- Use token-based authentication for production
- Rotate tokens regularly
- Never expose phone numbers to unauthorized users

### 4. Testing
- Test with multiple customer phone numbers
- Verify operations are isolated per customer
- Test edge cases (invalid phone, unauthorized phone)

## Migration from Enterprise to Partner

If you're migrating from an enterprise integration to a partner integration:

### Step 1: Register as Partner
Contact VatPortal support to convert your account to a partner account.

### Step 2: Register Your Customers
Add all your customers through the VatPortal partner portal.

### Step 3: Update Your Integration
Add the `phone` parameter to every invoice, qaime and process request:

```javascript
// Before (Enterprise)
const request = {
  username: "myuser",
  password: "mypass",
  invoices: [...]
};

// After (Partner)
const request = {
  username: "myuser",
  password: "mypass",
  phone: getCustomerPhone(customerId), // ← Add this
  invoices: [...]
};
```

### Step 4: Test Thoroughly
Test all endpoints with different customer phone numbers before going live.

## Support

For partner program inquiries:
- **Sales:** Contact your account manager
- **Technical Support:** support@amr.az
- **Documentation Issues:** [GitHub Issues](https://github.com/amrsolutions/vatp-api-docs/issues)

---

**Last Updated:** December 28, 2026
**Applies to:** Partner Program participants
