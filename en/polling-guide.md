# Polling Best Practices

**Available since:** v1.0 (June 1, 2021)

## Overview

Many VatPortal API operations are asynchronous, meaning they return a process ID immediately and continue working in the background. To check the status of these operations, you need to poll the `POST /job/read_proc_status` endpoint.

This guide provides best practices for implementing efficient and reliable polling.

---

## When to Use Polling

Poll the process status endpoint after initiating any of these operations:

- **Import & Upload Invoices** - [`POST /inv/import_upload_invoices.php`](./import-upload-invoices.md)
- **Download from E-taxes** - [`POST /etx/import`](./download-from-etaxes.md)
- **Delete E-taxes Invoices** - [`POST /etx/delete`](./delete-etaxes-invoices.md)

All these endpoints return a process ID in the response:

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

Use this `id` to poll for status updates.

---

## Recommended Polling Strategy

### Progressive Intervals (Recommended)

**Most VatPortal operations take 3-5 minutes to complete.** Using progressive intervals (starting fast, then slowing down) provides the best balance between responsiveness and server efficiency:

```javascript
async function pollProcessStatus(procId) {
  let interval = 2000; // Start at 2 seconds for responsiveness
  const maxInterval = 10000; // Cap at 10 seconds
  const startTime = Date.now();
  let attempt = 0;

  while (true) {
    attempt++;

    const response = await fetch('https://company.vatportal.az/api/job/read_proc_status', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'x-vatpapikey': 'YOUR_TOKEN'
      },
      body: JSON.stringify({ procId })
    });

    const data = await response.json();

    // Check if process is complete
    if (data.data.status === 2) {
      console.log('✅ Process completed successfully');
      return { success: true, data: data.data };
    }

    if (data.data.status === 3) {
      console.log('❌ Process completed with errors');
      return { success: false, data: data.data };
    }

    // Adjust interval based on elapsed time
    const elapsedTime = Date.now() - startTime;

    if (elapsedTime > 120000) {
      // After 2 minutes, slow to 10 seconds
      interval = 10000;
    } else if (elapsedTime > 60000) {
      // After 1 minute, slow to 5 seconds
      interval = 5000;
    }
    // First minute: keep at 2 seconds

    console.log(`⏳ Attempt ${attempt} - Status: ${data.data.status_desc} - Next poll in ${interval/1000}s...`);
    await new Promise(resolve => setTimeout(resolve, interval));
  }
}
```

**Why progressive intervals?**
- **Fast response initially**: 2-second intervals catch quick operations
- **Reduced server load**: Slower intervals for long-running processes (3-5 min avg)
- **60-70% fewer requests** for operations over 2 minutes
- **Better user experience**: Quick feedback when possible, efficient when needed

### Alternative: Exponential Backoff

For scenarios where you want mathematically increasing intervals:

```javascript
async function pollWithExponentialBackoff(procId, maxAttempts = 60) {
  let interval = 1000; // Start with 1 second
  const maxInterval = 10000; // Cap at 10 seconds

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    const response = await fetch('https://company.vatportal.az/api/job/read_proc_status', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'x-vatpapikey': 'YOUR_TOKEN'
      },
      body: JSON.stringify({ procId })
    });

    const data = await response.json();

    // Check terminal states
    if (data.data.status === 2) {
      return { success: true, data: data.data };
    }

    if (data.data.status === 3) {
      return { success: false, data: data.data };
    }

    // Wait with exponential backoff
    console.log(`⏳ Attempt ${attempt} - Waiting ${interval}ms before retry...`);
    await new Promise(resolve => setTimeout(resolve, interval));

    // Increase interval (exponential backoff: 1s → 1.5s → 2.25s → 3.37s → 5s → 7.5s → 10s)
    interval = Math.min(interval * 1.5, maxInterval);
  }

  throw new Error('Polling timeout');
}
```

### Simple Fixed Interval (Not Recommended for Production)

Only use fixed intervals for quick operations or testing:

```javascript
async function pollWithFixedInterval(procId, maxAttempts = 60) {
  const pollInterval = 2000; // 2 seconds (fixed)

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    const response = await fetch('https://company.vatportal.az/api/job/read_proc_status', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'x-vatpapikey': 'YOUR_TOKEN'
      },
      body: JSON.stringify({ procId })
    });

    const data = await response.json();

    if (data.data.status === 2) {
      return { success: true, data: data.data };
    }

    if (data.data.status === 3) {
      return { success: false, data: data.data };
    }

    await new Promise(resolve => setTimeout(resolve, pollInterval));
  }

  throw new Error('Polling timeout');
}
```

