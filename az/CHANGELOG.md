# Dəyişikliklər Jurnalı

VatPortal API-nin bütün əhəmiyyətli dəyişiklikləri burada sənədləşdirilir.

## [9.2] - 2026-12-30

[E-taxes-dan yükləmə](./download-from-etaxes.md) qaydaları yeniləndi. **İnteqrasiyanızı ⚠️ ilə işarələnmiş bəndlər üzrə yoxlayın.**

### Dəyişdirildi
- ⚠️ **Hər cütdən yalnız bir filtr göndərin:** ya `inc_status`, ya da `exc_status`; ya `inc_kinds`, ya da `exc_kinds`. Əvvəlki sənəddə `inc_` filtrinin `exc_` filtrindən üstün olduğu yazılmışdı. İkisi birlikdə `21` xətasını qaytarır.
- ⚠️ **`deleted`, `deletedBySystem` və `deactivated` standart status siyahısında yoxdur.** Onları `exc_status` sahəsində göndərməyin. Əvvəlki nümunələrimizdə bu kodlar vardı.
- Yükləmədə **21 xətası** istiqamətin və ya filtrin yanlış olduğunu da bildirir: massiv, boş və ya naməlum kod, yaxud bütün standart dəyərləri istisna edən siyahı.
- **Tarixlər:** saat yazılmayıbsa, başlanğıc `00:00`, son isə `23:59` sayılır. Aralıq bir təqvim ilindən uzun ola bilməz.
- Korporativ hesablar yükləməni başladarkən **`phone`** sahəsini göndərməyə bilər. Bu halda portal aktiv nömrəni özü seçir.
- **`/etx/delete`** bağlı ERP qaiməsindən də qaimə nömrəsini silir.

