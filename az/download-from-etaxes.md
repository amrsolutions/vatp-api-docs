# E-taxes-dan Qaimələrin Yüklənməsi

**Mövcuddur:** v7.0 (27 İyun 2025)
**Təkmilləşdirilib:** v8.0 (7 Avqust 2025)

## Ümumi Baxış

VatPortal API sizə Azərbaycanın e-taxes.gov.az sistemindən birbaşa qaimələri portalınıza yükləməyə imkan verir. Bu yükləmə axınının **əks istiqamətidir** - qaimələri e-taxes-a göndərmək əvəzinə, e-taxes-dan qaimələri əldə edirsiniz.

Bu funksiya aşağıdakılar üçün faydalıdır:
- ERP sisteminiz xaricində yaradılmış qaimələri sinxronlaşdırmaq
- Biznes tərəfdaşlarından qaimələri əldə etmək
- E-taxes-dan qaimə məlumatlarını ehtiyat nüsxəsini götürmək
- Sistemlər arasında qaimə qeydlərini uzlaşdırmaq

## İki Addımlı Proses

E-taxes-dan qaimələrin yüklənməsi iki API çağırışı tələb edir:

1. **Yükləməni Başlatın** (`POST /etx/import`) - Yükləmə prosesini başladır
2. **Yüklənmiş Məlumatları Oxuyun** (`POST /etx/read_invoices`) - Tam qaimə məlumatlarını əldə edir

---

## Autentifikasiya və Müştəri Konteksti

