# E-taxes Qaimələrinin Silinməsi

**Mövcuddur:** v1.0 (1 İyun 2021)

## Ümumi Baxış

Bu endpoint qaimələri e-taxes.gov.az-dan silir. Qaralamalar və qarşı tərəfin təsdiqini hələ gözləyən imzalanmış qaimələr silinə bilər. Qaimə portalda qalır və yenidən göndərilməmiş, imzalanmamış vəziyyətə qayıdır.

## Vacib Qeydlər

⚠️ **Kritik Xəbərdarlıqlar:**
- Qaimə **yalnız e-taxes.gov.az-dan** silinir. Onu portaldan da silmək üçün [Silmədən sonra](#silmədən-sonra) bölməsinə baxın
- Sorğu bütöv yoxlanılır: bir qaiməni silmək mümkün deyilsə, silmə başlamır
- Proses başladıqdan sonra yarımçıq qala bilər. [Qaimələrin bir hissəsi silindikdə](#qaimələrin-bir-hissəsi-silindikdə) bölməsinə baxın
- Yalnız xüsusi qaimə statusları silinə bilər (aşağıya baxın)
- Bu əməliyyat tamamlandıqdan sonra **geri qaytarıla bilməz**
- Silmə gedişatını izləmək üçün proses ID qaytarır
- Cavab yalnız prosesin başladığını göstərir. Qaiməni silinmiş saymazdan əvvəl prosesin nəticəsini yoxlayın
- Bu funksiya portalınızda aktiv olmalıdır

## Bu Endpointdən Nə Vaxt İstifadə Etmək Olar

E-taxes qaime nömrəsi (seriya/nömrə formatı) ilə qaimələri silmək lazım olduqda `POST /api/etx/delete` istifadə edin.

### Silinə Bilən Qaimə Statusları

Qaimələr silinə bilər əgər onlar:
1. **Qaralama qaimələr** - Hələ e-taxes-a təqdim edilməyib
2. **İmzalanmış qaimələr** - Təqdim və imzalanıb, lakin qarşı tərəfin təsdiqini gözləyir

### Silinə Bilməz

Siz **silə bilməzsiniz** qaimələri ki:
- ❌ Artıq hər iki tərəf tərəfindən təsdiqlənib
- ❌ Rəsmi ləğv prosesi ilə ləğv edilib
- ❌ İstənilən yekun/tamamlanmış statusdadır

## Digər Silmə Endpointləri ilə Müqayisə

| Xüsusiyyət | `/api/etx/delete` | `/api/inv/delete` |
|------------|-------------------|-------------------|
| **Qaimələri müəyyənləşdirir** | Qaime seriya/nömrə | ERP ID |
| **Haradan silir** | Yalnız e-taxes | Yalnız portal |
| **İmzalanmış qaimələri silə bilər** | ✅ Bəli (təsdiq gözləyirsə) | ❌ Xeyr |
| **Qaralama qaimələri silə bilər** | ✅ Bəli | ✅ Yalnız e-taxes-a yüklənməyibsə |
| **Proses ID qaytarır** | ✅ Bəli (asinxron əməliyyat) | ❌ Xeyr (birbaşa) |
| **Bir sorğuda ID sayı** | - | 1–500 fərqli ID |
| **İstifadə halı** | E-taxes sistemindən silmək | Yalnız yerli qaralamaları silmək |

`/api/inv/delete` üçün [Göndərilməmiş Qaimələri Silmək](./import-upload-invoices.md#göndərilməmiş-qaimələri-silmək) bölməsinə baxın.

---

## Endpoint

```
POST https://<company>.vatportal.az/api/etx/delete
```

## Sorğu Parametrləri

| Parametr | Təsvir | Tələb olunur | Standart |
|----------|--------|--------------|----------|
| `username` | Portal istifadəçi adı | Bəli | - |
| `password` | Portal parolu | Bəli | - |
| `serialNumbers` | Silinəcək qaime seriya/nömrələri massivi | Bəli | - |
| `Is_signed` | Massivdəki qaimələrin imzalanıb-imzalanmadığı | Xeyr | `false` |

### Seriya Nömrəsi Formatı

`serialNumbers` parametri qaime nömrələrini **"SERİYA NÖMRƏ"** formatında ehtiva etməlidir:

- **Format:** `"SERİYA NÖMRƏ"` (seriya, boşluq, nömrə)
- **Nümunə:** `"MT2401 10000000"`
- **Seriya:** hərf və rəqəmlər, məsələn, `MT2401`
- **Nömrə:** rəqəmlər, məsələn, `10000000`

**Vacib:** `serialNumbers` massivindəki bütün qaimələr eyni qovluqda olmalıdır (ya hamısı qaralama qovluğunda, ya da hamısı göndərilmiş qovluğunda).

### Is_signed Parametri

Böyük və kiçik hərflər fərqlənir: `Is_signed` sahəsini böyük **I** ilə yazın. Başqa cür yazılsa, məsələn `is_signed`, sahə xəta vermədən nəzərə alınmır və standart dəyər (qaralamalar) tətbiq olunur.

- `false` (standart) - Qaimələr **qaralama** qovluğundadır
- `true` - Qaimələr **göndərilmiş** qovluğundadır (imzalanmış, təsdiq gözləyir)

---

## Sorğu Nümunələri

### Nümunə 1: Qaralama Qaimələri Silmək

```json
{
  "username": "istifadəçi_adım",
  "password": "parolum",
  "serialNumbers": [
    "AA2401 10000001",
    "AA2401 10000002",
    "AA2401 10000003"
  ],
  "Is_signed": false
}
```

### Nümunə 2: İmzalanmış Qaimələri Silmək (Təsdiq Gözləyir)

```json
{
  "username": "istifadəçi_adım",
  "password": "parolum",
  "serialNumbers": [
    "MT2412 25000100",
    "MT2412 25000101"
  ],
  "Is_signed": true
}
```

### Nümunə 3: Token Autentifikasiyasından İstifadə

```bash
curl -X POST https://company.vatportal.az/api/etx/delete \
  -H "x-vatpapikey: SİZİN_TOKENİNİZ" \
  -H "Content-Type: application/json" \
  -d '{
    "serialNumbers": ["AA2501 10000050"],
    "Is_signed": false
  }'
```

---

## Cavab

### Uğurlu Cavab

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

**Cavab Sahələri:**

| Sahə | Təsvir |
|------|--------|
| `err_code` | Xəta kodu (0 = uğur) |
| `err_msg` | Xəta mesajı (uğur zamanı boş) |
| `data.id` | Silməni izləmək üçün proses ID |

### Xəta Cavabı

```json
{
  "err_code": 19,
  "err_msg": ""
}
```

---

## Silmə Prosesini İzləmək

Silmə asinxron əməliyyat olduğundan, gedişatı izləmək üçün proses ID-dən istifadə edin:

### Proses Statusunu Yoxlayın

```bash
curl -X POST https://company.vatportal.az/api/job/read_proc_status \
  -H "Content-Type: application/json" \
  -d '{
    "username": "istifadəçi_adım",
    "password": "parolum",
    "procId": 12345
  }'
```

### Status Cavabı

```json
{
  "res": 1,
  "err_code": 0,
  "data": {
    "status": 2,
    "status_desc": "Proses Uğurla Tamamlandı",
    "stats": {
      "deleted": 3
    }
  }
}
```

**Status Kodları:**
- `0` - Gözləyir
- `1` - İcra olunur
- `2` - Proses uğurla tamamlandı
- `3` - Proses xətalarla tamamlandı

---

## Tam İş Axını Nümunəsi

```bash
# Addım 1: Silməni başlatın
curl -X POST https://company.vatportal.az/api/etx/delete \
  -H "Content-Type: application/json" \
  -d '{
    "username": "istifadəçim",
    "password": "parolum",
    "serialNumbers": [
      "AA2501 10000001",
      "AA2501 10000002"
    ],
    "Is_signed": false
  }'

# Cavab: {"err_code": 0, "data": {"id": 123}}

# Addım 2: Silmə gedişatını izləyin
curl -X POST https://company.vatportal.az/api/job/read_proc_status \
  -H "Content-Type: application/json" \
  -d '{
    "username": "istifadəçim",
    "password": "parolum",
    "procId": 123
  }'

# Cavab: {"status": 2, "status_desc": "Proses Uğurla Tamamlandı"}
```

---

## Xəta İdarəetməsi

### Ümumi Xətalar

| Xəta Kodu | Təsvir | Həll |
|-----------|--------|------|
| 4 | Boş istifadəçi adı və ya parol | Etibarlı icazə məlumatları təmin edin |
| 5 | Yanlış istifadəçi adı və ya parol | İcazə məlumatlarını yoxlayın |
| 17 | Seriya və nömrə üzrə axtarış alınmadı və ya qaimə tapılmadı | Qaime nömrələrini yoxlayın |
| 18 | Portal uyğun qaimələri oxuya bilmədi | Sonra yenidən cəhd edin və ya dəstəklə əlaqə saxlayın |
| 19 | Silinə bilən qaimələrin sayı siyahınızla uyğun gəlmir | Aşağıya baxın |

Bu kodlar yalnız bu endpointə aiddir. İdxalda `17` kodunun [başqa mənası](./error-codes.md#xəta-17-qaimə-artıq-portaldadır) var.

### Xəta Kodu 19: Siyahı Uyğun Gəlmir

Portalın tapdığı silinə bilən qaimələrin sayı siyahınızdakı saydan fərqlidir. Bu hallarda baş verir:
- Qaimə başqa satıcıya aiddir
- Eyni nömrə siyahıda iki dəfə yazılıb
- Qaimə yanlış qovluqdadır (`Is_signed` parametrini yoxlayın)
- Qaimə statusu silməyə icazə vermir (artıq təsdiqlənib, və s.)

**Həll:**
1. Qaime seriya/nömrənin düzgün olduğunu yoxlayın
2. Qaimələrin imzalanmış və ya qaralama olduğunu yoxlayın (`Is_signed` düzgün təyin edin)
3. Portalda qaimə statusunu yoxlayın
4. Massivdəki bütün qaimələrin eyni qovluqda olduğuna əmin olun

### Qaimələrin bir hissəsi silindikdə

**Proses başlamazdan əvvəl** portal bütün siyahını yoxlayır. Bir nömrə tapılmırsa, silinə bilmirsə və ya digər qovluqdadırsa, sorğu xəta qaytarır və heç nə silinmir:

```json
{
  "serialNumbers": [
    "AA2501 10000001",  // silinə bilər
    "AA2501 10000002",  // silinə bilər
    "XX9999 99999999"   // tapılmadı: bütün sorğu rədd edilir
  ]
}
```

**Proses başladıqdan sonra** belə zəmanət yoxdur. Onun son statusunu həmişə yoxlayın. Proses `3` statusu ilə bitibsə, qaimələrin bir hissəsi artıq silinmiş ola bilər. Sorğunu təkrar göndərməzdən əvvəl hər qaiməni yoxlayın.

## Silmədən sonra

Qaimə portalda göndərilməmiş və imzalanmamış vəziyyətdə qalır. Quraşdırmanızdan asılı olaraq, ona bağlı ERP qaiməsi də ilkin vəziyyətə qayıdır.

Onu portaldan da həmişəlik silmək üçün ERP ID ilə [`/api/inv/delete`](./import-upload-invoices.md#göndərilməmiş-qaimələri-silmək) sorğusunu göndərin.

---

## Ən Yaxşı Təcrübələr

### ✅ EDİN

- **Silmədən əvvəl qaimə statusunu yoxlayın**
- **Düzgün `Is_signed` parametrindən istifadə edin** (qovluğa uyğun gəlsin)
- **Qaytarılan proses ID istifadə edərək prosesi izləyin**
- **Bütün qaimələri eyni qovluqda saxlayın** (hamısı qaralama VƏ YA hamısı imzalanmış)
- **Audit məqsədləri üçün silmə sorğularını qeyd edin**
- **İstifadəçilərə təsdiqləməzdən əvvəl silmənin tamamlandığını yoxlayın**

### ❌ ETMƏYİN

- **Eyni sorğuda qaralama və imzalanmış qaimələri qarışdırmayın**
- **Yoxlamadan silməyin** - əməliyyat geri qaytarıla bilməz
- **Proses monitorinqini nəzərdən qaçırmayın** - silmə səssiz şəkildə uğursuz ola bilər
- **Xəta zamanı dərhal yenidən cəhd etməyin** - əvvəlcə səbəbi araşdırın
- **Təsdiqlənmiş qaimələri silməyin** - əvəzinə rəsmi ləğv prosesindən istifadə edin

---

## Təhlükəsizlik Mülahizələri

### İcazə

- Yalnız icazəli portal istifadəçiləri qaimələri silə bilər
- Təhlükəsizlik üçün token əsaslı autentifikasiya tövsiyə olunur
- Silmə əməliyyatları sistemdə qeyd edilir

### Audit İzi

Sistem aşağıdakıları qeyd edir:
- Qaimələri kim sildi
- Nə vaxt silindilər
- Hansı qaimələr silindi
- Silmə uğurlu oldu və ya olmadı

---

## İstifadə Halları

### İstifadə Halı 1: Qaralama Qaimələri Toplu Silmək

**Ssenarı:** ERP sistemi xətalı qaimələr yaratdı, silmək və yenidən yaratmaq lazımdır

```json
{
  "username": "erp_istifadəçi",
  "password": "təhlükəsiz_parol",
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

### İstifadə Halı 2: Təsdiq Gözləyən İmzalanmış Qaiməni Silmək

**Ssenarı:** İmzalanmış qaimə qarşı tərəfə göndərilib, lakin xəta var. Silmək və düzəldilmiş versiya göndərmək lazımdır.

```json
{
  "username": "maliyyə_istifadəçi",
  "password": "təhlükəsiz_parol",
  "serialNumbers": [
    "MT2412 25000100"
  ],
  "Is_signed": true
}
```

### İstifadə Halı 3: Test Qaimələrini Təmizləmək

**Ssenarı:** İnkişaf/test zamanı yaradılmış qaimələri silmək lazımdır

```json
{
  "username": "test_istifadəçi",
  "password": "test_parol",
  "serialNumbers": [
    "TEST01 99990001",
    "TEST01 99990002"
  ],
  "Is_signed": false
}
```

---

## Miqrasiya Bələdçisi

Əgər hazırda `/api/inv/delete` istifadə edirsiniz və e-taxes-dan silmək lazımdırsa:

### Əvvəl (Yalnız Portal)

```json
POST /api/inv/delete
{
  "username": "istifadəçi",
  "password": "parol",
  "ids": ["ERP-INV-001", "ERP-INV-002"]  // ERP ID-ləri
}
```

### Sonra (E-taxes)

```json
POST /api/etx/delete
{
  "username": "istifadəçi",
  "password": "parol",
  "serialNumbers": ["AA2501 10000001", "AA2501 10000002"],  // Qaime nömrələri
  "Is_signed": false
}
```

**Əsas Fərqlər:**
1. ERP ID əvəzinə qaime seriya/nömrə istifadə edin
2. Qaimələrin imzalanıb-imzalanmadığını göstərin
3. Proses ID istifadə edərək izləyin
4. E-taxes-dan silir. Qaimə portalda göndərilməmiş vəziyyətdə qalır

---

## Əlaqəli Endpointlər

- [Qaimələri İdxal və Yükləmək](./import-upload-invoices.md) - Qaimələr yaradın və yükləyin
- [E-taxes-dan Endirmə](./download-from-etaxes.md) - E-taxes-dan qaimələri endirin
- [Polling Ən Yaxşı Təcrübələri](./polling-guide.md) - Proses gedişatını izləyin
- [Xəta Kodları](./error-codes.md) - Tam xəta arayışı

---

## Növbəti Addımlar

- [Qaimə statusları haqqında oxuyun →](./invoice-types.md)
- [Xəta idarəetməsi haqqında öyrənin →](./error-codes.md)
- [Autentifikasiya metodlarına baxın →](./authentication.md)

---

[← Sənədləşməyə qayıt](./README.md)