**Warning:** Fixed intervals are inefficient for VatPortal's 3-5 minute operations and create unnecessary server load.

---

## Polling Intervals by Operation Type

Different operations have different typical completion times. **Most operations average 3-5 minutes**, so progressive intervals are recommended:

| Operation | Typical Duration | Initial Interval | Progressive Schedule |
|-----------|------------------|------------------|----------------------|
| **Import & Upload** (upload: true) | **3-5 minutes** | 2 seconds | 2s (0-1min) → 5s (1-2min) → 10s (2min+) |
| **Download from E-taxes** | 3-5 minutes | 2 seconds | 2s (0-1min) → 5s (1-2min) → 10s (2min+) |
| **Delete E-taxes Invoices** | 3-5 minutes | 2 seconds | 2s (0-1min) → 5s (1-2min) → 10s (2min+) |
| **Import Only** (upload: false) | 30-60 seconds | 2 seconds | 2s (fixed) - completes quickly |

**Note:** Actual duration depends on:
- Number of invoices being processed
- E-taxes system response time
- Network latency
- Whether PIN codes need to be entered
- Server load during peak hours

---

## Process Status Values

When polling, check the `status` field in the response:

```json
{
  "res": 1,
  "err_code": 0,
  "data": {
    "status": 2,
    "status_desc": "Process Finalized Successfully",
    "stats": {
      "imported": 5,
      "packet_created": 1,
      "login_done": true
    }
  }
}
```

### Status Codes

