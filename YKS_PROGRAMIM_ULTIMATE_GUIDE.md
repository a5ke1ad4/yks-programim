# YKS Sayısal Programım — Ultimate Klonlama & AI Program Rehberi

Bu rehber, kendi yapay zeka aracına (ChatGPT, Claude, Gemini vb.) yapıştırarak **YKS Sayısal** hedeflerine özel bir çalışma programı çıkarmanı ve bu programı kurulumsuz, oyunlaştırılmış, koyu temalı bir web takip uygulamasına (**PWA**) dönüştürmeni sağlar.

> **Güvenlik Notu:** Bu rehber hiçbir gerçek veritabanı adresi veya anahtarı içermez. Başlangıçta uygulama tamamen çevrimdışı (`localStorage`) çalışır; istersen telefon–bilgisayar eşitlemesi için kendi ücretsiz Supabase projeni bağlayabilirsin.

---

## Hızlı Başlangıç (3 Adım)

1. **Aşama 1 Promptunu** kopyala, `[...]` içindeki alanları kendi durumuna göre doldur ve yapay zekana gönder. Çıkan programı inceleyip saat yükünü onayla (gerekirse revize et).
2. Program onaylanınca aynı sohbette **Aşama 2 Promptunu** gönder ve tek dosyalı (`index.html`) uygulamanı ürettir.
3. Dosyayı tarayıcıda aç (ya da AI Studio / Vercel / Netlify ile yayınla), aşağıdaki **5 Dakikalık Test Listesi** ile doğrula. Çoklu cihaz eşitlemesi istiyorsan **Aşama 3** adımlarını uygula.

> **İpucu:** Program üretimi ile uygulama kodlamasını tek mesaja sıkıştırma. Önce programı netleştirmek hem daha gerçekçi ders dağılımı hem daha hatasız kod verir.

---

## Aşama 1 — Kişisel YKS Sayısal Programı Çıkarma Promptu

Aşağıdaki bloğun tamamını kopyala, `[...]` alanlarını doldur ve yapay zekana gönder:

