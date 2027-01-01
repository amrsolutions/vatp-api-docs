# Delete E-taxes Invoices

**Available since:** v1.0 (June 1, 2021)

## Overview

This endpoint deletes qaimes from e-taxes.gov.az. It works for drafts and for signed qaimes that are still waiting for the counterparty's approval. The qaime stays in the portal and becomes unsubmitted and unsigned again.

## Important Notes

⚠️ **Critical Warnings:**
- The qaime is deleted from **e-taxes.gov.az only**. To remove it from the portal too, see [After the Deletion](#after-the-deletion)
- The request is checked as a whole: if one qaime can't be deleted, the deletion doesn't start
- Once the process has started, it can still fail partway. See [When Only Some Are Deleted](#when-only-some-are-deleted)
- Only specific invoice statuses can be deleted (see below)
- This operation is **irreversible** once completed
- Returns a process ID for monitoring the deletion progress
- The response only shows that the process started. Check its result before you treat a qaime as deleted
- This feature must be enabled for your portal

## When to Use This Endpoint

Use `POST /api/etx/delete` when you need to delete invoices by their e-taxes qaime number (serie/number format).

### Deletable Invoice Statuses

Invoices can be deleted if they are:
1. **Draft invoices** - Not yet submitted to e-taxes
2. **Signed invoices** - Submitted and signed, but waiting for approval from counterparty

### Cannot Delete

You **cannot** delete invoices that are:
- ❌ Already approved by both parties
- ❌ Cancelled through the official cancellation process
- ❌ In any final/completed status

## Comparison with Other Deletion Endpoints

| Feature | `/api/etx/delete` | `/api/inv/delete` |
|---------|-------------------|-------------------|
| **Identifies invoices by** | Qaime serie/number | ERP ID |
| **Deletes from** | E-taxes only | Portal only |
| **Can delete signed invoices** | ✅ Yes (if pending approval) | ❌ No |
| **Can delete drafts** | ✅ Yes | ✅ Only if not uploaded to e-taxes |
| **Returns process ID** | ✅ Yes (async operation) | ❌ No (direct) |
| **IDs per request** | - | 1–500 different IDs |
| **Use case** | Delete from e-taxes system | Delete local drafts only |

See [Delete Unsubmitted Invoices](./import-upload-invoices.md#delete-unsubmitted-invoices) for `/api/inv/delete`.

---

## Endpoint

```
POST https://<company>.vatportal.az/api/etx/delete
```

## Request Parameters

| Parameter | Description | Required | Default |
|-----------|-------------|----------|---------|
| `username` | Portal username | Yes | - |
| `password` | Portal password | Yes | - |
| `serialNumbers` | Array of qaime serie/numbers to delete | Yes | - |
| `Is_signed` | Whether the invoices in the array are signed | No | `false` |

### Serial Number Format

The `serialNumbers` parameter must contain qaime numbers in the **"SERIE NUMBER"** format:

- **Format:** `"SERIE NUMBER"` (serie, space, number)
- **Example:** `"MT2401 10000000"`
- **Serie:** letters and digits, for example `MT2401`
- **Number:** digits, for example `10000000`

**Important:** All invoices in the `serialNumbers` array must be in the same folder (either all in draft folder or all in sent folder).

### Is_signed Parameter

The letter case matters: write `Is_signed` with a capital **I**. Any other spelling, such as `is_signed`, is ignored without an error, and the default (drafts) applies.

- `false` (default) - Invoices are in the **draft** folder
- `true` - Invoices are in the **sent** folder (signed, awaiting approval)

---

## Request Examples

### Example 1: Delete Draft Invoices

```json
{
  "username": "myusername",
  "password": "mypassword",
  "serialNumbers": [
    "AA2401 10000001",
    "AA2401 10000002",
    "AA2401 10000003"
  ],
  "Is_signed": false
}
```

### Example 2: Delete Signed Invoices (Awaiting Approval)

```json
{
  "username": "myusername",
  "password": "mypassword",
  "serialNumbers": [
    "MT2412 25000100",
    "MT2412 25000101"
  ],
  "Is_signed": true
}
```

### Example 3: Using Token Authentication

```bash
curl -X POST https://company.vatportal.az/api/etx/delete \
  -H "x-vatpapikey: YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "serialNumbers": ["AA2501 10000050"],
    "Is_signed": false
  }'
```

---

## Response

### Success Response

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

**Response Fields:**

| Field | Description |
|-------|-------------|
| `err_code` | Error code (0 = success) |
| `err_msg` | Error message (empty on success) |
| `data.id` | Process ID for monitoring the deletion |

### Error Response

```json
{
  "err_code": 19,
  "err_msg": ""
}
```

---

## Monitoring the Deletion Process

Since deletion is an asynchronous operation, use the process ID to monitor progress:

### Check Process Status

```bash
curl -X POST https://company.vatportal.az/api/job/read_proc_status \
  -H "Content-Type: application/json" \
  -d '{
    "username": "myusername",
    "password": "mypassword",
    "procId": 12345
  }'
```

### Status Response

```json
{
  "res": 1,
  "err_code": 0,
  "data": {
    "status": 2,
    "status_desc": "Process Finalized Successfully",
    "stats": {
      "deleted": 3
    }
  }
}
```

**Status Codes:**
- `0` - Waiting
- `1` - Running
- `2` - Process completed successfully
- `3` - Process completed with errors

---

## Complete Workflow Example

```bash
# Step 1: Initiate deletion
curl -X POST https://company.vatportal.az/api/etx/delete \
  -H "Content-Type: application/json" \
  -d '{
    "username": "myuser",
    "password": "mypass",
    "serialNumbers": [
      "AA2501 10000001",
      "AA2501 10000002"
    ],
    "Is_signed": false
  }'

# Response: {"err_code": 0, "data": {"id": 123}}

# Step 2: Monitor deletion progress
curl -X POST https://company.vatportal.az/api/job/read_proc_status \
  -H "Content-Type: application/json" \
  -d '{
    "username": "myuser",
    "password": "mypass",
    "procId": 123
  }'

# Response: {"status": 2, "status_desc": "Process Finalized Successfully"}
```

---

## Error Handling

### Common Errors

| Error Code | Description | Solution |
|------------|-------------|----------|
| 4 | Empty username or password | Provide valid credentials |
| 5 | Invalid username or password | Check credentials |
| 17 | The search by serie and number failed, or the qaime was not found | Verify qaime numbers |
| 18 | The portal could not read the matching qaimes | Try again later or contact support |
| 19 | The number of qaimes that can be deleted doesn't match your list | See below |

These codes are only for this endpoint. In an import, `17` has [another meaning](./error-codes.md#error-17-already-in-the-portal).

### Error Code 19: The List Doesn't Match

The portal found a different number of deletable qaimes than you listed. This happens when:
- A qaime belongs to another seller
- The same number is in the list twice
- The qaime is in the wrong folder (check `Is_signed` parameter)
- The qaime status doesn't allow deletion (already approved, etc.)

**Solution:**
1. Verify the qaime serie/number is correct
2. Check if invoices are signed or draft (set `Is_signed` correctly)
3. Verify invoice status in portal
4. Ensure all invoices in the array are in the same folder

### When Only Some Are Deleted

**Before the process starts,** the portal checks the whole list. If one number is missing, can't be deleted or is in the other folder, the request returns an error and nothing is deleted:

```json
{
  "serialNumbers": [
    "AA2501 10000001",  // can be deleted
    "AA2501 10000002",  // can be deleted
    "XX9999 99999999"   // not found: the whole request is rejected
  ]
}
```

**After the process starts,** there is no such guarantee. Always check its final status. If it ends in status `3`, some of the qaimes may already be deleted, so check each one before you send the request again.

## After the Deletion

The qaime stays in the portal as unsubmitted and unsigned. The portal also removes the qaime number from the linked ERP invoice.

To delete it from the portal for good, call [`/api/inv/delete`](./import-upload-invoices.md#delete-unsubmitted-invoices) with the ERP ID.

---

## Best Practices

### ✅ DO

- **Verify invoice status** before deletion
- **Use the correct `Is_signed` parameter** (match the folder)
- **Monitor the process** using the returned process ID
- **Keep all invoices in same folder** (all draft OR all signed)
- **Log deletion requests** for audit purposes
- **Verify deletion completed** before confirming to users

### ❌ DON'T

- **Mix draft and signed invoices** in the same request
- **Delete without verification** - operation is irreversible
- **Ignore process monitoring** - deletion may fail silently
- **Retry immediately** on error - investigate the cause first
- **Delete approved invoices** - use official cancellation instead

---

## Security Considerations

### Authorization

- Only authorized portal users can delete invoices
- Token-based authentication is recommended for security
- Deletion operations are logged in the system

### Audit Trail

The system maintains logs of:
- Who deleted the invoices
- When they were deleted
- Which invoices were deleted
- Whether deletion succeeded or failed

---

## Use Cases

### Use Case 1: Bulk Delete Draft Invoices

**Scenario:** ERP system created invoices with errors, need to delete and recreate

```json
{
  "username": "erp_user",
  "password": "secure_pass",
  "serialNumbers": [
    "AA2501 10000010",
    "AA2501 10000011",
    "AA2501 10000012",
    "AA2501 10000013",
    "AA2501 10000014"
  ],
  "Is_signed": false
}
```

### Use Case 2: Delete Signed Invoice Pending Approval

**Scenario:** Signed invoice sent to counterparty, but contains error. Delete and resend corrected version.

```json
{
  "username": "finance_user",
  "password": "secure_pass",
  "serialNumbers": [
    "MT2412 25000100"
  ],
  "Is_signed": true
}
```

### Use Case 3: Cleanup Test Invoices

**Scenario:** Development/testing created invoices that need removal

```json
{
  "username": "test_user",
  "password": "test_pass",
  "serialNumbers": [
    "TEST01 99990001",
    "TEST01 99990002"
  ],
  "Is_signed": false
}
```

---

## Migration Guide

If you're currently using `/api/inv/delete` and need to delete from e-taxes:

### Before (Portal Only)

```json
POST /api/inv/delete
{
  "username": "user",
  "password": "pass",
  "ids": ["ERP-INV-001", "ERP-INV-002"]  // ERP IDs
}
```

### After (E-taxes)

```json
POST /api/etx/delete
{
  "username": "user",
  "password": "pass",
  "serialNumbers": ["AA2501 10000001", "AA2501 10000002"],  // Qaime numbers
  "Is_signed": false
}
```

**Key Differences:**
1. Use qaime serie/number instead of ERP ID
2. Specify if invoices are signed
3. Monitor using process ID
4. Deletes from e-taxes. The qaime stays in the portal as unsubmitted

---

## Related Endpoints

- [Import & Upload Invoices](./import-upload-invoices.md) - Create and upload invoices
- [Download from E-taxes](./download-from-etaxes.md) - Download invoices from e-taxes
- [Polling Best Practices](./polling-guide.md) - Monitor process progress efficiently
- [Error Codes](./error-codes.md) - Complete error reference

---

## Next Steps

- [Read about invoice statuses →](./invoice-types.md)
- [Learn about error handling →](./error-codes.md)
- [See authentication methods →](./authentication.md)

---

[← Back to Documentation](./README.md)