| Status | Description | Action |
|--------|-------------|--------|
| `0` | Waiting to start | Continue polling. Don't start a new import |
| `1` | Process running | Continue polling. Don't start a new import |
| `2` | Process completed successfully | Stop polling, then [check each invoice's signature](#check-each-invoices-signature) |
| `3` | Process completed with errors | Stop polling, [check each invoice's signature](#check-each-invoices-signature), then [resend](#resending-a-request) only what is not signed |

**Important:** Only `2` and `3` are terminal states. Keep polling for any other status.

**`invoice_signed` covers the whole process, not a single invoice.** A process can end in status `3` with `invoice_signed: true`: an error was recorded, but some or all of the qaimes may already be signed. The number in `stats.qaime_created` counts created qaimes, not signatures.

When it signs, the portal checks e-taxes for about 2 minutes (up to 12 times, every 10 seconds). If the signature isn't confirmed in that time, the process ends in status `3`.

**`NEED RETRY` in `etx_exception`** does not mean that every invoice failed. Check each one.

---

## Handling Upload Operations with PIN Codes

When `upload: true`, the process requires PIN code confirmation:

### Monitoring for PIN1 (Login)

```javascript
async function monitorForPIN1(procId) {
  while (true) {
    let response = await checkProcessStatus(procId);

    if (response.data.stats.pin1_code) {
      console.log(`📱 PIN1 code received: ${response.data.stats.pin1_code}`);
      console.log('⚠️ User must confirm this code via ASAN login');

      // Notify user to check their phone
      notifyUser('Please check your ASAN phone and confirm PIN1 code');

      // Continue polling to detect when login is done
      while (!response.data.stats.login_done) {
        await sleep(2000);
        response = await checkProcessStatus(procId);
      }

      console.log('✅ Login confirmed');
      break;
    }

    await sleep(2000);
  }
}
```

### Monitoring for PIN2 (Signing)

```javascript
async function monitorForPIN2(procId) {
  while (true) {
    let response = await checkProcessStatus(procId);

    if (response.data.stats.pin2_code) {
      console.log(`📱 PIN2 code received: ${response.data.stats.pin2_code}`);
      console.log('⚠️ User must confirm this code to sign invoices');

      // Notify user to check their phone
      notifyUser('Please check your ASAN phone and confirm PIN2 code to sign');

      // Continue polling to detect when the signature is confirmed on the phone
      while (!response.data.stats.invoice_signed) {
        await sleep(2000);
        response = await checkProcessStatus(procId);
      }

      // Not final yet: wait for the process to end, then check each invoice
      console.log('✅ Signature confirmed on the phone');
      break;
    }

    await sleep(2000);
  }
}
```

---

## Complete Example: Full Workflow with Polling

```javascript
async function uploadInvoicesWithPolling(invoices) {
  try {
    // Step 1: Initiate upload
    console.log('📤 Starting invoice upload...');
    const uploadResponse = await fetch('https://company.vatportal.az/api/inv/import_upload_invoices.php', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'x-vatpapikey': 'YOUR_TOKEN'
      },
      body: JSON.stringify({
        upload: true,
        use_old_sys: false,
        invoices: invoices
      })
    });

    const uploadData = await uploadResponse.json();

    if (uploadData.err_code !== 0) {
      throw new Error(`Upload failed: ${uploadData.err_msg}`);
    }

    const procId = uploadData.data.id;
    console.log(`✅ Upload initiated. Process ID: ${procId}`);

    // Step 2: Monitor for import completion
    console.log('⏳ Monitoring import progress...');
    await waitForImport(procId);

    // Step 3: Monitor for PIN1
    console.log('⏳ Waiting for PIN1 code...');
    await monitorForPIN1(procId);

    // Step 4: Monitor for packet upload
    console.log('⏳ Uploading packets to e-taxes...');
    await waitForUpload(procId);

    // Step 5: Monitor for PIN2
    console.log('⏳ Waiting for PIN2 code...');
    await monitorForPIN2(procId);

    // Step 6: Wait for final completion
    console.log('⏳ Finalizing...');
    const finalStatus = await pollUntilComplete(procId);

    if (finalStatus.status === 2) {
      console.log('🎉 Process completed. Now check each invoice\'s signature');
      console.log(`📊 Stats: ${JSON.stringify(finalStatus.stats, null, 2)}`);
      return { success: true, stats: finalStatus.stats };
    } else {
      console.log('❌ Process completed with errors');
      console.log(`⚠️ Error: ${finalStatus.stats.etx_exception}`);
      return { success: false, error: finalStatus.stats.etx_exception };
    }

  } catch (error) {
    console.error('💥 Error:', error.message);
    throw error;
  }
}

// Helper function to poll until complete
async function pollUntilComplete(procId, maxAttempts = 60) {
  let interval = 2000; // 2 seconds

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    const response = await checkProcessStatus(procId);

    if (response.data.status === 2 || response.data.status === 3) {
      return response.data;
    }

    console.log(`⏳ Attempt ${attempt}/${maxAttempts}...`);
    await sleep(interval);
  }

  throw new Error('Polling timeout');
}

function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}
```

---

## Check Each Invoice's Signature

A process status is not enough to know which invoices are signed, and neither is a qaime number alone. After status `2` or `3`, check each invoice:

1. Get the qaime numbers with [`POST /inv/read_invoices`](./import-upload-invoices.md#read-invoices-with-qaime-numbers). It links your ERP ID (`id`) to the `qaime`.
2. Call `POST /job/read_proc_data` for **every** process you started for these invoices. A resend may not repeat what an earlier process already did.
3. In `data.etax_invoices`, find the records whose `bol` is the invoice's qaime number. If one of them has the task `SIGN` or `SIGN_CONFIRM`, that qaime is signed.

```json
{
  "res": 1,
  "err_code": 0,
  "data": {
    "invoices": [
      {
        "iid": "3101",
        "task": "IMPORT",
        "output": "{}",
        "main_info": "Order 123",
        "add_info": ""
      }
    ],
    "etax_invoices": [
      {
        "etiid": "4201",
        "task": "SIGN",
        "output": "{\"etax_number\":\"MT2612 10000001\"}",
        "bol": "MT2612 10000001",
        "main_info": "Order 123",
        "add_info": ""
      }
    ],
    "packets": []
  }
}
```

| Task | Meaning |
|------|---------|
| `IMPORT` | The portal imported the invoice |
| `IMPORT_CONFIRM` | The portal used an invoice it already had |
| `UPLOAD`, `CREATE_EPORTAL` | A qaime number was recorded. Not a signature |
| `CRT_EPORTAL_CONFIRM` | The qaime already existed. Not a signature |
| `SIGN` | **Signed** in this process |
| `SIGN_CONFIRM` | **Signed** earlier: the portal found the qaime in the sent folder |

The arrays are a history of tasks, so the same invoice can appear several times. Match records by number, not by position.

```javascript
async function callApi(path, body) {
  const response = await fetch(`https://company.vatportal.az/api/${path}`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-vatpapikey': 'YOUR_TOKEN'
    },
    body: JSON.stringify(body)
  });
  return response.json();
}