```text
Sen deneyimli bir YKS Sayısal çalışma koçusun. Bana tarih tarih, saat saat gerçekçi ve uygulanabilir bir çalışma programı hazırlayacaksın. Henüz kod yazma; önce sadece onaylayacağım programı tablo/liste halinde üret.

### Kişisel Bilgilerim
- Sınıf / Durum: [11. sınıf / 12. sınıf / Mezun]
- Tarih Aralığı: [ör. 28 Aralık 2026 – 22 Ocak 2027 (26 gün)]
- Okul / Dershane Günleri ve Eve Geliş Saatim:
  - Pazartesi: [ör. Okul + Dershane, 21:00 sonrası → maks 1 saat]
  - Salı–Cuma: [ör. Okul var → maks 4 saat/gün]
  - Cumartesi–Pazar: [ör. Kamp / tatil → maks 10 saat/gün; deneme hafta sonu → maks 6 saat/gün]
  - Özel Tatil / Karne / Kamp Günleri: [ör. 31 Ara – 03 Oca yılbaşı kampı, 22 Oca karne]
- Mevcut Seviyem / Hedefim: [ör. TYT 75 net, AYT 45 net; hedef ilk 20k]
- Bitmemiş / Öncelikli Konularım:
  - AYT Matematik: [ör. Limit, Türev, İntegral, Diziler...]
  - AYT Fizik: [ör. Elektrik Alan, Paralel Levhalar, Manyetizma, İndüksiyon, Çembersel...]
  - AYT Kimya: [ör. Denge, Asit-Baz, Çözünürlük, Elektrokimya...]
  - AYT Biyoloji: [ör. Sinir, Endokrin, Dolaşım, Solunum, Boşaltım...]
  - Geometri: [ör. Çokgenler, Çember, Analitik...]
  - TYT Tekrar / Branş Denemesi: [ör. Haftada 2 TYT Türkçe + Mat branş]
- İzlediğim Kanallar / Hocalar & Soru Bankaları:
  - Matematik: [ör. Eyüp B / Mert Hoca + 345 / Orijinal]
  - Fizik: [ör. Özcan Aykın + 345]
  - Kimya: [ör. Ferrum / Görkem Şahin + 345 / Aydın]
  - Biyoloji: [ör. Dr. Biyoloji / Betül Biyoloji + Biyotik]
  - Geometri: [ör. Kenan Kara + Acil]
- Deneme & Toplu Analiz Düzenim: [ör. Hafta sonu genel deneme, her 3–4 denemede toplu analiz bloğu]
- Kesin İstemiyorum: [ör. Gece 23:30 sonrası çalışma, 1 saat altı bölük pörçük görevler, aynı güne iki ağır yeni fen konusu]

### Uyman Gereken Planlama Kuralları
1. Her görev bloğunun benzersiz bir kimliği (`id`), ders türü (`mat`, `fiz`, `kim`, `bio`, `geo`, `tyt`, `anl`), net süresi (`hrs`, ör. 1 / 1.5 / 2 / 3), başlığı ve kısa açıklaması (kanal + soru bankası) olsun.
2. **Tek Konu + Ertesi Gün Soru Bankası Eşleşmesi:** Ağır bir AYT Fizik veya AYT Kimya konu videosu hangi gün bitiyorsa, ertesi gün (veya bir sonraki müsait çalışma gününde) o konunun soru bankası çözüm bloğu mutlaka gelsin.
3. Pazartesi gibi okul+dershane yorgunluğu olan günler kesinlikle hafif (ör. 1 saat tekrar/branş) tutulsun.
4. Deneme çözdükten sonra ertelemek yerine planlı **toplu analiz** blokları (`type: 'anl'`) koy.
5. Her günün toplam saati verdiğim günlük tavanı ASLA aşmasın.
6. En sonda bana şu doğrulama özetini ver:
   - Toplam gün sayısı, toplam blok sayısı ve toplam çalışma saati
   - Hafta hafta saat dağılımı (W1, W2, W3, W4...)
   - Ders bazlı saat dağılımı (Mat, Fiz, Kim, Bio, Geo, TYT, Analiz)
   - Tüm "konu → ertesi gün soru bankası" eşleşmelerinin eksiksiz listesi
   - Varsa 2–4 adet dönemsel kamp/deneme/tatil etkinliği önerisi (gerçek tarihleriyle)

Çıktıyı verdikten sonra "Onaylıyor musun, değiştirmek istediğin gün/konu var mı?" diye sor ve ben onaylamadan kod üretme.
```

---

## Aşama 2 — Uygulama İnşa Promptu (Master Spec)

Aşama 1'deki programını onayladıktan sonra aynı sohbette aşağıdakinin tamamını kopyalayıp gönder. Eğer Aşama 1'i farklı bir sohbette yaptıysan, onayladığın programı bu promptun sonuna yapıştır.

```text
Onayladığımız YKS Sayısal programını kullanarak bana tek dosyalı (`index.html`), kurulumsuz, mobil uyumlu, çevrimdışı çalışan (`localStorage`), oyunlaştırılmış bir çalışma takip uygulaması (PWA) üret.

Harici framework veya build adımı KULLANMA (saf HTML + CSS + JavaScript). Aşağıdaki tasarım, mekanik ve güvenlik kurallarının tamamına birebir uy.

### 1) Tasarım Sistemi ve Anti-Slop Kuralları
- **Genel Karakter:** Koyu arduvaz editoryal üretkenlik arayüzü. Parlak mor/pembe gradient, kalın sol kenar çizgileri (`border-left`), yanıp sönen sahte durum noktaları, kutu içinde kutu yığını, köşe süsleri ve rol yapma / fantezi dili ("mühür kırılır" vb.) KESİNLİKLE YASAK.
- **Fontlar (Google Fonts):**
  - Ana yazı: `Plus Jakarta Sans` (400, 500, 600, 700)
  - Rakamlar ve sayaçlar: `IBM Plex Mono` (`font-variant-numeric: tabular-nums`)
- **Varsayılan Renk Tokenları (`:root`):**
  - `--bg: #0e1013`, `--surface: #15181d`, `--surface-hover: #1b1f26`, `--surface-inset: #101317`
  - `--border: #252a33`, `--border-strong: #323946`, `--divider: #1f242d`
  - `--text: #eceef2`, `--text-2: #a9b1be`, `--muted: #767f8e`
  - `--done: #38a879`, `--gold: #eab308`, `--combo: #f59e0b`, `--danger: #dc6a6a`
