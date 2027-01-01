# Error Codes Reference

Complete guide to VatPortal API error codes and how to fix them.

## General Error Codes

Read `err_code` together with the endpoint you called: some codes mean different things for importing, downloading and reading. The deletion endpoints have [their own codes](#deletion-errors).

| Code | Error | Description | Fix |
|------|-------|-------------|-----|
| `1` | Invalid Request Method | Wrong HTTP method | Use `POST`. Only `/auth/reset_start.php` uses `GET` |
| `2` | Invalid Content-Type | The body is not `application/json` | Set `Content-Type: application/json` |
| `3` | Missing Root Elements | A required field is missing, or the JSON is invalid | Check request structure |
| `4` | Empty Credentials | Username or password is empty, or `procId` is invalid | Provide valid credentials and a positive `procId` |
| `5` | Invalid Credentials | Login failed | Check the username and password, or the access token. The secret API key in `x-vatpapikey` also gives this error |
| `6` | Empty List | No invoices, a missing search criterion, or an invalid date range | Add invoices, IDs or both dates |
| `7` | Company Not Found | The portal could not find the company | Check the subdomain and the account |
| `8` | No Access to the Company | Your account has no access to the company selected with `phone` | Check that the company is registered under your account |
| `9`, `10` | Invalid Date (download) | `date_from` (9) or `date_to` (10) is empty or invalid | Use `dd.mm.yyyy` |
| `10`, `11`, `12` | Process Not Readable (reading) | Process not found (10), belongs to another company (11), task not found (12) | Check `procId` and `phone` |
| `10`–`13`, `16` | Could Not Start | Settings, process creation or routing error | Check whether a process started before you send again, then contact support |
| `14` | Invoice Validation Error | An invoice failed validation. The import does not start | See [invoice-level errors](#invoice-level-errors-err_code-14) |
| `15` | No Usable ASAN Number | No usable ASAN İmza number for this operation | Check the number in the portal and in `phone` |
| `17` | Already in the Portal | The invoices, or at least one of them, are already in the portal. No new process starts | [Check each signature](#error-17-already-in-the-portal) |
| `20` | Phone Busy | A process is already running on this ASAN İmza number. The request is not queued | Send the same invoices after the running process ends |
| `21` | Process Not Recorded | Import: the new process or its records were not saved. Download: the direction or a filter is wrong, or the process could not start | Import: check existing processes before you send again. Download: check `dir` and the [filters](./download-from-etaxes.md#filter-rules) |
| `22` | Login Not Saved (download) | The login data of the process could not be saved | Contact support |
| `23` | Start Not Confirmed (download) | The process may have started, but the portal could not confirm it | Check the process list in the portal. [Don't repeat the request automatically](./download-from-etaxes.md#if-the-start-is-not-confirmed-error-23) |
| `100` | Not Enough Balance (partners) | The partner account's balance is not enough for the download | Contact your account manager |

### Error 17: Already in the Portal

Error 17 starts no new process. It means one of two things. Which one depends on your installation, and on some installations it can change from one request to the next:

- **every** invoice in the request already has a signed qaime, or
- **at least one** ERP invoice ID in the request already exists in the portal, possibly without a signature. The whole request is rejected, new invoices included.

So don't treat 17 as proof of a signature. [Check each invoice's signature](./polling-guide.md#check-each-invoices-signature), then send only the invoices that are missing. Write your code so that it handles both cases.

### Error 20: One Process per ASAN İmza Number

Only one process can run on an ASAN İmza number at a time. While it runs, a new request for the same number is rejected with error 20, even if you only import. Send several invoices in one request, and put invoices that arrive while a process runs into the next request. A number can stay busy for about 10 minutes after its session was last active.

**Note:** The invoice-level codes below are a separate list. Inside `data.invoices`, `20` means "buyer is missing", not "Phone Busy".

## Invoice-Level Errors (err_code: 14)

When `err_code: 14`, read `data.invoices` in the order of your invoices. Each invoice has a pair of codes: `[invoice code, item code]`.

```json
{
  "err_code": 14,
  "data": {
    "invoices": [
      [0, 43]
    ]
  }
}
```

Here invoice #1 has no error of its own (`0`), but one of its items has an empty name (`43`). If the items were not checked, the second value can be an empty array.

A later check can replace an earlier code, so one pair may not show every problem. Check all items of the invoice before you send it again.

### Invoice Structure Errors

| Code | Error | Fix |
|------|-------|-----|
| `18` | `seller` not present | Add `seller` field |
| `19` | `seller` VOEN invalid | Use exactly 10 digits |
| `20` | `buyer` not present | Add `buyer` field |
| `21` | `buyer` VOEN invalid | Use exactly 10 digits |
| `22` | Main info not present | Add `main_info` field |
| `23` | Main info empty | Provide non-empty description |
| `37` | Invoice ID not present | Add `id` field |
| `38` | Invoice ID too short | Use at least 7 ASCII characters, without spaces at the ends |
| `39` | Items array missing | Add `items` array |

### Invoice Amount Errors

| Code | Error | Fix |
|------|-------|-----|
| `24` | `sum_subtotal1` not present | Add `sum_subtotal1` field |
| `25` | `sum_subtotal1` invalid | Use positive number |
| `26` | `sum_subtotal2` not present | Add `sum_subtotal2` field |
| `27` | `sum_subtotal2` invalid | Use positive number |
| `28` | `sum_total` not present | Add `sum_total` field |
| `29` | `sum_total` invalid | Use positive number |
| `30` | `sum_aksiz` invalid | Use non-negative number |
| `31` | `sum_apply_vat_amount` invalid | Use non-negative number |
| `32` | `sum_skip_vat_amount` invalid | Use non-negative number |
| `33` | `sum_vat_zero` invalid | Use non-negative number |
| `34` | `sum_vat_free` invalid | Use non-negative number |
| `35` | `sum_vat_amount` invalid | Use non-negative number |
| `36` | `sum_ttax` invalid | Use non-negative number |

### Special Invoice Type Errors

| Code | Error | Fix |
|------|-------|-----|
| `61` | Invoice type not supported | Use `default` or `avans`. `goodsTransfer` works only where your installation supports it |
| `62` | Avans invoice not found | Check the advance qaime you refer to |
| `63` | Source warehouse missing | Add `from_wh` for a goods transfer |
| `64` | Destination warehouse missing | Add `to_wh` for a goods transfer |

## Item-Level Errors

These errors indicate problems with individual line items:

### Item Structure Errors

| Code | Error | Fix |
|------|-------|-----|
| `40` | Item ID not present | Add `id` field to item |
| `41` | Item ID invalid | Use exactly 10 digits |
| `42` | Item name not present | Add `name` field |
| `43` | Item name empty | Provide product name |
| `44` | Unit not present | Add `unit` field |
| `45` | Unit empty | Provide unit (e.g., "pcs", "kg") |
| `50` | Barcode not present | Send a string of digits |
| `51` | Reserved | Barcodes must still contain only digits: they are checked during the import |

### Item Amount Errors

| Code | Error | Fix |
|------|-------|-----|
| `46` | Unit price not present | Add `unit_price` field |
| `47` | Unit price invalid | Use positive number |
| `48` | Quantity not present | Add `quantity` field |
| `49` | Quantity invalid | Use positive number |
| `52`, `53` | `subtotal1` not present / not positive | Use positive number |
| `54`, `55` | `subtotal2` not present / not positive | Use positive number |
| `56`, `57` | `total` not present / not positive | Use positive number |
| `58`, `59` | `aksiz` / `aksizgrade` invalid | Use non-negative number |
| `60`, `61` | `apply_vat_amount` / `skip_vat_amount` invalid | Use non-negative number |
| `62`, `63` | `vat_zero` / `vat_free` invalid | Use non-negative number |
| `64`, `65` | `vat_amount` / `transport_tax` invalid | Use non-negative number |

## Deletion Errors

The deletion endpoints use some of the same numbers with other meanings.

| Endpoint | Code | Meaning |
|----------|------|---------|
| `/inv/delete` | `15` | Too many IDs in one request (the limit is 500) |
| `/inv/delete` | `16` | Wrong company |
| `/inv/delete` | `17` | Some IDs don't match unsubmitted invoices that can be deleted |
| `/inv/delete` | `18` | A linked qaime is no longer portal-only |
| `/etx/delete` | `17` | The search by serie and number failed, or the qaime was not found |
| `/etx/delete` | `18` | The portal could not read the matching qaimes |
| `/etx/delete` | `19` | The number of qaimes that can be deleted doesn't match your list. Check the seller, the folder, `Is_signed` and repeated numbers |

## Common Error Scenarios

### Scenario 1: Authentication Fails

**Error:**
```json
{
  "res": 0,
  "err_code": 5,
  "err_msg": ""
}
```

**Checklist:**
- ✅ Username/password correct?
- ✅ Token still valid?
- ✅ Using correct authentication method?
- ✅ Header name is `x-vatpapikey`?

### Scenario 2: Invalid Invoice Structure

**Error:**
```json
{
  "res": 0,
  "err_code": 14,
  "err_msg": "",
  "data": {
    "invoices": [[37, 43]]
  }
}
```

**Interpretation:**
- The pair belongs to invoice #1
- Invoice code 37: Invoice ID missing
- Item code 43: Item name is empty

**Fix:**
```json
{
  "invoices": [{
    "id": "INV-2025-001",  // ← Added (fixes error 37)
    "main_info": "Sale",
    "seller": "1234567890",
    "buyer": "0987654321",
    "sum_subtotal1": 100,
    "sum_subtotal2": 100,
    "sum_total": 100,
    "items": [{
      "id": "1000000001",
      "name": "Product Name",  // ← Added (fixes error 43)
      "unit": "pcs",
      "unit_price": 100,
      "quantity": 1,
      "barcode": "1000000001000",
      "subtotal1": 100,
      "subtotal2": 100,
      "total": 100
    }]
  }]
}
```

### Scenario 3: VOEN Issues

**Error:**
```json
{
  "res": 0,
  "err_code": 14,
  "err_msg": "",
  "data": {
    "invoices": [[20, 0]]
  }
}
```

**Fix:**
```json
{
  "seller": "1234567890",  // Exactly 10 digits
  "buyer": "0987654321"    // Exactly 10 digits
}
```

### Scenario 4: Process Errors

**Error in Process Status:**
```json
{
  "status": 3,
  "status_desc": "Process Finalized With Error",
  "stats": {
    "etx_exception": ["Invalid VOEN: 1111111111"]
  }
}
```

**Note:** This is NOT a validation error (err_code 14). The invoice structure was correct, but e-taxes rejected it for business reasons (e.g., invalid VOEN in e-taxes system).

**What to do:** If e-taxes rejected the invoice data, as here, fix the data first: sending the same data again gives the same answer. Otherwise a status 3 can still leave some invoices signed, so [check each signature](./polling-guide.md#check-each-invoices-signature) and [resend](./polling-guide.md#resending-a-request) only the invoices that are not signed, with the same ERP IDs.

## Debugging Tips

### 1. Check Response Structure

Always inspect the full response:

```javascript
fetch(url, options)
  .then(res => res.json())
  .then(data => {
    console.log('Full response:', JSON.stringify(data, null, 2));
    
    if (data.err_code !== 0) {
      console.error('Error:', data.err_code);
      if (data.err_code === 14) {
        console.error('Invoice errors:', data.data.invoices);
      }
    }
  });
```

### 2. Validate Before Sending

```javascript
function validateInvoice(invoice) {
  const errors = [];
  
  if (!invoice.id || invoice.id.length < 7) {
    errors.push('Invoice ID must be at least 7 characters');
  }
  
  if (!invoice.seller || invoice.seller.length !== 10) {
    errors.push('Seller VOEN must be exactly 10 digits');
  }
  
  if (!invoice.buyer || invoice.buyer.length !== 10) {
    errors.push('Buyer VOEN must be exactly 10 digits');
  }
  
  if (!invoice.main_info || invoice.main_info.trim() === '') {
    errors.push('Main info is required');
  }
  
  if (!invoice.items || invoice.items.length === 0) {
    errors.push('At least one item required');
  }
  
  invoice.items?.forEach((item, idx) => {
    if (!item.name || item.name.trim() === '') {
      errors.push(`Item ${idx + 1}: Name is required`);
    }
    if (!item.id || item.id.length !== 10) {
      errors.push(`Item ${idx + 1}: ID must be 10 digits`);
    }
  });
  
  return errors;
}

// Usage
const errors = validateInvoice(myInvoice);
if (errors.length > 0) {
  console.error('Validation errors:', errors);
  // Don't send request
} else {
  // Send request
}
```

### 3. Log All Requests

```javascript
// Wrapper for all API calls
async function callVatPortalAPI(endpoint, payload) {
  const timestamp = new Date().toISOString();
  
  console.log(`[${timestamp}] Request to ${endpoint}:`, 
    JSON.stringify(payload, null, 2));
  
  try {
    const response = await fetch(endpoint, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'x-vatpapikey': API_TOKEN
      },
      body: JSON.stringify(payload)
    });
    
    const data = await response.json();
    
    console.log(`[${timestamp}] Response:`, 
      JSON.stringify(data, null, 2));
    
    if (data.err_code !== 0) {
      console.error(`[${timestamp}] Error ${data.err_code}`);
    }
    
    return data;
  } catch (error) {
    console.error(`[${timestamp}] Network error:`, error);
    throw error;
  }
}
```

## Error Code Quick Reference

### Critical Errors (Stop Execution)
- **5** - Auth failed → Fix credentials
- **14** - Validation failed → Fix invoice data
- **7, 8** - Company not found or no access → Check the subdomain and `phone`
- **15** - No usable ASAN number → Configure in portal

### Check First, Then Retry
- **10–13, 16, 21** - The process could not start → Check whether it started, then send again
- **20** - Phone busy → Send the invoices with the next request, after the running process ends

### Client Errors (Fix Code)
- **1, 2, 3** - Request format → Fix request structure
- **4, 6** - Missing data → Add required fields

### Already in the Portal
- **17** - Check each invoice's signature. Signed invoices are done

## Need Help?

Can't figure out an error?

1. **Search this doc** - Use Ctrl+F to find error code
2. **Check examples** - See [examples section](./examples.md)
3. **Validate JSON** - Use online JSON validator
4. **Test with curl** - Isolate the issue
5. **Contact support** - With full error details

---

[← Back to Documentation](../README.md) | [View Examples →](./examples.md)
