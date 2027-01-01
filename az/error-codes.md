# Xəta Kodları Arayışı

VatPortal API xəta kodlarına və onların həlli üçün tam bələdçi.

## Ümumi Xəta Kodları

`err_code` dəyərini çağırdığınız endpointə görə oxuyun: bəzi kodların mənası idxal, endirmə və oxuma üçün fərqlidir. Silmə endpointlərinin [öz kodları](#silmə-xətaları) var.

| Kod | Xəta | Təsvir | Həll |
|-----|------|--------|------|
| `1` | Yanlış Sorğu Metodu | HTTP metodu yanlışdır | `POST` istifadə edin. Yalnız `/auth/reset_start.php` üçün `GET` lazımdır |
| `2` | Yanlış Content-Type | Sorğu gövdəsi `application/json` deyil | `Content-Type: application/json` təyin edin |
| `3` | Kök Elementlər Çatışmır | Məcburi sahə yoxdur və ya JSON yanlışdır | Sorğu strukturunu yoxlayın |
| `4` | Boş İcazə Məlumatları | İstifadəçi adı və ya parol boşdur, yaxud `procId` yanlışdır | İcazə məlumatlarını və müsbət `procId` göndərin |
| `5` | Yanlış İcazə Məlumatları | Giriş alınmadı | İstifadəçi adı və parolu və ya giriş tokenini yoxlayın. `x-vatpapikey` başlığında məxfi API açarı göndərildikdə də bu xəta qaytarılır |
| `6` | Boş Siyahı | Qaimə yoxdur, axtarış meyarı çatışmır və ya tarix aralığı yanlışdır | Qaimələri, ID-ləri və ya hər iki tarixi əlavə edin |
| `7` | Şirkət Tapılmadı | Portal şirkəti tapmadı | Subdomeni və hesabı yoxlayın |
| `8` | Şirkətə Giriş Hüququ Yoxdur | Hesabınızın `phone` ilə seçilən şirkətə giriş hüququ yoxdur | Şirkətin hesabınızda qeydiyyatdan keçdiyini yoxlayın |
| `9`, `10` | Yanlış Tarix (endirmə) | `date_from` (9) və ya `date_to` (10) boşdur və ya yanlışdır | `dd.mm.yyyy` formatından istifadə edin |
| `10`, `11`, `12` | Proses Oxunmur (oxuma) | Proses tapılmadı (10), başqa şirkətə aiddir (11), tapşırıq tapılmadı (12) | `procId` və `phone` dəyərlərini yoxlayın |
| `10`–`13`, `16` | Proses Başlamadı | Ayarlar, prosesin yaradılması və ya marşrut üzrə xəta | Yenidən göndərməzdən əvvəl prosesin başlayıb-başlamadığını yoxlayın, sonra dəstəklə əlaqə saxlayın |
| `14` | Qaimə Validasiya Xətası | Qaimə yoxlamadan keçmədi. İdxal başlamır | [Qaimə səviyyəli xətalara](#qaimə-səviyyəli-xətalar-err_code-14) baxın |
| `15` | Yararlı ASAN Nömrəsi Yoxdur | Bu əməliyyat üçün yararlı ASAN İmza nömrəsi yoxdur | Portaldakı və `phone` sahəsindəki nömrəni yoxlayın |
| `17` | Qaimə Artıq Portaldadır | Qaimələr və ya onlardan ən azı biri artıq portaldadır. Yeni proses başlamır | [Hər imzanı yoxlayın](#xəta-17-qaimə-artıq-portaldadır) |
| `20` | Telefon Məşğuldur | Bu ASAN İmza nömrəsində artıq proses gedir. Sorğu növbəyə alınmır | Proses bitdikdən sonra eyni qaimələri göndərin |
| `21` | Proses Qeydə Alınmadı | İdxal: yeni proses və ya onun qeydləri saxlanmadı. Endirmə: istiqamət və ya filtr yanlışdır, yaxud proses başlaya bilmədi | İdxal: yenidən göndərməzdən əvvəl mövcud prosesləri yoxlayın. Endirmə: `dir` dəyərini və [filtrləri](./download-from-etaxes.md#filtr-qaydaları) yoxlayın |
| `22` | Giriş Məlumatları Saxlanmadı (endirmə) | Prosesin giriş məlumatları saxlanmadı | Dəstəklə əlaqə saxlayın |
| `23` | Başlanma Təsdiqlənməyib (endirmə) | Proses başlamış ola bilər, amma portal bunu təsdiqləyə bilmədi | Portalda proseslər siyahısını yoxlayın. [Sorğunu avtomatik təkrarlamayın](./download-from-etaxes.md#başlanma-təsdiqlənmədikdə-xəta-23) |
| `100` | Balans Kifayət Etmir (partnerlər) | Partner hesabının balansı endirmə üçün kifayət etmir | Hesab menecerinizlə əlaqə saxlayın |

### Xəta 17: Qaimə Artıq Portaldadır

17 xətası yeni proses başlatmır. Onun iki mənası ola bilər. Hansının aid olduğu quraşdırmanızdan asılıdır, bəzi quraşdırmalarda isə sorğudan sorğuya dəyişə bilər:

- sorğudakı **hər** qaimə artıq imzalanıb, və ya
- sorğudakı ERP ID-lərdən **ən azı biri** artıq portaldadır və imzalanmamış ola bilər. Bu halda yeni qaimələr də daxil olmaqla bütün sorğu rədd edilir.

Ona görə 17 kodunu imzanın sübutu hesab etməyin. [Hər qaimənin imzasını yoxlayın](./polling-guide.md#hər-qaimənin-imzasını-yoxlayın), sonra yalnız çatışmayan qaimələri göndərin. Kodunuz hər iki halı nəzərə almalıdır.

### Xəta 20: Bir ASAN İmza Nömrəsində Bir Proses

Bir ASAN İmza nömrəsində eyni anda yalnız bir proses işləyə bilər. O işləyərkən eyni nömrə üçün yeni sorğu, yalnız idxal olsa belə, 20 xətası ilə rədd edilir. Bir neçə qaiməni bir sorğuda göndərin, proses işləyərkən gələn qaimələri isə növbəti sorğuya qoyun. Nömrə sessiyanın son fəaliyyətindən sonra təxminən 10 dəqiqə məşğul qala bilər.

**Qeyd:** Aşağıdakı qaimə səviyyəli kodlar ayrı siyahıdır. `data.invoices` daxilində `20` "Telefon Məşğuldur" yox, "alıcı göstərilməyib" deməkdir.

## Qaimə Səviyyəli Xətalar (err_code: 14)

`err_code: 14` olduqda `data.invoices` elementlərini qaimələrinizin sırası ilə oxuyun. Hər qaimə üçün bir cüt kod var: `[qaimə kodu, məhsul kodu]`.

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

Burada qaimə #1-in özündə xəta yoxdur (`0`), amma məhsullarından birinin adı boşdur (`43`). Məhsullar yoxlanmayıbsa, ikinci dəyər boş massiv ola bilər.

Sonrakı yoxlama əvvəlki kodu əvəz edə bilər, ona görə bir cüt bütün problemləri göstərməyə bilər. Yenidən göndərməzdən əvvəl qaimənin bütün məhsullarını yoxlayın.

### Qaimə Strukturu Xətaları

| Kod | Xəta | Həll |
|-----|------|------|
| `18` | `seller` mövcud deyil | `seller` sahəsi əlavə edin |
| `19` | `seller` VÖEN-i yanlışdır | Tam olaraq 10 rəqəm istifadə edin |
| `20` | `buyer` mövcud deyil | `buyer` sahəsi əlavə edin |
| `21` | `buyer` VÖEN-i yanlışdır | Tam olaraq 10 rəqəm istifadə edin |
| `22` | Əsas məlumat mövcud deyil | `main_info` sahəsi əlavə edin |
| `23` | Əsas məlumat boşdur | Boş olmayan təsvir təmin edin |
| `37` | Qaimə ID mövcud deyil | `id` sahəsi əlavə edin |
| `38` | Qaimə ID çox qısadır | Ən azı 7 ASCII simvolu yazın, kənarlarda boşluq saxlamayın |
| `39` | Məhsul massivi yoxdur | `items` massivi əlavə edin |

### Qaimə Məbləğ Xətaları

| Kod | Xəta | Həll |
|-----|------|------|
| `24` | `sum_subtotal1` mövcud deyil | `sum_subtotal1` sahəsi əlavə edin |
| `25` | `sum_subtotal1` yanlışdır | Müsbət ədəd istifadə edin |
| `26` | `sum_subtotal2` mövcud deyil | `sum_subtotal2` sahəsi əlavə edin |
| `27` | `sum_subtotal2` yanlışdır | Müsbət ədəd istifadə edin |
| `28` | `sum_total` mövcud deyil | `sum_total` sahəsi əlavə edin |
| `29` | `sum_total` yanlışdır | Müsbət ədəd istifadə edin |
| `30` | `sum_aksiz` yanlışdır | Qeyri-mənfi ədəd istifadə edin |
| `31` | `sum_apply_vat_amount` yanlışdır | Qeyri-mənfi ədəd istifadə edin |
| `32` | `sum_skip_vat_amount` yanlışdır | Qeyri-mənfi ədəd istifadə edin |
| `33` | `sum_vat_zero` yanlışdır | Qeyri-mənfi ədəd istifadə edin |
| `34` | `sum_vat_free` yanlışdır | Qeyri-mənfi ədəd istifadə edin |
| `35` | `sum_vat_amount` yanlışdır | Qeyri-mənfi ədəd istifadə edin |
| `36` | `sum_ttax` yanlışdır | Qeyri-mənfi ədəd istifadə edin |

### Xüsusi Qaimə Növü Xətaları

| Kod | Xəta | Həll |
|-----|------|------|
| `61` | Qaimə növü dəstəklənmir | `default` və ya `avans` istifadə edin. `goodsTransfer` yalnız quraşdırmanız dəstəklədikdə işləyir |
| `62` | Avans qaiməsi tapılmadı | İstinad etdiyiniz avans qaiməsini yoxlayın |
| `63` | Mənbə anbarı göstərilməyib | Malların köçürülməsi üçün `from_wh` əlavə edin |
| `64` | Təyinat anbarı göstərilməyib | Malların köçürülməsi üçün `to_wh` əlavə edin |

## Məhsul Səviyyəli Xətalar

Bu xətalar ayrı-ayrı sətir məhsulları ilə problemləri göstərir:

### Məhsul Strukturu Xətaları

| Kod | Xəta | Həll |
|-----|------|------|
| `40` | Məhsul ID mövcud deyil | Məhsula `id` sahəsi əlavə edin |
| `41` | Məhsul ID yanlışdır | Tam olaraq 10 rəqəm istifadə edin |
| `42` | Məhsul adı mövcud deyil | `name` sahəsi əlavə edin |
| `43` | Məhsul adı boşdur | Məhsul adı təmin edin |
| `44` | Ölçü vahidi mövcud deyil | `unit` sahəsi əlavə edin |
| `45` | Ölçü vahidi boşdur | Ölçü vahidi təmin edin (məs., "ədəd", "kq") |
| `50` | Barkod mövcud deyil | Rəqəmlərdən ibarət sətir göndərin |
| `51` | Ehtiyat kodudur | Barkod yenə də yalnız rəqəmlərdən ibarət olmalıdır: o, idxal zamanı yoxlanılır |

### Məhsul Məbləğ Xətaları

| Kod | Xəta | Həll |
|-----|------|------|
| `46` | Vahid qiymət mövcud deyil | `unit_price` sahəsi əlavə edin |
| `47` | Vahid qiymət yanlışdır | Müsbət ədəd istifadə edin |
| `48` | Miqdar mövcud deyil | `quantity` sahəsi əlavə edin |
| `49` | Miqdar yanlışdır | Müsbət ədəd istifadə edin |
| `52`, `53` | `subtotal1` mövcud deyil / müsbət deyil | Müsbət ədəd istifadə edin |
| `54`, `55` | `subtotal2` mövcud deyil / müsbət deyil | Müsbət ədəd istifadə edin |
| `56`, `57` | `total` mövcud deyil / müsbət deyil | Müsbət ədəd istifadə edin |
| `58`, `59` | `aksiz` / `aksizgrade` yanlışdır | Qeyri-mənfi ədəd istifadə edin |
| `60`, `61` | `apply_vat_amount` / `skip_vat_amount` yanlışdır | Qeyri-mənfi ədəd istifadə edin |
| `62`, `63` | `vat_zero` / `vat_free` yanlışdır | Qeyri-mənfi ədəd istifadə edin |
| `64`, `65` | `vat_amount` / `transport_tax` yanlışdır | Qeyri-mənfi ədəd istifadə edin |

## Silmə Xətaları

Silmə endpointlərində eyni nömrələrin bəzilərinin başqa mənası var.

| Endpoint | Kod | Mənası |
|----------|-----|--------|
| `/inv/delete` | `15` | Bir sorğuda ID-lərin sayı həddi aşır (ən çox 500) |
| `/inv/delete` | `16` | Şirkət yanlışdır |
| `/inv/delete` | `17` | Bəzi ID-lər silinə bilən, göndərilməmiş qaimələrə uyğun gəlmir |
| `/inv/delete` | `18` | Əlaqəli qaimə artıq yalnız portalda saxlanılan sənəd deyil |
| `/etx/delete` | `17` | Seriya və nömrə üzrə axtarış alınmadı və ya qaimə tapılmadı |
| `/etx/delete` | `18` | Portal uyğun qaimələri oxuya bilmədi |
| `/etx/delete` | `19` | Silinə bilən qaimələrin sayı siyahınızla uyğun gəlmir. Satıcını, qovluğu, `Is_signed` dəyərini və təkrar nömrələri yoxlayın |

## Ümumi Xəta Ssenariləri

### Ssenarı 1: Autentifikasiya Uğursuz Oldu

**Xəta:**
```json
{
  "res": 0,
  "err_code": 5,
  "err_msg": ""
}
```

**Yoxlama siyahısı:**
- ✅ İstifadəçi adı/parol düzdür?
- ✅ Token hələ etibarlıdır?
- ✅ Düzgün autentifikasiya metodundan istifadə edilir?
- ✅ Başlıq adı `x-vatpapikey` dir?

### Ssenarı 2: Yanlış Qaimə Strukturu

**Xəta:**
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

**Şərh:**
- Cüt qaimə #1-ə aiddir
- Qaimə kodu 37: Qaimə ID yoxdur
- Məhsul kodu 43: Məhsul adı boşdur

**Həll:**
```json
{
  "invoices": [{
    "id": "INV-2025-001",  // ← Əlavə edildi (xəta 37 həll olundu)
    "main_info": "Satış",
    "seller": "1234567890",
    "buyer": "0987654321",
    "sum_subtotal1": 100,
    "sum_subtotal2": 100,
    "sum_total": 100,
    "items": [{
      "id": "1000000001",
      "name": "Məhsul Adı",  // ← Əlavə edildi (xəta 43 həll olundu)
      "unit": "ədəd",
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

### Ssenarı 3: Proses Xətaları

**Proses statusunda xəta:**
```json
{
  "status": 3,
  "status_desc": "Process Finalized With Error",
  "stats": {
    "etx_exception": ["Invalid VOEN: 1111111111"]
  }
}
```

**Qeyd:** Bu validasiya xətası (err_code 14) deyil. Qaimə strukturu düzgün idi, lakin e-taxes onu biznes səbəblərinə görə rədd etdi (məs., e-taxes sistemində yanlış VÖEN).

**Nə etməli:** E-taxes, buradakı kimi, qaimə məlumatlarını rədd edibsə, əvvəlcə məlumatları düzəldin: eyni məlumatları yenidən göndərmək eyni cavabı verəcək. Əks halda status 3 olsa da, qaimələrin bir hissəsi imzalanmış ola bilər. Ona görə [hər imzanı yoxlayın](./polling-guide.md#hər-qaimənin-imzasını-yoxlayın) və yalnız imzalanmamış qaimələri eyni ERP ID-ləri ilə [yenidən göndərin](./polling-guide.md#sorğunu-yenidən-göndərmək).

## Debaq Məsləhətləri

### 1. Cavab Strukturunu Yoxlayın

Həmişə tam cavabı yoxlayın:

```javascript
fetch(url, options)
  .then(res => res.json())
  .then(data => {
    console.log('Tam cavab:', JSON.stringify(data, null, 2));

    if (data.err_code !== 0) {
      console.error('Xəta:', data.err_code);
      if (data.err_code === 14) {
        console.error('Qaimə xətaları:', data.data.invoices);
      }
    }
  });
```

### 2. Göndərməzdən Əvvəl Yoxlayın

```javascript
function validateInvoice(invoice) {
  const errors = [];

  if (!invoice.id || invoice.id.length < 7) {
    errors.push('Qaimə ID ən azı 7 simvol olmalıdır');
  }

  if (!invoice.seller || invoice.seller.length !== 10) {
    errors.push('Satıcı VÖEN tam olaraq 10 rəqəm olmalıdır');
  }

  if (!invoice.buyer || invoice.buyer.length !== 10) {
    errors.push('Alıcı VÖEN tam olaraq 10 rəqəm olmalıdır');
  }

  if (!invoice.main_info || invoice.main_info.trim() === '') {
    errors.push('Əsas məlumat tələb olunur');
  }

  if (!invoice.items || invoice.items.length === 0) {
    errors.push('Ən azı bir məhsul tələb olunur');
  }

  invoice.items?.forEach((item, idx) => {
    if (!item.name || item.name.trim() === '') {
      errors.push(`Məhsul ${idx + 1}: Ad tələb olunur`);
    }
    if (!item.id || item.id.length !== 10) {
      errors.push(`Məhsul ${idx + 1}: ID 10 rəqəm olmalıdır`);
    }
  });

  return errors;
}

// İstifadə
const errors = validateInvoice(myInvoice);
if (errors.length > 0) {
  console.error('Validasiya xətaları:', errors);
  // Sorğu göndərməyin
} else {
  // Sorğu göndərin
}
```

## Xəta Kodu Sürətli Arayış

### Kritik Xətalar (İcranı Dayandırın)
- **5** - Autentifikasiya uğursuz oldu → İcazə məlumatlarını düzəldin
- **14** - Validasiya uğursuz oldu → Qaimə məlumatlarını düzəldin
- **7, 8** - Şirkət tapılmadı və ya giriş hüququ yoxdur → Subdomeni və `phone` dəyərini yoxlayın
- **15** - Yararlı ASAN nömrəsi yoxdur → Portalda konfiqurasiya edin

### Əvvəlcə Yoxlayın, Sonra Yenidən Cəhd Edin
- **10–13, 16, 21** - Proses başlaya bilmədi → Başlayıb-başlamadığını yoxlayın, sonra yenidən göndərin
- **20** - Telefon məşğuldur → Qaimələri işləyən proses bitdikdən sonra növbəti sorğu ilə göndərin

### Müştəri Xətaları (Kodu Düzəldin)
- **1, 2, 3** - Sorğu formatı → Sorğu strukturunu düzəldin
- **4, 6** - Məlumat çatışmır → Tələb olunan sahələri əlavə edin

### Artıq Portaldadır
- **17** - Hər qaimənin imzasını yoxlayın. İmzalanmış qaimələr hazırdır

## Köməyə ehtiyacınız var?

Xətanı başa düşə bilmirsiniz?

1. **Bu sənədi axtarın** - Xəta kodunu tapmaq üçün Ctrl+F istifadə edin
2. **Nümunələri yoxlayın** - [Nümunələr bölməsinə](./examples.md) baxın
3. **JSON-u yoxlayın** - Onlayn JSON validatorundan istifadə edin
4. **curl ilə test edin** - Problemi təcrid edin
5. **Dəstəklə əlaqə saxlayın** - Tam xəta təfərrüatları ilə

---

[← Sənədləşməyə qayıt](../README.md) | [Nümunələrə baxın →](./examples.md)