- **YKS Sayısal Ders Renk Kodları:**
  - Matematik (`s-mat`): `#83b2ec`
  - Fizik (`s-fiz`): `#e0a76b`
  - Kimya (`s-kim`): `#b0a4e3`
  - Biyoloji (`s-bio`): `#7ec099`
  - Geometri (`s-geo`): `#d99ab1`
  - TYT (`s-tyt`): `#9da6b5`
  - Analiz (`s-anl`): `#de909a`
- **Metadata Disiplini:** Statik etiket/tarih/puan bilgilerini yuvarlak hap kutulara (pill) koyma; sade metin ve `·` ayırıcı kullan. Kontroller tek satır (`white-space: nowrap`), dokunma hedefleri mobilde en az `44px` olsun.
- **Hareket & Erişilebilirlik:** Sadece `transform` / `opacity` animasyonları kullan; `prefers-reduced-motion: reduce` aktifken animasyon ve efektleri kapat; `@media print` ile yazdırmada temiz çıktı ver.

### 2) Sayfa Düzeni ve 4 Sekmeli Yapı
Üstte tek satırlık yapışkan bar: solda uygulama başlığı (`YKS Programım`), ortada 4 sekme (`Program`, `Video Süreleri`, `Kaynaklar`, `Başarım`), sağda `Yazdır` butonu. Sayfa araç çubuğunda `Ses` aç/kapat düğmesi ve `Sıfırla` düğmesi (`Evet / Vazgeç` satır içi onayla; `window.alert` / `window.confirm` kullanma).

1. **Program Sekmesi:**
   - Özet paneli: genel tamamlanma `%`, biten/toplam blok, biten/toplam saat, kalan gün, aktif gün serisi.
   - Oyunlaştırma şeridi: `Seviye` rozeti + XP çubuğu, aktif `Kombo` çarpanı, harcanabilir `Puan` bakiyesi, açılan `Rozet` sayacı.
   - Dönemsel etkinlik şeridi (`#eventStrip`): aktif etkinlik varsa adı, tarih aralığı, bonus çarpanı, mağaza indirimi ve mini görevleri; yoksa sıradaki etkinliğe kalan gün.
   - Takvim ısı haritası (her güne tıklayıp yumuşak kaydırarak atlama).
   - Ders filtreleri, canlı arama kutusu, hafta daralt/aç, görev erteleme/düzenleme (tarih değiştirme, başlık/süre düzenleme — `overrides` içinde saklanır) ve her görev satırında doğrudan `Odak` başlatma butonu.
2. **Video Süreleri Sekmesi:** Onayladığım programdaki kanal/oynatma listesi video ve süre özet tabloları.
3. **Kaynaklar Sekmesi:** Onayladığım programdaki soru bankaları, deneme stratejisi ve eşleşme kuralları.
4. **Başarım Sekmesi:**
   - **Ödül Mağazası:** Bakiye, ödül kartları (adet seçici ve indirim kademeleriyle), yeni özel ödül ekleme formu (`Ödül adı`, `Maliyet`, `Not`) ve ödül kullanım geçmişi (`claimLog`).
   - **Sezonluk Event Rozetleri:** Ayrı başlık altında (`açılan / toplam`).
   - **Kalıcı Başarım Rozetleri:** Ayrı başlık altında (`açılan / toplam`).

### 3) Oyunlaştırma Motoru ve Kesin Matematik
Tüm hesaplamalar `checks` + `gameState` üzerinden deterministik olarak hesaplansın (ekleme/çıkarma sapması olmasın):
- **Temel Görev:** `1 saat = 100 XP` ve `50 puan` (`Math.round(hrs * 100)` / `Math.round(hrs * 50)`).
- **10 Rütbeli Seviye Tablosu (`RANK_LEVELS`):**
  1. `0 XP` — Başlangıç
  2. `700 XP` — Isınma
  3. `1.800 XP` — Düzenli
  4. `3.200 XP` — Odak Çırağı
  5. `5.000 XP` — Sistem Ustası
  6. `7.200 XP` — Ritim Avcısı
  7. `9.800 XP` — Kampçı
  8. `12.800 XP` — Deneme Fatihi
  9. `16.200 XP` — Son Düzlük
  10. `20.000 XP` — YKS Efsanesi