### Korporativ Müştərilər üçün
- **Yükləməni başladarkən `phone` istəyə bağlıdır.** Göstərilmədikdə portal hesabınızdakı aktiv ASAN İmza nömrəsini, o olmadıqda isə şirkətin aktiv nömrəsini seçir. Yanlış və ya aktiv olmayan nömrə `15` xətasını qaytarır. Bu sahə [yüklənmiş məlumatları oxuyanda](#addım-2-yüklənmiş-qaimə-məlumatlarını-oxuyun) məcburidir
- `username`/`password` və ya token autentifikasiyasından istifadə edin
- Subdomen formatı: `company.vatportal.az`

### Partnerlər və Mühasiblər üçün
- **`phone` parametri bütün API çağırışlarında, tokenlə də TƏLƏB OLUNUR**
- Hansı müştəri adından əməliyyat apardığınızı müəyyən edir
- Format: `994XXXXXXXXX` (ASAN telefon nömrəsi)
- Subdomen formatı: `partnername.vatportal.az`

Daha ətraflı məlumat üçün [Partner İnteqrasiya Bələdçisi](./partner-integration.md) baxın.

---

## Addım 1: Yükləmə Prosesini Başlatın

### Endpoint

```
POST https://<company>.vatportal.az/api/etx/import
```

### Sorğu Parametrləri

| Parametr | Təsvir | Tələb olunur | Standart |
|----------|--------|--------------|----------|
| `username` | Portal istifadəçi adı | Bəli | - |
| `password` | Portal parolu | Bəli | - |
| `phone` | Şirkətin aktiv ASAN telefon nömrəsi (format: 994XXXXXXXXX) | Partnerlər: Bəli<br>Korporativ: Xeyr | - |
| `date_from` | E-taxes-da qaimənin yaradılma başlanğıc tarixi (dd.mm.yyyy və ya dd.mm.yyyy hh:mm) | Bəli | Saat: `00:00` |
| `date_to` | E-taxes-da qaimənin yaradılma bitmə tarixi (dd.mm.yyyy və ya dd.mm.yyyy hh:mm) | Bəli | Saat: `23:59` |
| `dir` | Qovluq növü: `0` = Daxil olan, `1` = Göndərilmiş | Xeyr | `0` |
| `inc_kinds` | **[v8.0]** Yalnız bu qaimə növlərini daxil edin (vergüllə ayrılmış) | Xeyr | - |
| `exc_kinds` | **[v8.0]** Bu qaimə növlərini çıxarın (vergüllə ayrılmış) | Xeyr | - |
| `inc_status` | **[v8.0]** Yalnız bu statusları daxil edin (vergüllə ayrılmış) | Xeyr | - |
| `exc_status` | **[v8.0]** Bu statusları çıxarın (vergüllə ayrılmış) | Xeyr | - |
| `use_old_sys` | `false` saxlayın | Xeyr | `false` |

**Tarixlər:** Başlanğıc son tarixdən sonra, hər iki tarix isə bu gündən gec ola bilməz. Aralıq bir təqvim ilindən uzun olmamalıdır: `29.02.2024` tarixindən başlayırsa, son gün ən geci `28.02.2025` ola bilər.

**Filtrlər:** Qaimə növü üçün ya `inc_kinds`, ya da `exc_kinds` göndərin. Status üçün ya `inc_status`, ya da `exc_status` göndərin. Eyni cütün hər iki filtri birlikdə göndərilsə, `21` xətası qaytarılır. [Filtr qaydaları](#filtr-qaydaları) bölməsinə baxın.

Bu funksiya portalınızda aktiv olmalıdır. O, sənədləri təsdiqləmir və imzalamır. Dəstək komandası bu sorğu üçün sizə başqa ünvan veribsə, yalnız ondan istifadə edin: eyni sorğunu iki ünvana göndərməyin.

### Sorğu Nümunəsi

**Korporativ Müştəri:**
```json
{
  "username": "istifadəçi_adım",
  "password": "parolum",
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
  "username": "partner_adı",
  "password": "partner_parolu",
  "phone": "994501234567",
  "date_from": "01.08.2025",
  "date_to": "07.08.2025",
  "dir": 1,
  "inc_status": "approved,onApproval",
  "exc_kinds": "returnInvoice"
}
```

### Cavab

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

`res: 1` yükləmənin bitdiyini deyil, sorğunun qəbul edildiyini bildirir. `id` sahəsi proses ID-ni ehtiva edir. Yükləmə gedişatını izləmək üçün [`POST /job/read_proc_status`](./polling-guide.md) endpointindən istifadə edin.

Proses xəta ilə bitibsə, tapşırıqların nəticələrini [`POST /job/read_proc_data`](./polling-guide.md#hər-qaimənin-imzasını-yoxlayın) ilə yoxlayın.

### Başlanma təsdiqlənmədikdə (Xəta 23)

```json
{
  "res": 0,
  "err_code": 23,
  "err_msg": "Download not confirmed. Check existing processes before retrying."
}
```

Portal prosesin başladığını təsdiqləyə bilmədi. **Proses işləyə bilər.** Sorğunu avtomatik təkrarlamayın: əvvəlcə portalda proseslər siyahısını yoxlayın. Cavab boş olduqda və ya gözləmə vaxtı bitdikdə də belə edin.

---

## Addım 2: Yüklənmiş Qaimə Məlumatlarını Oxuyun

### Endpoint

```
POST https://<company>.vatportal.az/api/etx/read_invoices
```

### Sorğu Parametrləri

**Proses ID** və ya **tarix aralığı** üzrə axtarış edə bilərsiniz:

| Parametr | Təsvir | Tələb olunur |
|----------|--------|--------------|
| `username` | Portal istifadəçi adı | Bəli (tokenlə lazım deyil) |
| `password` | Portal parolu | Bəli (tokenlə lazım deyil) |
| `phone` | Portalda qeydiyyatdan keçmiş ASAN telefon nömrəsi (format: 994XXXXXXXXX) | **Bəli, bütün hesablar üçün** |
| `procId` | Yükləmə sorğusundan proses ID | Tarixlər yoxdursa, bəli |
| `date_from` | Başlanğıc tarixi (dd.mm.yyyy) | `procId` yoxdursa, bəli |
| `date_to` | Bitmə tarixi (dd.mm.yyyy) | `procId` yoxdursa, bəli |
| `dir` | Qovluq növü: `0` = Daxil olan, `1` = Göndərilmiş | Xeyr (standart: 0) |
| `page` | Səhifə nömrəsi (1-dən başlayır) | Xeyr (standart: 1) |

`procId` göndərdikdə, qovluq məlumdursa, portal onu prosesdən götürür.

**Səhifələmə:** Hər səhifədə ən çox 5 000 qeyd olur. `data.total` sayda qeyd oxuyana qədər səhifələri artırın.

### Sorğu Nümunəsi (Proses ID üzrə)

```json
{
  "username": "istifadəçim",
  "password": "parolum",
  "phone": "994501234567",
  "procId": 123,
  "page": 1
}
```

### Sorğu Nümunəsi (Tarix Aralığı üzrə)

```json
{
  "username": "istifadəçim",
  "password": "parolum",
  "phone": "994501234567",
  "date_from": "01.08.2025",
  "date_to": "07.08.2025",
  "dir": 1,
  "page": 1
}
```

### Cavab

```json
{
  "res": 1,
  "err_code": 0,
  "err_msg": "",
  "data": {
    "invoices": [
      {
        "id": 12345,
        "main_subject": "Müqavilə A001",
        "add_subject": "Əlavə məlumat",
        "serial": "MT2508",
        "number": "10000001",
        "qaime": "MT2508 10000001",
        "cmp_from": "Şirkət MMC",
        "cmp_to": "Alıcı Şirkət",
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
            "prod_name": "Məhsul Adı",
            "barcode": "1234567890000",
            "unit_name": "ədəd",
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

| Sahə | Qeyd |
|------|------|
| `id` | Qaimənin portaldakı ID-si. Bu, ERP ID-niz deyil |
| `serial`, `number` | Əvvəldəki sıfırlar itməsin deyə hər ikisini mətn kimi saxlayın |
| `status` | `pending approval` (təsdiq gözləyir), `approved` (təsdiqlənib), `rejected` (rədd edilib) və ya mətn şəklində status kodu |
| `type` | Məsələn, `default`. Uyğun filtr kodu `defaultInvoice`-dur |

Yalnız ERP ID və qaime nömrəsi lazımdırsa, [`POST /inv/read_invoices`](./import-upload-invoices.md#qaimələri-qaime-nömrələri-ilə-oxumaq) istifadə edin.

---

## Filtrasiya Seçimləri (v8.0)

### Qaimə Statusu üzrə Filtr

`inc_status` və ya `exc_status` bu dəyərlərlə istifadə edin:

| Status Kodu | Təsvir |
|-------------|--------|
| `approved` | Təsdiqlənmiş |
| `onApproval` | Təsdiq gözləyir |
| `updateApproval` | Yeniləmə təsdiqlənmiş |
| `updateRequested` | Yeniləmə tələb edilmiş |
| `cancelRequested` | Ləğv tələb edilmiş |
| `approvedBySystem` | Sistem tərəfindən təsdiqlənmiş |
| `onApprovalEdited` | Yeniləmə üçün göndərilmiş |
| `canceled` | Ləğv edilmiş |
| `deleted` | Silinmiş |
| `deletedBySystem` | Sistem tərəfindən silinmiş |
| `deactivated` | Deaktiv edilmiş |
| `cancelationRefused` | Ləğv sorğusu rədd edilmiş |
| `correctionRefused` | Düzəliş sorğusu rədd edilmiş |

`deleted`, `deletedBySystem` və `deactivated` standart siyahıda yoxdur. Ona görə bu qaimələr onsuz da yüklənmir və onları istisna etməyə ehtiyac yoxdur. Bu üç kodu yalnız bəzi quraşdırmalar, o da yalnız `inc_status` sahəsində qəbul edir. İstifadə etməzdən əvvəl support@amr.az ünvanına yazın.

**Nümunə:** Yalnız təsdiqlənmiş və gözləyən qaimələri yükləyin:
```json
"inc_status": "approved,onApproval"
```

### Qaimə Növü üzrə Filtr

`inc_kinds` və ya `exc_kinds` bu dəyərlərlə istifadə edin:

| Növ Kodu | Təsvir |
|----------|--------|
| `defaultInvoice` | Standart mal/xidmət qaiməsi |
| `agent` | Agent/komissiya qaiməsi |
| `resale` | Agent təkrar satış qaiməsi |
| `recycling` | Emal üçün göndərilmiş mallar |
| `taxCodex163` | Vergi məcəlləsi 163 düzəliş |
| `taxCodex177_5` | Vergi məcəlləsi 177.5 |
| `returnInvoice` | Məhsul qaytarılması |
| `returnByAgent` | Agent qaytarılması |
| `returnRecycled` | Emaldan qaytarılma |
| `exportNoteInvoice` | İxrac qeydi ilə ixrac |
| `exciseGoodsTransfer` | Aksiz mallarının köçürülməsi |
| `advanceInvoice` | Avans ödəniş qaiməsi |

**Nümunə:** Qaytarılma qaimələrini çıxarın:
```json
"exc_kinds": "returnInvoice,returnByAgent"
```

---

## Filtrasiya İstifadə Nümunələri

### Nümunə 1: Yalnız Təsdiqlənmiş Qaimələri Yükləyin

Yalnız təsdiqlənmiş qaimələri yükləyin, təsdiq və ya yeniləmə gözləyənləri çıxararaq:

**Korporativ Müştəri:**
```bash
curl -X POST https://company.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "istifadəçim",
    "password": "parolum",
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
    "username": "partner_adı",
    "password": "partner_parolu",
    "phone": "994501234567",
    "date_from": "01.01.2025",
    "date_to": "31.01.2025",
    "dir": 0,
    "inc_status": "approved"
  }'
```

### Nümunə 2: Ləğv Edilmiş Qaimələri Çıxarın

Ləğv edilmiş və ya düzəliş sorğusu rədd edilmiş qaimələr istisna olmaqla bütün qaimələri yükləyin:

**Korporativ Müştəri:**
```bash
curl -X POST https://company.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "istifadəçim",
    "password": "parolum",
    "date_from": "01.01.2025",
    "date_to": "31.01.2025",
    "dir": 1,
    "exc_status": "canceled,correctionRefused"
  }'
```

**Partner (`phone` parametri əlavə edin):**
```bash
curl -X POST https://partnername.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "partner_adı",
    "password": "partner_parolu",
    "phone": "994501234567",
    "date_from": "01.01.2025",
    "date_to": "31.01.2025",
    "dir": 1,
    "exc_status": "canceled,correctionRefused"
  }'
