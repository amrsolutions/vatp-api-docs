# VatPortal API Documentation

**Automate your Azerbaijan e-taxes workflow**

Connect your ERP system directly to e-taxes.gov.az. Upload invoices, sign electronically, and retrieve qaime numbers automatically.

The API is part of [VAT Portal](https://vatportal.az/en), AMR Solutions' platform that connects ERPs to e-taxes.gov.az. No account yet? [Request access →](https://vatportal.az/en/contact) or call [(+994 50) 229 60 55](tel:+994502296055) · [About the e-taxes.gov.az API integration](https://vatportal.az/en/solutions/e-taxes-api-inteqrasiyasi)

---

## 👋 New to VatPortal API?

**Get started in 5 minutes** • No complex setup • Production-ready

[**🚀 Quick Start Guide**](./quickstart.md) &nbsp;&nbsp;&nbsp; [**🤝 I'm a Partner**](./partner-integration.md) &nbsp;&nbsp;&nbsp; [**📞 Get Support**](#-support)

### 🧪 Interactive API Testing

**[Try the API in your browser →](../swagger.html)**

Test all endpoints with your own subdomain and credentials using our interactive Swagger UI documentation.


---

## Choose Your Integration Path

### 🏢 Enterprise Customer
**Single company integration** • Direct control • Simple authentication

Perfect if you're integrating **one company's ERP** with e-taxes.

**Your subdomain:** `yourcompany.vatportal.az`

[**Start Enterprise Integration →**](./quickstart.md)

### 🤝 Partner / Service Provider
**Multi-customer integration** • Bulk operations • Customer segregation

Perfect if you **manage multiple companies** and need to operate on their behalf.

**Your subdomain:** `partnername.vatportal.az` • Requires `phone` parameter

[**Start Partner Integration →**](./partner-integration.md)

---

## 🎯 What do you want to do?

**Most common tasks:**

- **📤 Upload invoices to e-taxes** → [Import & Upload Guide](./import-upload-invoices.md)
- **📥 Download invoices from e-taxes** → [Download Guide](./download-from-etaxes.md)
- **🔐 Setup authentication & tokens** → [Authentication Setup](./authentication.md)
- **⚠️ Troubleshoot errors** → [Error Codes Reference](./error-codes.md)
- **📋 See real examples** → [Code Examples](./examples.md)

---

## 🔑 Key Features

- ✅ Import and upload invoices to e-taxes.gov.az
- ✅ Electronic signature support
- ✅ Retrieve qaime numbers and invoice data
- ✅ Download invoices from online system
- ✅ Advanced filtering by status and invoice type (v8.0)
- ✅ Delete draft and pending invoices
- ✅ Token-based authentication with 2FA renewal
- ✅ Support for 18% VAT and simplified taxation

## 🆕 What's New in v9.1

**Released:** December 28, 2026

- All reading and deleting endpoints are documented as `POST`
- How to [check each invoice's signature](./polling-guide.md#check-each-invoices-signature) before you resend a request
- Clear difference between the **secret API key** and the **access token**
- Complete [error codes](./error-codes.md), including the deletion codes
- New sections for [reading invoices](./import-upload-invoices.md#read-invoices-with-qaime-numbers) and [deleting unsubmitted invoices](./import-upload-invoices.md#delete-unsubmitted-invoices)

[Full changelog →](./CHANGELOG.md)

---

**Version:** 9.1 • **Last Updated:** December 28, 2026 • **Base URL:** `https://<company>.vatportal.az/api`

## 📋 Documentation Navigation

### 🚀 Getting Started
- [**Quick Start**](./quickstart.md) - Get up and running in 5 minutes
- [**Authentication**](./authentication.md) - Setup credentials and tokens (username/password and token-based)
- [**Partner Integration**](./partner-integration.md) - Multi-customer integration for partners

### 📡 API Endpoints

#### Invoice Operations
- [**Import & Upload Invoices**](./import-upload-invoices.md) - Upload invoices to e-taxes.gov.az
- [**Download from E-taxes**](./download-from-etaxes.md) - Download invoices from e-taxes.gov.az
- [**Delete E-taxes Invoices**](./delete-etaxes-invoices.md) - Delete invoices from portal and e-taxes

#### Reference Documentation
- [**Invoice Types**](./invoice-types.md) - All supported invoice types and their usage
- [**Error Codes**](./error-codes.md) - Complete error reference and troubleshooting
- [**Polling Best Practices**](./polling-guide.md) - How to efficiently poll for process status
- [**Examples**](./examples.md) - Real-world request and response examples

### 📚 Additional Resources
- [**Changelog**](./CHANGELOG.md) - Version history and release notes
- [**Documentation Guide**](./DOCUMENTATION_GUIDE.md) - How to contribute to documentation

## 📡 Available Endpoints

Every endpoint uses `POST`, except `GET /auth/reset_start.php`.

### Invoice Management
- [`POST /inv/import_upload_invoices.php`](./import-upload-invoices.md#endpoint) - Import and upload invoices
- [`POST /inv/read_invoices`](./import-upload-invoices.md#read-invoices-with-qaime-numbers) - Read invoices with qaime numbers
- [`POST /inv/delete`](./import-upload-invoices.md#delete-unsubmitted-invoices) - Delete unsubmitted invoices by ERP ID

### Process Monitoring
- [`POST /job/read_proc_status`](./polling-guide.md) - Check process status
- [`POST /job/read_proc_data`](./polling-guide.md#check-each-invoices-signature) - Check each invoice's signature

💡 **Learn best practices:** [Polling Guide](./polling-guide.md) - Recommended polling intervals, exponential backoff, and error handling

### E-taxes Integration
- [`POST /etx/import`](./download-from-etaxes.md#step-1-start-download-process) - Download qaimes from online system (v7.0)
- [`POST /etx/read_invoices`](./download-from-etaxes.md#step-2-read-downloaded-invoice-data) - Read raw qaimes data (v7.0+)
- [`POST /etx/delete`](./delete-etaxes-invoices.md#endpoint) - Delete qaimes by serie/number

### Authentication
- [`GET /auth/reset_start.php`](./authentication.md#step-1-initiate-renewal) - Initiate token renewal
- [`POST /auth/reset_confirm.php`](./authentication.md#step-3-confirm-renewal) - Confirm token renewal

## 🌍 Supported Invoice Types

| Type | Description |
|------|-------------|
| `defaultInvoice` | Standard goods/services invoice |
| `advanceInvoice` | Advance payment invoice |
| `returnInvoice` | Product return invoice |
| `agent` | Agent/commission sales |
| `exportNoteInvoice` | Export with export note |

These codes are for the download filters. When you import an invoice, `type` is `default` or `avans` (and `goodsTransfer`, if your installation supports it).

[See all invoice types →](./invoice-types.md)

## 🔐 Authentication Methods

1. **Username/Password** - Include in request body
2. **Token Header** - Send `x-vatpapikey` HTTP header

```bash
# Example with token
curl -X POST https://company.vatportal.az/api/inv/import_upload_invoices.php \
  -H "x-vatpapikey: YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d @request.json
```

## 📊 Response Format

All endpoints return JSON with standard structure:

```json
{
  "res": 1,
  "err_code": 0,
  "err_msg": "",
  "data": {
    // Endpoint-specific data
  }
}
```

- `res`: Success indicator (1 = success, 0 = error)
- `err_code`: Error code (0 = no error, see [error codes](./error-codes.md))
- `err_msg`: Human-readable error message
- `data`: Response payload

## 🛠️ SDKs and Tools

### Interactive API Documentation

- **[Swagger UI (OpenAPI 3.0)](../swagger.html)** - Test API endpoints directly in your browser with your subdomain
- **[OpenAPI Specification](../openapi.yaml)** - Download the complete API specification

### Community SDKs

Currently, VatPortal API requires direct HTTP requests. Community SDKs:

- **JavaScript/TypeScript** - Coming soon
- **Python** - Coming soon
- **C#/.NET** - Coming soon

Want to contribute an SDK? [Contact support](#-support)

## 📞 Support

- **Documentation Issues:** [Open an issue](#)
- **API Support:** Contact your VatPortal account manager
- **Technical Questions:** support@amr.az
- **Sales and new integrations (phone):** [(+994 50) 229 60 55](tel:+994502296055)
- **New customers:** [Request access at vatportal.az](https://vatportal.az/en/contact)

## 📄 License & Usage

This API is available to registered VatPortal subscribers. Credentials are provided upon subscription completion. To subscribe, [contact the VAT Portal team](https://vatportal.az/en/contact).

---

**Built by:** AMR Solutions  
**API Version:** 9.1  
**Documentation Version:** 9.1.0