- **Kombo Çarpanı:** `60 dakika` (`COMBO_WINDOW_MS = 3600000`) içinde art arda görev kapatınca çarpan `x1.0` → `x1.25` → `x1.5` → `x1.75` → maks `x2.0` olur. Ekstra kombo XP/puanı görev kimliğiyle (`comboAwarded[taskId]`) kaydedilir.
- **Odak Sayacı Modalı (`Date.now()` tabanlı):** Arka planda sekme uyusa bile sapmasın. Modlar: `25 dk`, `50 dk`, `Görev` (görev süresince), `Sayaç` (kronometre) ve özel `1–240 dk`. Görevli odak bitince o göreve tek seferlik `+%50` XP & puan bonusu (`focusBonusIds`); serbest odak bitince `+40 XP` / `+20 puan` (`freeFocusCount`). Canlı kalan süre üst araç çubuğunda da görünsün.
- **Gün `%100` Tamamlama Bonusu:** Bir gündeki tüm görevler bitince `+150 XP` / `+80 puan` (`dayClearAwarded`) ve kısa kutlama penceresi (ertesi güne geç butonuyla).
- **Web Audio API Sentez Ses Motoru:** Harici MP3 dosyası gerektirmeden kodla üretilen hafif sesler (tik atma, tik kaldırma, odak bitişi, seviye atlama, gün tamamlama, rozet açma, ödül alma, kilitli final uyarısı, büyük final akoru). `soundEnabled` tercihi saklansın.
- **Mikro Geri Bildirim:** Tik atınca tıklanan noktada hafif kıvılcım ve yüzen `+XP · +puan · x1.5 · odak · [etkinlik]` etiketi.

### 4) Dikkat Dağıtmayan Ödül Mağazası & Toplu İndirim
- **Varsayılan Ödüller (`REWARDS_VERSION = 4`):** Kaydırma tuzağı (reels/telefon) veya zorunlu temel ihtiyaç (çay/kahve, kısa nefes molası) EKLEME. Başlangıç listesi net olsun:
  - `rw_music`: `15 dk müzik / edit molası` (`55p`)
  - `rw_game`: `30 dk oyun veya YouTube` (`110p`)
  - `rw_anime`: `Anime bölümü` (`150p`)
  - `rw_film`: `Film` (`550p`)
- **Adet Seçici & Toplu Alım İndirimi:** Her kartta `− / +` adet seçici (`1–8`) ve tıklanabilir kademe etiketleri:
  - `2+` adet: `-%10`
  - `3+` adet: `-%15`
  - `4+` adet: `-%20`
  - `5+` adet: `-%25`
- **Birleşik İndirim Tavanı:** Aktif dönem etkinliği indirimi toplu indirimle toplanır ama `MAX_COMBINED_DISCOUNT_PCT = 35` (`-%35`) değerini ASLA geçemez. Üstü çizili eski fiyat, indirimli toplam ve tasarruf miktarı (`-X p (%Y)`) açıkça gösterilsin; `claimLog` ve bildirimlerde indirim yazılsın.
- **Versiyon Göçü:** İleride varsayılan ödüller güncellenirse (`rewardsVersion`) kullanıcının kendi eklediği özel ödüller silinmeden korunsun.