```

> **Nümunələr 3-7 üçün qeyd:** Qısalıq üçün aşağıdakı nümunələr yalnız korporativ müştəri formatında göstərilib.
> **Partnerlər:** `"phone": "994XXXXXXXXX"` parametrini əlavə edin və `partnername.vatportal.az` subdomenindən istifadə edin.

### Nümunə 3: Yalnız Standart Qaimələri Yükləyin

Yalnız standart mal/xidmət qaimələrini yükləyin, digər növləri çıxararaq:

```bash
curl -X POST https://company.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "istifadəçim",
    "password": "parolum",
    "date_from": "01.01.2025",
    "date_to": "31.01.2025",
    "dir": 0,
    "inc_kinds": "defaultInvoice"
  }'
```

### Nümunə 4: Bütün Qaytarılma Qaimələrini Çıxarın

Müxtəlif qaytarılma növləri istisna olmaqla bütün qaimələri yükləyin:

```bash
curl -X POST https://company.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "istifadəçim",
    "password": "parolum",
    "date_from": "01.01.2025",
    "date_to": "31.01.2025",
    "dir": 0,
    "exc_kinds": "returnInvoice,returnByAgent,returnRecycled"
  }'
```

### Nümunə 5: Status və Növ Filtrlərini Birləşdirin

Yalnız təsdiqlənmiş standart və avans qaimələrini yükləyin:

```bash
curl -X POST https://company.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "istifadəçim",
    "password": "parolum",
    "date_from": "01.01.2025",
    "date_to": "31.01.2025",
    "dir": 1,
    "inc_status": "approved,approvedBySystem",
    "inc_kinds": "defaultInvoice,advanceInvoice"
  }'