// Returns the ERP IDs whose qaime is signed
async function findSigned(ids, procIds) {
  const found = await callApi('inv/read_invoices', { ids });
  const signedQaimes = new Set();

  for (const procId of procIds) {
    const details = await callApi('job/read_proc_data', { procId });
    for (const record of details.data.etax_invoices || []) {
      if (record.task === 'SIGN' || record.task === 'SIGN_CONFIRM') {
        signedQaimes.add(record.bol);
      }
    }
  }

  return new Set(
    found.data.invoices
      .filter(invoice => invoice.qaime && signedQaimes.has(invoice.qaime))
      .map(invoice => invoice.id)
  );
}
```

---

## Resending a Request

A process that ends in status `3` may still have signed some of its invoices. Settle it in this order:

1. **Wait until the process ends.** A timeout or a lost HTTP response does not mean it failed. Look up the ERP IDs with `read_invoices` before you send anything again.
2. **[Check each invoice's signature](#check-each-invoices-signature).** Signed invoices are done: don't send them again.
3. **Send the unsigned invoices again**, complete, with `upload: true` and the **same ERP invoice IDs**. A new ID for the same sale can create a second qaime.
4. **Check the new process the same way.** Keep the numbers of all processes.

On a resend the portal looks for the draft qaime that the earlier send created and signs it, or finds it already signed in the sent folder. So a resend with the same ID does not create a second qaime. The ASAN phone may ask for PIN1 and PIN2 again. A request can mix resent invoices with new ones, but don't send the same ID twice in one request or in parallel requests.

Two answers you may get when you send a request:

| Code | Meaning | What to do |
|------|---------|------------|
| `20` | Phone Busy: a process is already running on this ASAN İmza number. The request was not queued | Send the invoices again after the running process ends |
| `17` | The invoices, or at least one of them, are already in the portal. No new process started | Check each signature. See [Error 17](./error-codes.md#error-17-already-in-the-portal) |

**If a resend of an unsigned invoice returns `17`,** stop. On some installations the portal rejects every ID it already has, signed or not. Don't change the ID: send the ERP ID and the process number to support@amr.az.

If e-taxes rejected the invoice data (for example an invalid VOEN in `etx_exception`), fix the data first: sending the same data again gives the same answer.

This example uses `callApi` and `findSigned` from above:

```javascript
// Send the invoices until each one is signed
async function uploadUntilSigned(request, maxSends = 3) {
  const procIds = []; // keep the number of every process
  let unsigned = request.invoices;

  for (let send = 1; send <= maxSends; send++) {
    const result = await callApi('inv/import_upload_invoices.php', {
      ...request,
      upload: true,
      invoices: unsigned // the same data and the same ERP IDs
    });

    if (result.err_code === 20) {
      // Phone Busy: wait for the running process to end, then send again
      await sleep(60000);
      continue;
    }

    if (result.err_code !== 0 && result.err_code !== 17) {
      // Fix the request first (see Error Codes)
      return { success: false, errCode: result.err_code, procIds };
    }

    if (result.err_code === 0) {
      procIds.push(result.data.id);
      await pollUntilComplete(result.data.id); // ends in status 2 or 3
    }

    const signed = await findSigned(unsigned.map(invoice => invoice.id), procIds);
    unsigned = unsigned.filter(invoice => !signed.has(invoice.id));

    if (unsigned.length === 0) {
      return { success: true, procIds };
    }

    if (result.err_code === 17) {
      // Already in the portal but not signed: contact support
      break;
    }
  }

  return { success: false, unsigned: unsigned.map(invoice => invoice.id), procIds };
}
```

---

## Best Practices

### ✅ DO

- **Use progressive or exponential backoff** - Essential for 3-5 minute operations to reduce server load
- **Start with 2-second intervals** - Provides good responsiveness initially
- **Slow down after 1-2 minutes** - Most operations are still running, reduce polling frequency
- **Poll until completion** - Continue polling until status is 2 (success) or 3 (error), the process will always finish
- **Monitor terminal states** (status 2 or 3) to stop polling
- **Handle errors gracefully** - check `etx_exception` field for e-taxes errors
- **Notify users** when PIN codes are required
- **Log polling attempts** for debugging and monitoring
- **Use token authentication** instead of username/password for better security

### ❌ DON'T

- **Don't use fixed intervals for long operations** - Creates unnecessary load for 3-5 minute processes
- **Don't poll faster than 1 second** - Minimum interval should be 1 second
- **Don't poll indefinitely** - Always set a maximum attempt limit
- **Don't ignore status codes** - Check both `status` and `err_code`
- **Don't skip error handling** - Process may complete with status 3 (errors)
- **Don't poll after completion** - Stop when status is 2 or 3
- **Don't use the GET method** - `read_proc_status` is a POST endpoint
- **Don't poll all processes simultaneously** - Sequential processing reduces server load

---

## Error Handling During Polling

### Check for E-taxes Errors

```javascript
async function checkForErrors(procId) {
  const response = await checkProcessStatus(procId);

  // Check for e-taxes exceptions
  if (response.data.stats.etx_exception) {
    const errors = response.data.stats.etx_exception;

    if (errors.includes('NEED RETRY')) {
      console.log('⚠️ E-taxes system busy - operation will be retried automatically');
      // Continue polling - system will retry
    } else {
      console.log('❌ E-taxes error:', errors);
      // These are business logic errors (invalid VOEN, amounts don't match, etc.)
      // Stop polling and report error
      throw new Error(`E-taxes error: ${errors.join(', ')}`);
    }
  }
}
```

### Handling Network Errors

```javascript
async function pollWithRetry(procId) {
  const maxNetworkRetries = 3;
  let networkRetry = 0;

  while (networkRetry < maxNetworkRetries) {
    try {
      const response = await checkProcessStatus(procId);
      networkRetry = 0; // Reset on success

      // Process response...

    } catch (error) {
      networkRetry++;
      console.log(`⚠️ Network error (${networkRetry}/${maxNetworkRetries}): ${error.message}`);

      if (networkRetry >= maxNetworkRetries) {
        throw new Error('Network error: Failed to connect after retries');
      }

      // Wait before retry
      await sleep(2000 * networkRetry); // Increasing backoff
    }
  }
}
```

---

## Performance Optimization

### Batch Processing

Only one process can run on an ASAN İmza number at a time: while it runs, a new upload for the same number is rejected with error `20` (Phone Busy). Put several invoices in one request, and send invoices that arrive while a process runs in the next request.

When uploading multiple batches, don't poll all processes simultaneously:

```javascript
// ❌ BAD: Polling all at once
const processes = await Promise.all(batches.map(batch => uploadBatch(batch)));
await Promise.all(processes.map(proc => pollUntilComplete(proc.id)));