### 5) Otomatik Tarihli Dönem Etkinlikleri & Rozet Mimarisi
Etkinlikler manuel düğme olmadan **sadece kullanıcının gerçek yerel tarihine** göre otomatik devreye girsin (`YYYY-MM-DD`). Program tarihlerime uygun 2–4 etkinlik tanımla (şablon):
- **Yılbaşı / Kış Kampı (`newyear`):** Çam-lacivert palet (`--bg: #0c1218`, `--gold: #f0c44d`, `--event-accent: #9ec5f0`), en fazla 24 adet hafif CSS kar tanesi, `+%25 XP & puan`, tüm mağazada ekstra `-%10`, mini görevler ve sezonluk rozetler.
- **Hafta Sonu Kampı (`camp2`):** Kobalt-lacivert (`--bg: #0d1018`, `--event-accent: #7ea6f5`), ince ufuk parlaması, `+%20 XP & puan`, `2+` adet alımda ekstra `-%10`.
- **Deneme Hafta Sonu (`exam`):** Kül-bordo (`--bg: #110e12`, `--event-accent: #df8088`), analiz/denemede `+%25` diğerlerinde `+%15`, Film/Anime'de ekstra `-%10`.
- **Karne / Son Gün Finali (`karne`):** Bronz-slate (`--bg: #11100b`, `--gold: #f0c030`), `+%50 XP & puan`, tüm mağazada ekstra `-%15`.
- **Rozet Mimarisi:**
  - Kalıcı rozetler (hedef: `30–38` adet): ilk görev, seri günler, pazartesi disiplini, odak oturumu sayıları ve dakikaları, toplu indirim tasarrufu, ödül sayısı, 5/15 tam gün, AYT Fizik / Kimya / Türev / İntegral / Biyoloji Sistemler / Geometri / Tüm Analizler kilometre taşları.
  - Sezonluk rozetler (hedef: `8–10` adet): sadece ilgili etkinlik penceresi aktifken yeni açılabilir; kazanıldıktan sonra etkinlik bitse de koleksiyonda kalır (alttaki görev geri alınırsa geri sarılır).

### 6) N Günlük Büyük Final (Editoryal Çalışma Yükü Grafiği)
Sayfanın en altında tüm sekmelerde görünen, kutusuz, sade, yüksek zanaatkarlıklı bir kapanış bölümü olsun:
- Üstte `1px` tam genişlikli ince sınır çizgisi ve üzerinde ilerleme oranıyla (`transform: scaleX`) dolan altın çizgi.
- Asimetrik başlık: solda tarih aralığı, başlık (`N Günlük Büyük Final`) ve kısa 1 satır açıklama; sağda büyük `IBM Plex Mono` tam gün sayacı (ör. `0/26` ve `%0`).
- **Orantılı Sütun Grafiği:** Programdaki her gün için 1 etkileşimli `<button>` sütun. Sütun yüksekliği **o günün gerçek saat yüküyle orantılı** olsun (`1s` kısa çubuk, `4s` orta, `10s` kamp zirvesi). İç dolgu alttan yukarı `transform: scaleY` ile dolsun. Hafta geçişlerinde ince ayırıcı çizgi, alt eksende ise etkinlik başlangıç etiketleri ve ilk/son tarih yer alsın.
- **Gerçek Etkileşim:** Herhangi bir sütunun üzerine gelince / odaklanınca alt satırda canlı olarak `Tarih · Saat · Biten/Toplam blok · Etkinlik` bilgisi yazsın; tıklayınca `Program` sekmesine geçip doğrudan o güne kaydırsın.
- **Kilitli & Açık Durum:** Kilitliyken `Kalanı göster` butonu hafif titreşim + kilit sesi + kaç gün/blok/saat kaldığını bildiren toast versin. Tüm görevler `%100` olunca altın tema (`data-finale="unlocked"`), **`+2.500 XP` / `+1.250 puan`** bonusu, konfeti, final özeti penceresi (8 istatistikli ızgara) ve panoya **`Özeti kopyala`** butonu aktif olsun.