```

### Nümunə 6: Təsdiq Gözləyən Qaimələri Yükləyin (Daxil Olan)

Təsdiqlənmənizi gözləyən bütün daxil olan qaimələri əldə edin:

```bash
curl -X POST https://company.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "istifadəçim",
    "password": "parolum",
    "date_from": "01.12.2024",
    "date_to": "31.12.2024",
    "dir": 0,
    "inc_status": "onApproval,onApprovalEdited"
  }'
```

### Nümunə 7: İxrac Qaimələri (Qaytarılma və Ləğv Edilməmiş)

Ləğv edilməmiş ixrac qaimələrini yükləyin. Növ və status filtrlərini birlikdə işlətmək olar:

```bash
curl -X POST https://company.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "istifadəçim",
    "password": "parolum",
    "date_from": "01.01.2025",
    "date_to": "31.03.2025",
    "dir": 1,
    "inc_kinds": "exportNoteInvoice",
    "exc_status": "canceled"
  }'
```

### Filtr qaydaları

1. **Hər cütdən bir filtr.** `inc_status` və `exc_status` sahələrindən yalnız birini, `inc_kinds` və `exc_kinds` sahələrindən də yalnız birini göndərin. Növ və status filtrləri birlikdə işləyir:

   ```json
   {
     "inc_status": "approved",
     "exc_kinds": "agent"
   }
   ```

2. **Kodları vergüllə ayrılmış mətn kimi yazın.** Kodlardan hər hansı birinə uyğun gələn qaimə seçilir. Böyük və kiçik hərflər fərqlənir:

   ```json
   {
     "inc_status": "approved,onApproval,updateApproval"
   }
   ```

3. **İstifadə etmədiyiniz filtrləri göndərməyin.** Massiv və ya boş sətir göndərməyin.

Bu sorğular `21` xətasını qaytarır və proses başlatmır: yanlış `dir`, massiv, boş və ya naməlum kod, eyni cütün hər iki filtri, yaxud bütün standart dəyərləri istisna edən `exc_` siyahısı.

---

## Tam İş Axını Nümunəsi

**Korporativ Müştəri:**
```bash
# Addım 1: Yükləmə prosesini başlatın
curl -X POST https://mycompany.vatportal.az/api/etx/import \
  -H "Content-Type: application/json" \
  -d '{
    "username": "istifadəçim",
    "password": "parolum",
    "date_from": "01.08.2025",
    "date_to": "07.08.2025",
    "dir": 1,
    "inc_status": "approved"
  }'