### Əlavə Edildi
- ⚠️ **23 xətası:** yükləmənin başlanması təsdiqlənməyib. Proses işləyə bilər, ona görə yenidən cəhd etməzdən əvvəl [proseslər siyahısını yoxlayın](./download-from-etaxes.md#başlanma-təsdiqlənmədikdə-xəta-23).

---

## [9.1] - 2026-12-28

Sənədləşmə indi Portal API təlimatının 9.1 versiyasına uyğundur. **İnteqrasiyanızı ⚠️ ilə işarələnmiş bəndlər üzrə yoxlayın.** Onlar əvvəlki sənədlərdəki səhvləri düzəldir. Bu bəndlərdə API-nin özü dəyişməyib.

### Dəyişdirildi
- ⚠️ **Bütün oxuma və silmə endpointləri `POST` istifadə edir:** `/inv/read_invoices`, `/etx/read_invoices`, `/job/read_proc_status`, `/job/read_proc_data`, `/inv/delete` və `/etx/delete`. Yalnız `/auth/reset_start.php` üçün `GET` lazımdır. Başqa metod `1` xətasını qaytarır.
- ⚠️ `/etx/delete` sorğusunda **`Is_signed`** böyük **I** ilə yazılır. `is_signed` xəta vermədən nəzərə alınmır və sorğu qaralamaları axtarır.
- ⚠️ **`/etx/read_invoices` üçün `phone` bütün hesablarda məcburidir**, səhifə parametri isə `from` yox, `page`-dir.
- ⚠️ **Məxfi API açarı giriş tokeni deyil.** Açarı portalda təyin edin, onunla [token alın](./authentication.md#api-tokeninizi-əldə-etmək) və `x-vatpapikey` başlığında yalnız tokeni göndərin. Açarın özü `5` xətasını qaytarır.
- ⚠️ **`/etx/delete` yalnız e-taxes-dan silir.** Qaimə portalda göndərilməmiş və imzalanmamış vəziyyətdə qalır. Siyahı bütöv yoxlanılır, amma başlamış proses yarımçıq qala bilər. Ona görə nəticəsini yoxlayın. [Silmədən sonra](./delete-etaxes-invoices.md#silmədən-sonra) bölməsinə baxın.
- ⚠️ **17 xətası** həmişə qaimənin imzalandığını göstərmir. Quraşdırmanızdan asılı olaraq, bir mövcud ERP ID bütün sorğunun rədd edilməsinə səbəb ola bilər. [Xəta 17](./error-codes.md#xəta-17-qaimə-artıq-portaldadır) bölməsinə baxın.
- **Yenidən göndərmə:** əvvəlcə hər qaimənin imzasını yoxlayın, sonra yalnız imzalanmamış qaimələri eyni ERP ID-ləri ilə göndərin. Bu, 2026-12-14 tarixli "status 2-yə qədər yenidən göndərin" tövsiyəsini əvəz edir.
- **`err_code: 14`** hər qaimə üçün bir cüt kod qaytarır: `[qaimə kodu, məhsul kodu]`.
- 6–12, 15, 16, 21, 22, 50–65 və 100 **xəta kodları** hazırkı işləmə qaydasına uyğun təsvir olunub. 19 kodu `/etx/delete` endpointinə aiddir və siyahının uyğun gəlmədiyini bildirir.
- **Avansa istinad** `main_serial` və `main_number` ilə, bəzi quraşdırmalarda isə `main_qaime` ilə göndərilir. Satışın bütün sahələrini göndərin.
- Avans qaiməsini idxal edərkən `type` dəyəri `avans` olur. `advanceInvoice` yalnız endirmə filtridir.

### Əlavə Edildi
- `/job/read_proc_data` ilə [hər qaimənin imzasını yoxlamaq](./polling-guide.md#hər-qaimənin-imzasını-yoxlayın), kod nümunəsi ilə
- [Qaimələri qaime nömrələri ilə oxumaq](./import-upload-invoices.md#qaimələri-qaime-nömrələri-ilə-oxumaq) və [Göndərilməmiş qaimələri silmək](./import-upload-invoices.md#göndərilməmiş-qaimələri-silmək)
- [Silmə xətaları](./error-codes.md#silmə-xətaları)
- Proses statusu `0` (gözləyir)
- `cancelationRefused` və `correctionRefused` statusları
- `exonerate_vat`, `upl_wo_pck` və əvvəllər bu səhifədə olmayan digər sahələr

### Düzəldildi
- Nümunələrdə hərfli məhsul kodları və barkodlar vardı. API yalnız rəqəmləri qəbul edir.

---

## Sənədləşmə Düzəlişləri - 2026-12-14

Sənədləşmə indi API-nin necə işlədiyinə uyğundur.

### Düzəldildi
- **19 və 20 xəta kodlarının yeri dəyişik idi.** `19` "Qaimə Tapılmadı", `20` isə "Telefon Məşğuldur" deməkdir: bu ASAN İmza nömrəsində artıq proses gedir.
- **17 xətası (təkrar qaimə)** yalnız portalda imzalanmış qaiməsi ilə artıq olan qaimə üçün qaytarılır. Eyni ERP qaimə ID-sini yenidən göndərmək özlüyündə xəta deyil.
- **Yalnız proses statusu 2 uğur deməkdir.** `invoice_signed: true` imzanın ASAN telefonunda təsdiqləndiyini göstərir, qaimənin e-taxes-da təsdiqləndiyini yox. Qaimə Növləri səhifəsindəki nümunə bunun əksini deyirdi.

### Əlavə Edildi
- **Sorğunu yenidən göndərmək** status 3 ilə bitən prosesi həll edir: proses status 2 ilə bitənə qədər eyni sorğunu (eyni ERP qaimə ID-ləri ilə) göndərin. İkinci qaimə yaranmır. [Polling Ən Yaxşı Təcrübələri](./polling-guide.md#sorğunu-yenidən-göndərmək) və [Qaimələri İdxal və Yükləmək](./import-upload-invoices.md#sorğunu-yenidən-göndərmək) səhifələrinə baxın.
- **Bir ASAN İmza nömrəsində bir proses** qaydası və bir neçə qaiməni bir sorğuda göndərmək tövsiyəsi.

---

## [8.0] - 2025-08-07

### Əlavə Edildi
- **Qaimə statusuna görə filtrasiya** endirmə metodunda (`/api/etx/import`)
  - Yeni parametrlər: `inc_status` və `exc_status`
  - Yalnız xüsusi qaimə statuslarını endirin (məs., "approved", "onApproval")
  - İstənməyən statusları istisna edin (məs., "canceled", "deleted")
  
- **Qaimə növünə/tipinə görə filtrasiya** endirmə metodunda (`/api/etx/import`)
  - Yeni parametrlər: `inc_kinds` və `exc_kinds`
  - Yalnız xüsusi qaimə növlərini endirin (məs., "defaultInvoice", "advanceInvoice")
  - İstənməyən növləri istisna edin (məs., "returnInvoice")

### İstifadə Halları
```json
// Yalnız təsdiqlənmiş standart qaimələri endirin
{
  "inc_status": "approved",
  "inc_kinds": "defaultInvoice"
}

// Qaytarmalar və ləğv edilmiş istisna olmaqla hamısını endirin
{
  "exc_kinds": "returnInvoice,returnByAgent",
  "exc_status": "canceled"
}
```

### Pozucu Dəyişikliklər
Yoxdur - bütün yeni parametrlər ixtiyaridir və geriyə uyğundur.

---

## [7.0] - 2025-06-27

### Əlavə Edildi
- **Onlayn sistemdən qaimələri endirmək** (`/api/etx/import`)
  - Qaimələri birbaşa e-taxes.gov.az-dan əldə edin
  - İzləmək üçün proses ID qaytarır
  - ASAN telefon autentifikasiyası tələb edir
  
- **Xam qaime məlumatlarını oxumaq** (`/api/etx/read_invoices`)
  - Bütün sətir məhsulları daxil olmaqla tam qaimə təfərrüatlarını əldə edin
  - Proses ID və ya tarix aralığına görə filtr edin
  - Tam strukturlaşdırılmış qaimə məlumatları qaytarır

### İstifadə Halları
```json
// Endirməni başlatın
POST /api/etx/import
{
  "phone": "994501234567",
  "date_from": "01.01.2025",
  "date_to": "31.01.2025",
  "dir": 1
}

// Endirilmiş məlumatları oxuyun
POST /api/etx/read_invoices
{
  "phone": "994501234567",
  "procId": 123
}
```

---

## [6.0] - 2024-11-01

### Əlavə Edildi
- **Təqdim edilməmiş qaimələri ERP ID-yə görə silmək** (`/api/inv/delete`)
  - E-taxes-a təqdim edilməmiş qaimələri silin
  - Toplu silmə dəstəyi
  - Təqdim edilmiş qaimələrin təsadüfi silinməsinin qarşısını alır

---

## [5.0] - 2024-10-19

### Əlavə Edildi
- **Autentifikasiya bölməsi** sənədləşməyə
  - Hər iki autentifikasiya metodu üçün əhatəli bələdçi
  - Nümunələrlə token yeniləmə axını
  - Təhlükəsizlik ən yaxşı təcrübələri

---

## [4.0] - 2024-10-04

### Əlavə Edildi
- **Token əsaslı autentifikasiya**
  - İstifadəçi adı/parol əvəzinə `x-vatpapikey` HTTP başlığından istifadə edin
  - Təkmilləşdirilmiş təhlükəsizlik (sorğu gövdəsində icazə məlumatları yoxdur)
  - Asanlaşdırılmış icazə məlumatları rotasiyası

### Miqrasiya Bələdçisi
```bash
# Köhnə metod (hələ də dəstəklənir)
curl -X POST /api/inv/read_invoices \
  -d '{"username":"user","password":"pass",...}'

# Yeni metod (tövsiyə olunur)
curl -X POST /api/inv/read_invoices \
  -H "x-vatpapikey: SİZİN_TOKENİNİZ" \
  -d '{...}'
```

---

## Miqrasiya Bələdçiləri

### v8.0-a v7.0-dan Yüksəltmə

Pozucu dəyişikliklər yoxdur. `/api/etx/import` istifadə edirsinizsə, indi filtrlər əlavə edə bilərsiniz:

```diff
{
  "phone": "994501234567",
  "date_from": "01.01.2025",
  "date_to": "31.01.2025",
  "dir": 1,
+ "inc_status": "approved",
+ "inc_kinds": "defaultInvoice"
}
```

### v7.0-a v6.0-dan Yüksəltmə

Yeni endpointlər əlçatandır. Mövcud endpointlərdə dəyişikliklər yoxdur.

### v4.0-a v3.x-dən Yüksəltmə

**Tövsiyə olunur:** Token autentifikasiyasına keçin:

1. Portalda token yaradın (Profil → API-yə Giriş)
2. İstifadəçi adı/parolu başlıqla əvəz edin:
   ```bash
   -H "x-vatpapikey: SİZİN_TOKENİNİZ"
   ```
3. Sorğu gövdəsindən `username` və `password` silin

Köhnə metod hələ də işləyir, lakin token daha təhlükəsizdir.

## Versiya Dəstək Siyasəti

- **Cari versiya (8.0):** Tam dəstəklənir
- **Əvvəlki versiya (7.0):** 8.0 buraxılışından 6 ay sonra dəstəklənir
- **Köhnə versiyalar:** İşləyə bilər, lakin rəsmi dəstəklənmir

## Köhnəlmə Bildirişləri

**Hazırda yoxdur.** İstifadəçi adı/parol autentifikasiyası token autentifikasiyası ilə yanaşı dəstəklənməyə davam edəcək.

## Planlaşdırılan Xüsusiyyətlər

🔮 Yol xəritəsi (dəyişdirilə bilər):

- Qaimə statusu dəyişiklikləri üçün Webhook bildirişləri
- Toplu qaimə emalı üçün Toplu əməliyyatlar API-si
- Rəsmi SDK-lar (JavaScript, Python, C#)
- GraphQL endpoint alternativ
- Təkmilləşdirilmiş ətraflı validasiya rəyi ilə xəta mesajları

## Rəy və Xüsusiyyət Tələbləri

Gələcək versiyalar üçün təklifləriniz var?

- Hesab meneceri ilə əlaqə saxlayın
- Email: support@amr.az
- Portalda bəyənmə/bəyənməmə düymələrindən istifadə edin

---

[← Sənədləşməyə qayıt](./README.md)