### 7) Geri Sarma ve Eksiksiz Sıfırlama Güvenliği
- **`reconcileGameAwards()`:** Bir görevin tiki kaldırıldığında, artık koşulu sağlamayan gün `%100` bonusu, kombo ödülü, etkinlik ödülü, mini görev ödülü, rozetler ve Büyük Final bonusu otomatik olarak geri sarılsın.
- **`Her şeyi sıfırla?`:** Çalışan odak sayacı durdurulsun ve modal kapatılsın; `checks`, `comboCount`, `comboLastTs`, `comboPeak`, `comboAwarded`, `eventAwarded`, `eventQuestsAwarded`, `grandFinaleAwarded`, `grandFinaleDate`, `focusBonusIds`, `focusSessions`, `focusMinutes`, `freeFocusCount`, `dayClearAwarded`, `unlockedBadges`, `claimLog`, gece görevi sayaçları EKSİKSİZ sıfırlansın. **Yalnızca `soundEnabled`, `rewards` ve `rewardsVersion` korunsun.**
- **`localStorage` Yapısı:** Görev tikleri ve erteleme/düzenlemeler için ayrı anahtar (`yks_program_state_v1`), oyunlaştırma durumu için ayrı anahtar (`yks_program_game_v1`).

### 8) İsteğe Bağlı Bulut Katmanı Hazırlığı
Şu an çevrimdışı çalışacak şekilde bitir ama `loadCloudProgress`, `saveTaskToggle`, `savePlanState` gibi fonksiyon sınırlarını temiz ayır; istersem sonra **Aşama 3** ile Supabase bağlayabileyim.
```

---

## Aşama 3 — Opsiyonel: Supabase ile Telefon–Bilgisayar Eşitleme

Çevrimdışı kullanım sana yetiyorsa bu bölümü atla. Telefonundan ve bilgisayarından aynı anda eşitlemek istiyorsan:

### 1. Ücretsiz Supabase Projesi Aç
1. [supabase.com](https://supabase.com) üzerinden ücretsiz bir hesap ve yeni proje oluştur.
2. **Project Settings → API** bölümünden şu iki değeri al:
   - `Project URL` → `<YOUR_SUPABASE_URL>`
   - `anon public key` → `<YOUR_SUPABASE_ANON_KEY>`
   *(Service role / secret anahtarını ASLA tarayıcı koduna koyma!)*

### 2. SQL Editor'da Tabloları ve RLS Güvenliğini Oluştur
Sol menüden **SQL Editor → New query** aç, aşağıdaki SQL'in tamamını yapıştırıp çalıştır:

```sql
create table if not exists public.task_progress (
  user_id uuid not null references auth.users(id) on delete cascade,
  task_id text not null,
  completed boolean not null default false,
  updated_at timestamptz not null default now(),
  primary key (user_id, task_id)
);

alter table public.task_progress enable row level security;

create policy "users_manage_own_task_progress"
  on public.task_progress
  for all
  using (auth.uid() = user_id)
  with check (auth.uid() = user_id);

create table if not exists public.user_plan_state (
  user_id uuid primary key references auth.users(id) on delete cascade,
  overrides jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);

alter table public.user_plan_state enable row level security;

create policy "users_manage_own_plan_state"
  on public.user_plan_state
  for all
  using (auth.uid() = user_id)
  with check (auth.uid() = user_id);
```

### 3. Yapay Zekana Vereceğin Supabase Bağlama Promptu

```text
Mevcut `index.html` dosyama opsiyonel Supabase Auth + Realtime çoklu cihaz eşitleme ekle. Tasarımı ve yerel çevrimdışı çalışmayı bozma; giriş yapılmadığında uygulama yine tamamen `localStorage` üzerinden çalışmaya devam etsin.

- `@supabase/supabase-js@2` CDN kullan.
- Bağlantı değişkenlerini yer tutucu olarak bırak:
  `const SUPABASE_URL = '<YOUR_SUPABASE_URL>';`
  `const SUPABASE_ANON_KEY = '<YOUR_SUPABASE_ANON_KEY>';`