# Cavab: {"err_code": 0, "data": {"id": 123}}

# Addım 2: Proses statusunu yoxlayın
curl -X POST https://mycompany.vatportal.az/api/job/read_proc_status \
  -H "Content-Type: application/json" \
  -d '{
    "username": "istifadəçim",
    "password": "parolum",
    "procId": 123
  }'

# Cavab: {"status": 2, "status_desc": "Process Finalized Successfully"}

# Addım 3: Yüklənmiş qaimə məlumatlarını oxuyun
curl -X POST https://mycompany.vatportal.az/api/etx/read_invoices \
  -H "Content-Type: application/json" \
  -d '{
    "username": "istifadəçim",
    "password": "parolum",
    "phone": "994501234567",
    "procId": 123,
    "page": 1
  }'
```

**Partner (hər addıma `phone` parametri əlavə edin):**
```bash
# Addım 1: phone parametri daxil edin
curl -X POST https://partnername.vatportal.az/api/etx/import \
  -d '{"username": "...", "password": "...", "phone": "994501234567", ...}'

# Addım 3: phone parametri daxil edin
curl -X POST https://partnername.vatportal.az/api/etx/read_invoices \
  -d '{"username": "...", "password": "...", "phone": "994501234567", "procId": 123, ...}'
```

---

## Vacib Qeydlər

- **Telefon Parametri:** Partnerlər və mühasiblər şirkəti seçmək üçün `phone` parametrini hər sorğuya daxil edirlər. `/etx/read_invoices` üçün o, bütün hesablarda məcburidir.
- **ASAN Konfiqurasiyası:** ASAN telefon nömrələri istifadədən əvvəl portalda konfiqurasiya edilməlidir
- **Autentifikasiya:** Yükləmə prosesi SMS/ASAN giriş vasitəsilə PIN1 təsdiqi tələb edəcək
- **Səhifələmə:** Böyük nəticə dəstləri 5000 qeyd səhifələrində qaytarılır
- **Tarix Formatı:** `dd.mm.yyyy` və ya `dd.mm.yyyy hh:mm` formatından istifadə edin
- **Filtrlər:** Hər cütdən yalnız bir filtr göndərin: `inc_*` və ya `exc_*`

---

## Xəta İdarəetməsi

E-taxes-dan yükləmə zamanı ümumi xətalar:

| Xəta Kodu | Təsvir | Həll |
|-----------|--------|------|
| 4 | Boş istifadəçi adı və ya parol | İcazə məlumatları təmin edin |
| 5 | Yanlış istifadəçi adı və ya parol | İcazə məlumatlarını yoxlayın |
| 8 | `phone` ilə seçilən şirkətə giriş hüququ yoxdur | Şirkətin hesabınızda qeydiyyatdan keçdiyini yoxlayın |
| 6 | Tarix çatışmır və ya tarix aralığı yanlışdır | [Addım 1](#addım-1-yükləmə-prosesini-başlatın) bölməsindəki tarix qaydalarına baxın |
| 9, 10 | `date_from` / `date_to` boşdur və ya yanlışdır (yükləməni başlatma) | `dd.mm.yyyy` formatından istifadə edin |
| 10, 11, 12 | Proses tapılmadı / başqa şirkətə aiddir / tapşırıq tapılmadı (oxuma) | `procId` və `phone` dəyərlərini yoxlayın |
| 15 | Yararlı ASAN nömrəsi yoxdur | Portaldakı və `phone` sahəsindəki nömrəni yoxlayın |
| 20 | Telefon Məşğuldur | İşləyən prosesin bitməsini gözləyin |
| 21 | İstiqamət və ya filtr yanlışdır, yaxud proses başlaya bilmədi | `dir` dəyərini və [filtrləri](#filtr-qaydaları) yoxlayın |
| 22 | Prosesin giriş məlumatları saxlanmadı | Dəstəklə əlaqə saxlayın |
| 23 | Prosesin başlanması təsdiqlənməyib | Yenidən cəhd etməzdən əvvəl portalda proseslər siyahısını yoxlayın |
| 100 | Partner hesabının balansı kifayət etmir | Hesab menecerinizlə əlaqə saxlayın |

---

## Növbəti Addımlar

- [Qaimələri İdxal və Yükləmək →](./import-upload-invoices.md)
- [Xəta Kodları Arayışı →](./error-codes.md)
- [Autentifikasiya Bələdçisi →](./authentication.md)

---

[← Sənədləşməyə qayıt](./README.md)