// ✅ GOOD: Sequential processing
for (const batch of batches) {
  const proc = await uploadBatch(batch);
  await pollUntilComplete(proc.id);
  console.log(`✅ Batch ${batch.id} complete`);
}
```

### Use Process Data for Detailed Info

For detailed progress information, use `POST /job/read_proc_data`:

```javascript
async function getDetailedProgress(procId) {
  const response = await fetch('https://company.vatportal.az/api/job/read_proc_data', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-vatpapikey': 'YOUR_TOKEN'
    },
    body: JSON.stringify({ procId })
  });

  const data = await response.json();

  // Get detailed invoice processing info
  console.log('Invoices processed:', data.data.invoices);
  console.log('E-tax invoices:', data.data.etax_invoices);

  return data.data;
}
```

---

## Testing Your Polling Implementation

### Test with Import-Only First

Start by testing with `upload: false` to verify basic polling:

```javascript
// Simpler test case - no PIN codes required
const testResponse = await uploadInvoices({
  upload: false,  // No e-taxes interaction
  invoices: [testInvoice]
});

const result = await pollUntilComplete(testResponse.data.id);
console.log('Test result:', result);
```

### Mock Response for Development

```javascript
// Mock for testing polling logic
function mockProcessStatus(attempt) {
  if (attempt < 5) {
    return { data: { status: 1, stats: {} } }; // Running
  } else if (attempt < 10) {
    return { data: { status: 1, stats: { imported: 1 } } }; // Import done
  } else {
    return { data: { status: 2, stats: { imported: 1 } } }; // Complete
  }
}
```

---

## Monitoring and Logging

### Recommended Log Format

```javascript
function logPollAttempt(attempt, procId, status) {
  const timestamp = new Date().toISOString();
  console.log(JSON.stringify({
    timestamp,
    event: 'poll_attempt',
    attempt,
    procId,
    status: status.status,
    status_desc: status.status_desc,
    stats: status.stats
  }));
}
```

### Metrics to Track

- Total polling attempts
- Average time to completion by operation type
- Frequency of timeout errors
- Frequency of e-taxes errors
- Average time for PIN code confirmation

---

## Related Documentation

- [Import & Upload Invoices](./import-upload-invoices.md) - Main upload endpoint
- [Download from E-taxes](./download-from-etaxes.md) - Download endpoint
- [Delete E-taxes Invoices](./delete-etaxes-invoices.md) - Delete endpoint
- [Error Codes](./error-codes.md) - Complete error reference

---

[← Back to Documentation](./README.md)
