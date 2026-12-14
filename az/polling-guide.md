# Polling Ən Yaxşı Təcrübələri

**Əlçatan olduğu tarix:** v1.0 (1 İyun, 2021)

## İcmal

Bir çox VatPortal API əməliyyatları asinxrondur, yəni dərhal proses ID-si qaytarır və fonda işləməyə davam edir. Bu əməliyyatların statusunu yoxlamaq üçün `GET /job/read_proc_status` endpointindən istifadə etməlisiniz.

Bu bələdçi effektiv və etibarlı pollinqin tətbiqi üçün ən yaxşı təcrübələri təqdim edir.

---

## Polling-dən Nə Vaxt İstifadə Etmək Lazımdır

Aşağıdakı əməliyyatlardan hər hansı birini başlatdıqdan sonra proses statusu endpointini poll edin:

- **Qaimələri İdxal və Yükləmək** - [`POST /inv/import_upload_invoices.php`](./import-upload-invoices.md)
- **E-taxes-dan Endirmək** - [`POST /etx/import`](./download-from-etaxes.md)
- **E-taxes Qaimələrini Silmək** - [`DELETE /etx/delete`](./delete-etaxes-invoices.md)

Bütün bu endpointlər cavabda proses ID-si qaytarır:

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

Status yeniləmələri üçün poll etmək üçün bu `id`-dən istifadə edin.

---

## Tövsiyə Olunan Polling Strategiyası

### Proqressiv İntervallar (Tövsiyə Olunur)

**Əksər VatPortal əməliyyatları 3-5 dəqiqə çəkir.** Proqressiv intervallardan istifadə (sürətli başlayıb, sonra yavaşlamaq) cavabdehlik və server effektivliyi arasında ən yaxşı tarazlığı təmin edir:

```javascript
async function pollProcessStatus(procId) {
  let interval = 2000; // Cavabdehlik üçün 2 saniyə ilə başlayın
  const maxInterval = 10000; // 10 saniyədə məhdudlaşdırın
  const startTime = Date.now();
  let attempt = 0;

  while (true) {
    attempt++;

    const response = await fetch('https://company.vatportal.az/api/job/read_proc_status', {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
        'x-vatpapikey': 'SİZİN_TOKENİNİZ'
      },
      body: JSON.stringify({ procId })
    });

    const data = await response.json();

    // Prosesin tamamlanıb-tamamlanmadığını yoxlayın
    if (data.data.status === 2) {
      console.log('✅ Proses uğurla tamamlandı');
      return { success: true, data: data.data };
    }

    if (data.data.status === 3) {
      console.log('❌ Proses xətalarla tamamlandı');
      return { success: false, data: data.data };
    }

    // Keçmiş vaxta əsasən intervalı tənzimləyin
    const elapsedTime = Date.now() - startTime;

    if (elapsedTime > 120000) {
      // 2 dəqiqədən sonra, 10 saniyəyə yavaşladın
      interval = 10000;
    } else if (elapsedTime > 60000) {
      // 1 dəqiqədən sonra, 5 saniyəyə yavaşladın
      interval = 5000;
    }
    // İlk dəqiqə: 2 saniyədə saxlayın

    console.log(`⏳ Cəhd ${attempt} - Status: ${data.data.status_desc} - Növbəti poll ${interval/1000}s-də...`);
    await new Promise(resolve => setTimeout(resolve, interval));
  }
}
```

**Niyə proqressiv intervallar?**
- **İlkin sürətli cavab**: 2 saniyəlik intervallar sürətli əməliyyatları tutur
- **Azaldılmış server yükü**: Uzun müddətli proseslər üçün yavaş intervallar (orta 3-5 dəq)
- **2 dəqiqədən artıq əməliyyatlar üçün 60-70% az sorğu**
- **Daha yaxşı istifadəçi təcrübəsi**: Mümkün olduqda sürətli rəy, lazım olduqda səmərəli

### Alternativ: Eksponensial Geri Çəkilmə

Riyazi olaraq artan intervallar istədiyiniz ssenarilər üçün:

