# VatPortal API Sənədləşməsi

**Azərbaycanın e-taxes iş axınınızı avtomatlaşdırın**

ERP sisteminizi birbaşa e-taxes.gov.az ilə birləşdirin. Qaimə-fakturaları yükləyin, elektron imzalayın və qaime nömrələrini avtomatik əldə edin.

API AMR Solutions-ın ERP sistemlərini e-taxes.gov.az ilə birləşdirən platforması [VAT Portal](https://vatportal.az/az)-ın bir hissəsidir. Hesabınız yoxdur? [Demo istəyin →](https://vatportal.az/az/contact) və ya zəng edin: [(+994 50) 229 60 55](tel:+994502296055) · [e-taxes.gov.az API inteqrasiyası haqqında](https://vatportal.az/az/solutions/e-taxes-api-inteqrasiyasi)

---

## 👋 VatPortal API ilə yenisiz?

**5 dəqiqədə başlayın** • Mürəkkəb quraşdırma yoxdur • İstehsal üçün hazırdır

[**🚀 Sürətli Başlanğıc Bələdçisi**](./quickstart.md) &nbsp;&nbsp;&nbsp; [**🤝 Mən Partnerəm**](./partner-integration.md) &nbsp;&nbsp;&nbsp; [**📞 Dəstək Alın**](#-dəstək)

### 🧪 İnteraktiv API Testi

**[Brauzerdə API-ni sınayın →](../swagger.html)**

Öz subdomeniniz və icazə məlumatlarınız ilə bütün endpointləri interaktiv Swagger UI sənədləşməsindən istifadə edərək test edin.


---

## İnteqrasiya Yolunuzu Seçin

### 🏢 Müəssisə Müştərisi
**Tək şirkət inteqrasiyası** • Birbaşa idarəetmə • Sadə autentifikasiya

**Bir şirkətin ERP sistemini** e-taxes ilə inteqrasiya edirsinizsə idealdır.

**Sizin subdomeniniz:** `şirkətiniz.vatportal.az`

[**Müəssisə İnteqrasiyasına Başlayın →**](./quickstart.md)

### 🤝 Partner / Xidmət Təminatçısı
**Çox-müştərili inteqrasiya** • Toplu əməliyyatlar • Müştəri seqreqasiyası

**Bir neçə şirkəti idarə edirsinizsə** və onların adından əməliyyat aparmaq lazımdırsa idealdır.

**Sizin subdomeniniz:** `partneradınız.vatportal.az` • `phone` parametri tələb olunur

[**Partner İnteqrasiyasına Başlayın →**](./partner-integration.md)

---

## 🎯 Nə etmək istəyirsiniz?

**Ən çox istifadə olunan tapşırıqlar:**

- **📤 Qaimələri e-taxes-a yükləmək** → [İdxal və Yükləmə Bələdçisi](./import-upload-invoices.md)
- **📥 E-taxes-dan qaimələri endirmək** → [Endirmə Bələdçisi](./download-from-etaxes.md)
- **🔐 Autentifikasiya və tokenlər quraşdırmaq** → [Autentifikasiya Quraşdırması](./authentication.md)
- **⚠️ Xətaları aradan qaldırmaq** → [Xəta Kodları Məlumatı](./error-codes.md)
- **📋 Real nümunələr görmək** → [Kod Nümunələri](./examples.md)

---

## 🔑 Əsas Xüsusiyyətlər

- ✅ Qaimə-fakturaları e-taxes.gov.az-a idxal və yükləmə
- ✅ Elektron imza dəstəyi
- ✅ Qaime nömrələrini və qaimə məlumatlarını əldə etmə
- ✅ Onlayn sistemdən qaimələri endirmə
- ✅ Status və qaimə növünə görə təkmilləşdirilmiş filtrasiya (v8.0)
- ✅ Qaralama və gözləyən qaimələri silmə
- ✅ 2FA yeniləməsi ilə token əsaslı autentifikasiya
- ✅ 18% ƏDV və sadələşdirilmiş vergitutma dəstəyi

## 🆕 v9.1-də Yeniliklər

**Buraxılış:** 28 Dekabr 2026

- Bütün oxuma və silmə endpointləri `POST` kimi təsvir olunur
- Sorğunu yenidən göndərməzdən əvvəl [hər qaimənin imzasını yoxlamaq](./polling-guide.md#hər-qaimənin-imzasını-yoxlayın) qaydası
- **Məxfi API açarı** ilə **giriş tokeni** arasındakı fərq
- Silmə kodları daxil olmaqla tam [xəta kodları](./error-codes.md)
- Yeni bölmələr: [qaimələri oxumaq](./import-upload-invoices.md#qaimələri-qaime-nömrələri-ilə-oxumaq) və [göndərilməmiş qaimələri silmək](./import-upload-invoices.md#göndərilməmiş-qaimələri-silmək)

[Tam dəyişikliklər jurnalı →](./CHANGELOG.md)

---

**Versiya:** 9.1 • **Son Yenilənmə:** 28 Dekabr 2026 • **Əsas URL:** `https://<şirkət>.vatportal.az/api`

## 📋 Sənədləşmə Naviqasiyası

### 🚀 Başlanğıc
- [**Sürətli Başlanğıc**](./quickstart.md) - 5 dəqiqədə işə başlayın
- [**Autentifikasiya**](./authentication.md) - İcazə məlumatlarını və tokenləri quraşdırın (istifadəçi adı/parol və token əsaslı)
- [**Partner İnteqrasiyası**](./partner-integration.md) - Partnerlər üçün çox-müştərili inteqrasiya

### 📡 API Endpointləri

#### Qaimə Əməliyyatları
- [**Qaimələri İdxal və Yükləmək**](./import-upload-invoices.md) - e-taxes.gov.az-a qaimələri yükləyin
- [**E-taxes-dan Endirmə**](./download-from-etaxes.md) - e-taxes.gov.az-dan qaimələri endirin
- [**E-taxes Qaimələrini Silmək**](./delete-etaxes-invoices.md) - Portal və e-taxes-dan qaimələri silin

#### Məlumat Sənədləri
- [**Qaimə Növləri**](./invoice-types.md) - Bütün dəstəklənən qaimə növləri və istifadəsi
- [**Xəta Kodları**](./error-codes.md) - Tam xəta məlumatı və problemlərin həlli
- [**Polling Ən Yaxşı Təcrübələri**](./polling-guide.md) - Proses statusu üçün effektiv polling
- [**Nümunələr**](./examples.md) - Real sorğu və cavab nümunələri

### 📚 Əlavə Resurslar
- [**Dəyişikliklər Jurnalı**](./CHANGELOG.md) - Versiya tarixi və buraxılış qeydləri
- [**Sənədləşmə Bələdçisi**](./DOCUMENTATION_GUIDE.md) - Sənədləşməyə töhfə vermək üçün bələdçi

## 📡 Mövcud Endpointlər

Bütün endpointlər `POST` metodundan istifadə edir. Yalnız `GET /auth/reset_start.php` istisnadır.

### Qaimə İdarəetməsi
- [`POST /inv/import_upload_invoices.php`](./import-upload-invoices.md#endpoint) - Qaimələri idxal və yükləmə
- [`POST /inv/read_invoices`](./import-upload-invoices.md#qaimələri-qaime-nömrələri-ilə-oxumaq) - Qaime nömrələri ilə qaimələri oxumaq
- [`POST /inv/delete`](./import-upload-invoices.md#göndərilməmiş-qaimələri-silmək) - Təqdim edilməmiş qaimələri ERP ID-yə görə silmək

### Proses Monitorinqi
- [`POST /job/read_proc_status`](./polling-guide.md) - Proses statusunu yoxlamaq
- [`POST /job/read_proc_data`](./polling-guide.md#hər-qaimənin-imzasını-yoxlayın) - Hər qaimənin imzasını yoxlamaq

💡 **Ən yaxşı təcrübələri öyrənin:** [Polling Bələdçisi](./polling-guide.md) - Tövsiyə olunan polling intervalları, eksponensial geri çəkilmə və xəta idarəetməsi

### E-taxes İnteqrasiyası
- [`POST /etx/import`](./download-from-etaxes.md#addım-1-yükləmə-prosesini-başlatın) - Onlayn sistemdən qaimələri endirmək (v7.0)
- [`POST /etx/read_invoices`](./download-from-etaxes.md#addım-2-yüklənmiş-qaimə-məlumatlarını-oxuyun) - Xam qaime məlumatlarını oxumaq (v7.0+)
- [`POST /etx/delete`](./delete-etaxes-invoices.md#endpoint) - Qaimələri seriya/nömrəyə görə silmək

### Autentifikasiya
- [`GET /auth/reset_start.php`](./authentication.md#addım-1-yeniləməni-başladın) - Token yeniləməsini başlatmaq
- [`POST /auth/reset_confirm.php`](./authentication.md#addım-3-yeniləməni-təsdiqləyin) - Token yeniləməsini təsdiqləmək

## 🌍 Dəstəklənən Qaimə Növləri

| Növ | Təsvir |
|------|--------|
| `defaultInvoice` | Standart mal/xidmət qaiməsi |
| `advanceInvoice` | Avans ödənişi qaiməsi |
| `returnInvoice` | Məhsul qaytarma qaiməsi |
| `agent` | Agent/komissiya satışı |
| `exportNoteInvoice` | İxrac qeydi ilə ixrac |

Bu kodlar endirmə filtrləri üçündür. Qaiməni idxal edərkən `type` dəyəri `default` və ya `avans` olur (sisteminiz dəstəkləyirsə, `goodsTransfer`).

[Bütün qaimə növlərinə baxın →](./invoice-types.md)

## 🔐 Autentifikasiya Üsulları

1. **İstifadəçi adı/Parol** - Sorğu gövdəsinə daxil edin
2. **Token Başlığı** - `x-vatpapikey` HTTP başlığını göndərin

```bash
# Token ilə nümunə
curl -X POST https://company.vatportal.az/api/inv/import_upload_invoices.php \
  -H "x-vatpapikey: SİZİN_TOKENİNİZ" \
  -H "Content-Type: application/json" \
  -d @request.json
```

## 📊 Cavab Formatı

Bütün endpointlər standart strukturla JSON qaytarır:

```json
{
  "res": 1,
  "err_code": 0,
  "err_msg": "",
  "data": {
    // Endpointa xas məlumat
  }
}
```

- `res`: Uğur göstəricisi (1 = uğurlu, 0 = xəta)
- `err_code`: Xəta kodu (0 = xəta yoxdur, [xəta kodlarına](./error-codes.md) baxın)
- `err_msg`: İnsan oxuya bilən xəta mesajı
- `data`: Cavab yükü

## 🛠️ SDK-lar və Alətlər

### İnteraktiv API Sənədləşməsi

- **[Swagger UI (OpenAPI 3.0)](../swagger.html)** - Öz subdomeniniz ilə brauzerdə birbaşa API endpointlərini test edin
- **[OpenAPI Spesifikasiyası](../openapi.yaml)** - Tam API spesifikasiyasını endirin

### İcma SDK-ları

Hazırda VatPortal API birbaşa HTTP sorğuları tələb edir. İcma SDK-ları:

- **JavaScript/TypeScript** - Tezliklə
- **Python** - Tezliklə
- **C#/.NET** - Tezliklə

SDK-ya töhfə vermək istəyirsiniz? [Dəstəklə əlaqə saxlayın](#-dəstək)

## 📞 Dəstək

- **Sənədləşmə Problemləri:** [Problem yaradın](#)
- **API Dəstəyi:** VatPortal hesab meneceri ilə əlaqə saxlayın
- **Texniki Suallar:** support@amr.az
- **Satış və yeni inteqrasiyalar (telefon):** [(+994 50) 229 60 55](tel:+994502296055)
- **Yeni müştərilər:** [vatportal.az-da demo istəyin](https://vatportal.az/az/contact)

## 📄 Lisenziya və İstifadə

Bu API qeydiyyatdan keçmiş VatPortal abunəçiləri üçün əlçatandır. İcazə məlumatları abunəliyin tamamlanmasından sonra verilir. Abunə olmaq üçün [VAT Portal komandası ilə əlaqə saxlayın](https://vatportal.az/az/contact).

---

**Hazırlayan:** AMR Solutions
**API Versiyası:** 9.1
**Sənədləşmə Versiyası:** 9.1.0