- Üst araç çubuğuna açılır/kapanır `Bulut Eşitleme` çekmecesi ekle (Kayıt Ol, Giriş Yap, Çıkış Yap, eşitleme durumu).
- Görev tikleri `public.task_progress` (`user_id, task_id, completed`) tablosuna `onConflict: 'user_id,task_id'` ile yazılsın.
- Görev erteleme/düzenleme ve oyunlaştırma durumu `public.user_plan_state` tablosunun `overrides` JSONB alanı içinde (`__gameState` anahtarıyla) `onConflict: 'user_id'` ile saklansın.
- İlk girişte bulut boş ama cihazda yerel veri varsa tek seferlik otomatik taşıma (migration) yapsın.
- Supabase Realtime ile iki sekme/cihaz açıkken değişiklikler anında yansısın.
- `user_plan_state` tablosu henüz kurulmamışsa (`42P01` veya `PGRST205` hatası) çökmek yerine çekmece içinde kopyalanabilir SQL uyarısı göstersin.
```

> **Güvenlik Hatırlatması:** Kendi dosyana gerçek `anon public` anahtarını koyabilirsin ancak RLS politikalarının açık olduğunu mutlaka kontrol et; başkalarının senin projene yazmasını engelleyen katman RLS'dir.

---

## Aşama 4 — Hızlı Bakım ve Özelleştirme Promptları

Uygulama çalışmaya başladıktan sonra güncelleme yapmak için yapay zekana kısa talimatlar atabilirsin:

- **Programı Yeniden Dengele:**
  ```text
  Mevcut `index.html` dosyasındaki tasarım ve oyunlaştırma koduna dokunmadan sadece PLAN verisini güncelle: [tarih] gününe yeni görev ekle, [eski görev] görevini [yeni tarih] gününe taşı ve hafta/genel saat toplamlarını yeniden hesapla. Tüm mevcut görev `id` değerlerini mümkün olduğunca koru ki tiklerim silinmesin.
  ```
- **Yeni Ödül Ekle / Fiyat Güncelle:**
  ```text
  Mağazadaki `DEFAULT_REWARDS` listesini güncelle ve `REWARDS_VERSION` değerini 1 artır. Kullanıcının kendi eklediği özel ödülleri ve geçmiş `claimLog` kayıtlarını kesinlikle silme.
  ```
- **Tema / Etkinlik Tarihi Değiştir:**
  ```text
  `EVENT_DEFS` içindeki etkinlik tarihlerini şu aralıklarla güncelle: [etkinlik adı: YYYY-MM-DD – YYYY-MM-DD]. Otomatik tarih mantığını koru; manuel önizleme düğmesi ekleme.
  ```
- **Özel Varsayılan Tema İste:**
  ```text
  Uygulamanın açılış temasını [Yılbaşı / Kamp / Deneme / Karne] paletine çek ama etkinlik XP çarpanı, mağaza indirimi ve sezonluk rozet kilitlerini gerçek tarihlerine bağlı bırak.
  ```

---

## 5 Dakikalık Test & Doğrulama Listesi

AI uygulamanı ürettikten sonra kullanmaya başlamadan önce bu 7 kontrolü mutlaka yap:

1. **Saat Toplamı Kontrolü:** Program başlığındaki toplam saat ile hafta toplamlarının (`W1 + W2 + ...`) birebir tuttuğunu kontrol et.
2. **Tik Geri Alma Testi:** 2–3 göreve tik at → birinin tikini kaldır → XP, puan, kombo, gün bonusu ve rozetlerin doğru geri sarıldığını gör.
3. **Odak Sayacı Testi:** Bir görevde `Odak` başlat → 1 dakika bekleyip `Bitir & Bonus al` de → `+%50` bonusun sadece bir kez verildiğini doğrula.
4. **Mağaza Toplu İndirim Testi:** Bir ödülden `5` adet seç → `-%25` indirim uygulansın; aktif etkinlik varsa toplam indirimin `-%35` tavanını geçmediğini doğrula.
5. **Tam Sıfırlama Testi:** Biraz XP, odak ve rozet biriktir, ardından `Sıfırla → Evet` yap → XP, puan, odak dakikası, rozet, kombo hepsinin **0** olduğunu ama eklediğin özel ödülün ve ses ayarının kaldığını doğrula.
6. **Final Grafiği Etkileşimi:** En alttaki `N Günlük Büyük Final` sütunlarından birinin üzerine gel (canlı bilgi değişsin) ve tıkla (ilgili güne yumuşak kaydırsın).
7. **Mobil Görünüm:** Tarayıcıda ekranı `390px` genişliğe indir → yatay taşma olmamalı, üst menü ve butonlar temiz hizalanmalı.