```javascript
async function pollWithExponentialBackoff(procId, maxAttempts = 60) {
  let interval = 1000; // 1 saniyə ilə başlayın
  const maxInterval = 10000; // 10 saniyədə məhdudlaşdırın

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    const response = await fetch('https://company.vatportal.az/api/job/read_proc_status', {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
        'x-vatpapikey': 'SİZİN_TOKENİNİZ'
      },
      body: JSON.stringify({ procId })
    });

    const data = await response.json();

    // Terminal vəziyyətləri yoxlayın
    if (data.data.status === 2) {
      return { success: true, data: data.data };
    }

    if (data.data.status === 3) {
      return { success: false, data: data.data };
    }

    // Eksponensial geri çəkilmə ilə gözləyin
    console.log(`⏳ Cəhd ${attempt} - Yenidən cəhddən əvvəl ${interval}ms gözləyir...`);
    await new Promise(resolve => setTimeout(resolve, interval));

    // İntervalı artırın (eksponensial geri çəkilmə: 1s → 1.5s → 2.25s → 3.37s → 5s → 7.5s → 10s)
    interval = Math.min(interval * 1.5, maxInterval);
  }

  throw new Error('Polling vaxt bitməsi');
}
```

### Sadə Sabit İnterval (İstehsal Üçün Tövsiyə Olunmur)

Yalnız sürətli əməliyyatlar və ya test üçün sabit intervallardan istifadə edin:

```javascript
async function pollWithFixedInterval(procId, maxAttempts = 60) {
  const pollInterval = 2000; // 2 saniyə (sabit)

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    const response = await fetch('https://company.vatportal.az/api/job/read_proc_status', {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
        'x-vatpapikey': 'SİZİN_TOKENİNİZ'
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

  throw new Error('Polling vaxt bitməsi');
}
```

**Xəbərdarlıq:** Sabit intervallar VatPortal-ın 3-5 dəqiqəlik əməliyyatları üçün səmərəsizdir və lazımsız server yükü yaradır.

---

## Əməliyyat Növünə Görə Polling İntervalları

Müxtəlif əməliyyatların müxtəlif tipik tamamlanma müddətləri var. **Əksər əməliyyatlar orta hesabla 3-5 dəqiqə çəkir**, ona görə də proqressiv intervallar tövsiyə olunur:

| Əməliyyat | Tipik Müddət | İlkin İnterval | Proqressiv Cədvəl |
|-----------|--------------|----------------|-------------------|
| **İdxal və Yükləmə** (upload: true) | **3-5 dəqiqə** | 2 saniyə | 2s (0-1dəq) → 5s (1-2dəq) → 10s (2dəq+) |
| **E-taxes-dan Endirmə** | 3-5 dəqiqə | 2 saniyə | 2s (0-1dəq) → 5s (1-2dəq) → 10s (2dəq+) |
| **E-taxes Qaimələrini Silmək** | 3-5 dəqiqə | 2 saniyə | 2s (0-1dəq) → 5s (1-2dəq) → 10s (2dəq+) |
| **Yalnız İdxal** (upload: false) | 30-60 saniyə | 2 saniyə | 2s (sabit) - tez tamamlanır |

**Qeyd:** Faktiki müddət aşağıdakılardan asılıdır:
- Emal olunan qaimələrin sayı
- E-taxes sistem cavab vaxtı
- Şəbəkə gecikmə
- PIN kodlarının daxil edilməsinin tələb olunub-olunmaması
- Pik saatlarda server yükü

---

## Proses Status Dəyərləri

Poll edərkən cavabdakı `status` sahəsini yoxlayın:

```json
{
  "res": 1,
  "err_code": 0,
  "data": {
    "status": 2,
    "status_desc": "Proses Uğurla Tamamlandı",
    "stats": {
      "imported": 5,
      "packet_created": 1,
      "login_done": true
    }
  }
}
```

### Status Kodları

| Status | Təsvir | Hərəkət |
|--------|--------|---------|
| `1` | Proses işləyir | Poll etməyə davam edin |
| `2` | Proses uğurla tamamlandı | Poll etməyi dayandırın - Uğur! |
| `3` | Proses xətalarla tamamlandı | Poll etməyi dayandırın - Xəta təfərrüatlarını yoxlayın, sonra [eyni sorğunu yenidən göndərin](#sorğunu-yenidən-göndərmək) |

**Vacib:** Yalnız `2` və `3` terminal vəziyyətlərdir. Hər hansı digər status üçün poll etməyə davam edin.

**Yalnız status `2` uğur deməkdir.** `stats` daxilindəki `invoice_signed: true` imzanın ASAN telefonunda (PIN2) təsdiqləndiyini göstərir. Bu, qaimənin e-taxes-da təsdiqləndiyi demək deyil: proses bundan sonra da status `3` ilə bitə bilər.

---

## PIN Kodları ilə Yükləmə Əməliyyatlarını İdarə Etmək

`upload: true` olduqda, proses PIN kodu təsdiqini tələb edir:

### PIN1 (Giriş) üçün Monitoring

```javascript
async function monitorForPIN1(procId) {
  while (true) {
    const response = await checkProcessStatus(procId);

    if (response.data.stats.pin1_code) {
      console.log(`📱 PIN1 kodu alındı: ${response.data.stats.pin1_code}`);
      console.log('⚠️ İstifadəçi bu kodu ASAN girişi vasitəsilə təsdiq etməlidir');

      // İstifadəçiyə telefonunu yoxlaması üçün bildiriş göndərin
      notifyUser('ASAN telefonunuzu yoxlayın və PIN1 kodunu təsdiq edin');

      // Girişin nə vaxt edilməsini aşkar etmək üçün poll etməyə davam edin
      while (!response.data.stats.login_done) {
        await sleep(2000);
        response = await checkProcessStatus(procId);
      }

      console.log('✅ Giriş təsdiqləndi');
      break;
    }

    await sleep(2000);
  }
}
```

### PIN2 (İmzalama) üçün Monitoring

```javascript
async function monitorForPIN2(procId) {
  while (true) {
    const response = await checkProcessStatus(procId);

    if (response.data.stats.pin2_code) {
      console.log(`📱 PIN2 kodu alındı: ${response.data.stats.pin2_code}`);
      console.log('⚠️ İstifadəçi qaimələri imzalamaq üçün bu kodu təsdiq etməlidir');

      // İstifadəçiyə telefonunu yoxlaması üçün bildiriş göndərin
      notifyUser('ASAN telefonunuzu yoxlayın və imzalamaq üçün PIN2 kodunu təsdiq edin');

      // İmzanın telefonda nə vaxt təsdiqlənməsini aşkar etmək üçün poll etməyə davam edin
      while (!response.data.stats.invoice_signed) {
        await sleep(2000);
        response = await checkProcessStatus(procId);
      }

      // Hələ son nəticə deyil: yalnız status 2 qaimənin e-taxes-da təsdiqləndiyini göstərir
      console.log('✅ İmza telefonda təsdiqləndi');
      break;
    }

    await sleep(2000);
  }
}
```

---

## Tam Nümunə: Polling ilə Tam İş Axını

```javascript
async function uploadInvoicesWithPolling(invoices) {
  try {
    // Addım 1: Yükləməni başlat
    console.log('📤 Qaimə yükləməsi başlayır...');
    const uploadResponse = await fetch('https://company.vatportal.az/api/inv/import_upload_invoices.php', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'x-vatpapikey': 'SİZİN_TOKENİNİZ'
      },
      body: JSON.stringify({
        upload: true,
        use_old_sys: false,
        invoices: invoices
      })
    });

    const uploadData = await uploadResponse.json();

    if (uploadData.err_code !== 0) {
      throw new Error(`Yükləmə uğursuz oldu: ${uploadData.err_msg}`);
    }

    const procId = uploadData.data.id;
    console.log(`✅ Yükləmə başladıldı. Proses ID: ${procId}`);

    // Addım 2: İdxal tamamlanması üçün monitoring
    console.log('⏳ İdxal gedişatı izlənir...');
    await waitForImport(procId);

    // Addım 3: PIN1 üçün monitoring
    console.log('⏳ PIN1 kodu gözlənilir...');
    await monitorForPIN1(procId);

    // Addım 4: Paket yükləməsi üçün monitoring
    console.log('⏳ Paketlər e-taxes-a yüklənir...');
    await waitForUpload(procId);

    // Addım 5: PIN2 üçün monitoring
    console.log('⏳ PIN2 kodu gözlənilir...');
    await monitorForPIN2(procId);

    // Addım 6: Son tamamlanmağı gözləyin
    console.log('⏳ Tamamlanır...');
    const finalStatus = await pollUntilComplete(procId);

    if (finalStatus.status === 2) {
      console.log('🎉 Bütün qaimələr uğurla yükləndi və imzalandı!');
      console.log(`📊 Statistika: ${JSON.stringify(finalStatus.stats, null, 2)}`);
      return { success: true, stats: finalStatus.stats };
    } else {
      console.log('❌ Proses xətalarla tamamlandı');
      console.log(`⚠️ Xəta: ${finalStatus.stats.etx_exception}`);
      return { success: false, error: finalStatus.stats.etx_exception };
    }

  } catch (error) {
    console.error('💥 Xəta:', error.message);
    throw error;
  }
}

// Tamamlanana qədər poll etmək üçün köməkçi funksiya
async function pollUntilComplete(procId) {
  let interval = 2000; // 2 saniyə
  const startTime = Date.now();
  let attempt = 0;

  while (true) {
    attempt++;
    const response = await checkProcessStatus(procId);

    if (response.data.status === 2 || response.data.status === 3) {
      return response.data;
    }

    // Keçmiş vaxta əsasən intervalı tənzimləyin
    const elapsedTime = Date.now() - startTime;
    if (elapsedTime > 120000) {
      interval = 10000;
    } else if (elapsedTime > 60000) {
      interval = 5000;
    }

    console.log(`⏳ Cəhd ${attempt} - Status: ${response.data.status_desc} - Növbəti poll ${interval/1000}s-də...`);
    await sleep(interval);
  }
}

function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}
```

---

## Sorğunu Yenidən Göndərmək

Status `3` ilə bitən prosesi **eyni sorğunu**, eyni ERP qaimə ID-ləri ilə, proses status `2` ilə bitənə qədər yenidən göndərməklə həll edirsiniz.

Yenidən göndərişdə portal əvvəlki göndərişin e-taxes-da yaratdığı qaralama qaiməni axtarır. Qaimə artıq imzalanıbsa, portal uğur bildirir; imzalanmayıbsa, portal onu imzalayır. Beləliklə, yenidən göndəriş ikinci qaimə yaratmır. Bir sorğuda yenidən göndərilən qaimələrlə yeni qaimələri qarışdırmaq olar.

Yenidən göndəriş yeni proses kimi işləyir: onu adi qaydada poll edin. ASAN telefonu PIN təsdiqini yenidən istəyə bilər.

Sorğu göndərəndə ala biləcəyiniz iki cavab:

| Kod | Mənası | Nə etməli |
|-----|--------|-----------|
| `20` | Telefon Məşğuldur: bu ASAN İmza nömrəsində artıq proses gedir | Qaimələri işləyən proses bitdikdən sonra yenidən göndərin |
| `17` | Qaimə artıq portalda var və ona imzalanmış qaimə əlavə olunub | Heç nə: bu qaimə hazırdır |

E-taxes qaimə məlumatlarını rədd edibsə (məsələn, `etx_exception`-da yanlış VÖEN), əvvəlcə məlumatları düzəldin: eyni məlumatları yenidən göndərmək eyni cavabı verəcək.

```javascript
// Proses status 2 ilə bitənə qədər eyni sorğunu göndərin
async function uploadUntilSuccess(request, maxSends = 3) {
  for (let send = 1; send <= maxSends; send++) {
    const response = await fetch('https://company.vatportal.az/api/inv/import_upload_invoices.php', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'x-vatpapikey': 'YOUR_TOKEN'
      },
      body: JSON.stringify(request) // eyni qaimələr, eyni ERP ID-ləri ilə
    });
    const result = await response.json();

    if (result.err_code === 20) {
      // Telefon Məşğuldur: işləyən prosesin bitməsini gözləyin, sonra yenidən göndərin
      await sleep(60000);
      continue;
    }

    if (result.err_code !== 0) {
      // 17: qaimə imzalanmış qaiməsi ilə artıq portaldadır (hazırdır)
      // Digər kodlar: sorğunu düzəldin (Xəta Kodlarına baxın)
      return { success: false, errCode: result.err_code };
    }

    const finalStatus = await pollUntilComplete(result.data.id);

    if (finalStatus.status === 2) {
      return { success: true, data: finalStatus }; // yeganə uğur
    }

    // Status 3: eyni sorğunu yenidən göndərin
    // (e-taxes qaimə məlumatlarını rədd edibsə, əvəzinə məlumatları düzəldin)
  }

  throw new Error('Yenidən göndərişdən sonra status 2 yoxdur: prosesi portalda yoxlayın');
}
```

---

## Ən Yaxşı Təcrübələr

### ✅ EDİN

- 3-5 dəqiqəlik əməliyyatlar üçün server yükünü azaltmaq üçün **proqressiv və ya eksponensial geri çəkilmədən istifadə edin** - vacibdir
- İlkin cavabdehlik üçün **2 saniyəlik intervallarla başlayın**
- **1-2 dəqiqədən sonra yavaşlayın** - Əksər əməliyyatlar hələ də işləyir, poll tezliyini azaldın
- **Tamamlanana qədər poll edin** - Proses 2 (uğur) və ya 3 (xəta) statusuna çatana qədər poll etməyə davam edin, proses həmişə tamamlanacaq
- Poll etməyi dayandırmaq üçün **terminal vəziyyətləri izləyin** (status 2 və ya 3)
- **Xətaları qeyri-adi şəkildə idarə edin** - e-taxes xətaları üçün `etx_exception` sahəsini yoxlayın
- PIN kodları tələb olunduqda **istifadəçilərə bildiriş göndərin**
- Debugging və monitoring üçün **polling cəhdlərini qeyd edin**
- Daha yaxşı təhlükəsizlik üçün istifadəçi adı/parol əvəzinə **token autentifikasiyasından istifadə edin**

### ❌ ETMƏYİN

- **Uzun əməliyyatlar üçün sabit intervallardan istifadə etməyin** - 3-5 dəqiqəlik proseslər üçün lazımsız yük yaradır
- **1 saniyədən sürətli poll etməyin** - Minimum interval 1 saniyə olmalıdır
- **Status kodlarını nəzərə almayın** - Həm `status`, həm də `err_code` yoxlayın
- **Xəta idarəetməsini atlayın** - Proses status 3 (xətalar) ilə tamamlana bilər
- **Tamamlandıqdan sonra poll etməyin** - Status 2 və ya 3 olduqda dayandırın
- **POST metodundan istifadə etməyin** - `read_proc_status` GET endpointidir
- **Bütün prosesləri eyni vaxtda poll etməyin** - Ardıcıl emal server yükünü azaldır

---

## Polling Zamanı Xəta İdarəetməsi

### E-taxes Xətalarını Yoxlayın

```javascript
async function checkForErrors(procId) {
  const response = await checkProcessStatus(procId);

  // E-taxes istisnalarını yoxlayın
  if (response.data.stats.etx_exception) {
    const errors = response.data.stats.etx_exception;

    if (errors.includes('NEED RETRY')) {
      console.log('⚠️ E-taxes sistemi məşğuldur - əməliyyat avtomatik olaraq təkrar cəhd ediləcək');
      // Poll etməyə davam edin - sistem təkrar cəhd edəcək
    } else {
      console.log('❌ E-taxes xətası:', errors);
      // Bunlar biznes məntiq xətalarıdır (yanlış VÖEN, məbləğlər uyğun gəlmir və s.)
      // Poll etməyi dayandırın və xətanı bildirin
      throw new Error(`E-taxes xətası: ${errors.join(', ')}`);
    }
  }
}
```

### Şəbəkə Xətalarını İdarə Etmək

```javascript
async function pollWithRetry(procId) {
  const maxNetworkRetries = 3;
  let networkRetry = 0;

  while (networkRetry < maxNetworkRetries) {
    try {
      const response = await checkProcessStatus(procId);
      networkRetry = 0; // Uğur halında sıfırlayın

      // Cavabı emal edin...

    } catch (error) {
      networkRetry++;
      console.log(`⚠️ Şəbəkə xətası (${networkRetry}/${maxNetworkRetries}): ${error.message}`);

      if (networkRetry >= maxNetworkRetries) {
        throw new Error('Şəbəkə xətası: Təkrar cəhdlərdən sonra qoşulmaq alınmadı');
      }

      // Təkrar cəhddən əvvəl gözləyin
      await sleep(2000 * networkRetry); // Artan geri çəkilmə
    }
  }
}
```

---

## Performans Optimallaşdırması

### Dəstə Emalı

Bir ASAN İmza nömrəsində eyni anda yalnız bir proses işləyə bilər: o işləyərkən eyni nömrə üçün yeni yükləmə `20` xətası (Telefon Məşğuldur) ilə rədd edilir. Bir neçə qaiməni bir sorğuya qoyun, proses işləyərkən gələn qaimələri isə növbəti sorğu ilə göndərin.

Bir neçə dəstə yükləyərkən, bütün prosesləri eyni vaxtda poll etməyin:

```javascript
// ❌ PİS: Hamısını eyni anda poll etmək
const processes = await Promise.all(batches.map(batch => uploadBatch(batch)));
await Promise.all(processes.map(proc => pollUntilComplete(proc.id)));

// ✅ YAXŞI: Ardıcıl emal
for (const batch of batches) {
  const proc = await uploadBatch(batch);
  await pollUntilComplete(proc.id);
  console.log(`✅ Dəstə ${batch.id} tamamlandı`);
}
```

### Ətraflı Məlumat üçün Proses Məlumatından İstifadə Edin

Ətraflı gedişat məlumatı üçün `GET /job/read_proc_data`-dan istifadə edin:

```javascript
async function getDetailedProgress(procId) {
  const response = await fetch('https://company.vatportal.az/api/job/read_proc_data', {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json',
      'x-vatpapikey': 'SİZİN_TOKENİNİZ'
    },
    body: JSON.stringify({ procId })
  });

  const data = await response.json();

  // Ətraflı qaimə emal məlumatını əldə edin
  console.log('Emal edilmiş qaimələr:', data.data.invoices);
  console.log('E-tax qaimələri:', data.data.etax_invoices);

  return data.data;
}
```

---

## Polling Tətbiqinizi Test Etmək

### Əvvəlcə Yalnız İdxal ilə Test Edin

Əsas pollinqi yoxlamaq üçün `upload: false` ilə test etməyə başlayın:

```javascript
// Sadə test halı - PIN kodları tələb olunmur
const testResponse = await uploadInvoices({
  upload: false,  // E-taxes əlaqəsi yoxdur
  invoices: [testInvoice]
});

const result = await pollUntilComplete(testResponse.data.id);
console.log('Test nəticəsi:', result);
```

### İnkişaf üçün Mock Cavab

```javascript
// Polling məntiqini test etmək üçün mock
function mockProcessStatus(attempt) {
  if (attempt < 5) {
    return { data: { status: 1, stats: {} } }; // İşləyir
  } else if (attempt < 10) {
    return { data: { status: 1, stats: { imported: 1 } } }; // İdxal edildi
  } else {
    return { data: { status: 2, stats: { imported: 1 } } }; // Tamamlandı
  }
}
```

---

## Monitoring və Qeydiyyat

### Tövsiyə Olunan Qeyd Formatı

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

### İzləmə üçün Metrikalar

- Ümumi polling cəhdləri
- Əməliyyat növünə görə orta tamamlanma vaxtı
- Vaxt bitməsi xətalarının tezliyi
- E-taxes xətalarının tezliyi
- PIN kodu təsdiqi üçün orta vaxt

---

## Əlaqəli Sənədlər

- [Qaimələri İdxal və Yükləmək](./import-upload-invoices.md) - Əsas yükləmə endpointi
- [E-taxes-dan Endirmək](./download-from-etaxes.md) - Endirmə endpointi
- [E-taxes Qaimələrini Silmək](./delete-etaxes-invoices.md) - Silmə endpointi
- [Xəta Kodları](./error-codes.md) - Tam xəta arayışı

---

[← Sənədləşməyə qayıt](./README.md)
