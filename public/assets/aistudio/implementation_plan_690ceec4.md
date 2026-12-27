# Dopamin & Oyunlaştırma Katmanı Planı

Mevcut sade koyu temalı **YKS Programım** arayüzünü bozmadan, çalışmaya başlamayı ve masada kalmayı gerçekten çekici kılan bir oyunlaştırma katmanı eklenir: **odak sayacı + kombo çarpanı, XP/seviye/rütbe, kişisel ödül mağazası, başarım rozetleri, tok Web Audio ses efektleri ve gün sonu kutlaması**.

## User Review & Critical Decisions

> [!IMPORTANT]
> Tüm tercihlerin Faz 1 cevaplarına göre plana alındı; tek kritik ürün kararı, **sonsuz puan kasmayı (check/uncheck suistimalini) engelleme** yaklaşımıdır.

- **Confirmed Decision — Oyunlaştırma Kapsamı**: 5 mekaniğin tamamı eklenir: odak sayacı & kombo çarpanı, XP/seviye/rütbe, kişisel ödül mağazası, başarım rozetleri & özel görevler, gün sonu kutlaması.
- **Confirmed Decision — Geri Bildirim Şiddeti**: Tok ve kısa sentezlenmiş ses efektleri, kutucuk çevresinde hızlı mikro efektler (`+XP`, kombo göstergesi) ve rahatsız etmeyen anlık bildirimler.
- **Confirmed Decision — Görsel Dil**: Mevcut koyu slate tema (`#0e1013` / `#15181d` / `#252a33`), `Plus Jakarta Sans` + `IBM Plex Mono` (`tabular-nums`) korunur; oyunsu vurgular yalnızca restrained **amber/altın** ve mevcut **yeşil** tonlarıyla verilir.
- **Recommended Default — Adil Puan Hesabı**: Görev XP/puanları tamamlanan görevlerin toplam süresinden deterministik hesaplanır; işareti kaldırmak ilgili görev puanını geri alır. Odak oturumu, gün bitirme ve rozet bonusları ise tek seferlik anahtarlarla kaydedilir.
- **Recommended Default — Bulut Eşitleme**: Oyun durumu mevcut `localStorage` yapısında anında çalışır; bulut girişi aktifse mevcut Supabase `user_plan_state` tablosuyla otomatik eşitlenir (ek tablo zorunluluğu yok).

## 1. Overview & Core Concept

- **What It Does**: Her çalışma bloğunu bir "XP + puan + kombo" döngüsüne dönüştürür. Kullanıcı görevden tek tıkla odak sayacı başlatır, blok bitince tok ses ve yükselen kombo çarpanıyla ödüllendirilir, seviye atlar, rozet açar ve biriktirdiği puanları kendi belirlediği gerçek hayat ödüllerinde harcar.
- **Target Audience / Persona**: 26 günlük yoğun YKS kampına (126 saat / 82 blok) uymaya çalışan, özellikle okul/dershane sonrası masaya oturma direnci yaşayan öğrenci.
- **Key Value**: Soyut "126 saat kaldı" baskısını anlık, dokunsal ve ölçülebilir küçük zaferlere bölerek erteleme direncini düşürür.

## 2. User Experience & Visual Design

### Key User Flows

1. **Günlük Başlangıç & Seviye Görünümü**: `Program` sekmesinin üst özet kartında ince bir **seviye/rütbe çubuğu** (`Sev. X · Rütbe`, `XP / Sonraki Seviye`, aktif `Kombo x1.5`, harcanabilir `Puan` bakiyesi) tek bakışta görünür.
2. **Odak Sayacı ile Çalışma**: Her görev satırının sağındaki **oynat** ikonu (veya araç çubuğundaki `Odak` butonu) dikkat dağıtmayan koyu odak penceresini açar:
   - Hazır modlar: `25 dk`, `50 dk`, `Görev süresi`, `Kronometre`.
   - Büyük `IBM Plex Mono` geri sayım + ince SVG ilerleme halkası.
   - `Duraklat`, `Sıfırla`, `Erken bitir` ve **`Tamamla & +%50 bonus al`** aksiyonları.
3. **Anlık Kombo & Mikro Efekt**: Görev işaretlendiğinde:
   - Aktif kombo sayacı artar (`x1` → `x1.25` → `x1.5` → `x2.0`).
   - Web Audio API ile tok mekanik ses + komboya göre incelen kısa harmonik tını çalar (üst araç çubuğunda **Ses açık/kapalı** butonu).
   - Kutucuktan yukarı `+120 XP · +60 Puan · x1.5` mikro göstergesi süzülür ve etrafında 6–8 ince amber/yeşil kıvılcım 380 ms içinde sönümlenir.
4. **Gün Sonu Kutlaması & Bildirimler**:
   - Bir günün tüm blokları `%100` olduğunda sade bir **gün tamamlandı** özet kartı açılır: kazanılan toplam XP, puan, zirve kombo, seri günü ve `Sıradaki güne geç` butonu.
   - Seviye atlama veya rozet açılması ekranı kilitlemeyen alt-orta şerit bildirimle (`3.8s`) gösterilir.
5. **Yeni `Başarım` Sekmesi (Ödül Mağazası + Rozetler)**:
   - Üst çubuğa tek kelimelik `Başarım` sekmesi eklenir (`Program`, `Video Süreleri`, `Kaynaklar`, `Başarım`).
   - **Kendi Ödülünü Belirle & Aç**: Başlangıç için 4 düzenlenebilir örnek ödül (`30 dk oyun / video`, `1 bölüm dizi`, `Kahve / tatlı molası`, `Serbest akşam`), yeni ödül ekleme (`+ Ödül ekle`), puan yetince `Al` aksiyonu ve geri alınabilir harcama geçmişi.
   - **Rozetler & Özel Görevler**: 14 gerçek koşula bağlı YKS rozeti (örn. *İlk Kıvılcım*, *Limit Açılışı*, *İş ve Enerji Fatihi*, *Odak Çırağı*, *Kombo Ustası*, *Gece Kuşu 21:00+*, *Yılbaşı Kampı*, *8’li Analiz*, *Fizik 11 Tam*, *Kimya Dengesi*, *3/7/14 Gün Seri*, *26 Gün Efsanesi*). Kilitli kartlar eksik ilerlemeyi (`2 / 3`) gösterir.

### Visual Identity & Theme

- **Aesthetic Direction**: "Sade koyu çalışma konsolu + hassas oyun hissi" — sıfır neon karmaşası, sıfır çizgi film görünümü.
- **Color Palette & Mood**:
  - Mevcut zemin/yüzey/çizgi: `--bg: #0e1013`, `--surface: #15181d`, `--border: #252a33`, `--text: #eceef2`, `--done: #38a879`.
  - Yeni oyunsu vurgu (%10 bütçe içinde): `--gold: #eab308` (XP, seviye, puan bakiyesi), `--gold-soft: rgba(234,179,8,0.14)`, `--combo: #f59e0b` (aktif kombo), rozet kilitli tonu `--muted`.
- **Typography & Hierarchy**: Mevcut `Plus Jakarta Sans` (başlık/etiket) + `IBM Plex Mono` (`tabular-nums`: geri sayım, XP, puan, kombo, maliyetler) korunur. Büyük sayılar titremeden hizalanır.
- **Component Styling & Layout**: Tek seviye derinlik (hairline çerçeve), iç içe kutu yığını yok, statik metadata kapsülsüz sade metin (`·` ayraçlı). Tüm butonlar tek satır ve mobil dokunmatik hedefleri ≥ 40px.
- **Interactive Feedback & Motion**: Yalnızca `transform` ve `opacity` animasyonları (≤ 200 ms buton tepkisi, 380 ms mikro parçacık), `prefers-reduced-motion` uyumlu.

## 3. Key Product Decisions & Trade-Offs

- **Decision 1 — Sentetik Web Audio Ses Motoru**
  - *Chosen Approach*: Tarayıcı içi Web Audio API ile anlık üretilen tok vuruş, kombo tınısı, odak bitiş akoru ve ödül açma sesi.
  - *Why*: Sıfır harici dosya yükü, çevrimdışı PWA’da anında çalışır, gecikmesiz ve komboya göre dinamik perde değişimi sağlar.
  - *Alternatives Considered*: Harici MP3 dosyaları (yükleme gecikmesi ve çevrimdışı kırılma riski).
- **Decision 2 — Adil XP / Puan Ekonomisi**
  - *Chosen Approach*: Her 1 saatlik çalışma = `100 XP` ve `50 Puan` taban değer. Aktif kombo (`1.0x`–`2.0x`) ve odak oturumu bonusu (`+%50`) ekstra kazandırır. Görev işareti kaldırılırsa görev taban puanı geri çekilir; tek seferlik bonuslar tarih/rozet anahtarıyla korunur.
  - *Why*: Emeğin gerçek karşılığı korunur; rastgele tıklayarak puan şişirmek engellenir.
- **Decision 3 — Sade Koyu Temayı Koruma**
  - *Chosen Approach*: Mevcut `Program` akışını ve araç çubuğunu şişirmeden, ödül mağazası ile rozetleri yeni `Başarım` sekmesinde toplamak; `Program` ekranında yalnızca ince seviye çubuğu ve görev satırındaki oynat ikonunu göstermek.
  - *Why*: Kullanıcının sevdiği temiz görünümü ve odak hızını bozmadan derin oyunlaştırma sunar.

## 4. Technical Architecture & Data Strategy

```text
┌──────────────────────────────────────────────────────────────────────┐
│                         Tek Sayfa Uygulama                           │
│                                                                      │
│  ┌─────────────────────┐   ┌──────────────────────────────────────┐  │
│  │ Yerel Durum Katmanı │   │    Supabase Eşitleme (İsteğe Bağlı)  │  │
│  │  • task checks      │◄─►│  • task_progress (mevcut)            │  │
│  │  • plan overrides   │   │  • user_plan_state (mevcut JSON)     │  │
│  │  • game state       │   └──────────────────────────────────────┘  │
│  └──────────┬──────────┘                                             │
│             │                                                        │
│             ▼                                                        │
│  ┌─────────────────────┐   ┌──────────────────┐   ┌───────────────┐  │
│  │  Oyun Motoru        │   │  Ses & Mikro     │   │  Odak Sayacı  │  │
│  │  • XP & Seviye/Rütbe│──►│  Efekt Katmanı   │◄──│  • Pomodoro   │  │
│  │  • Kombo penceresi  │   │  • Web Audio API │   │  • Görev süresi│ │
│  │  • Rozet denetimi   │   │  • +XP / Kıvılcım│   │  • Kronometre │  │
│  └──────────┬──────────┘   └──────────────────┘   └───────────────┘  │
│             │                                                        │
│             ▼                                                        │
│  ┌────────────────────────────────────────────────────────────────┐  │
│  │                        Arayüz Görünümleri                      │  │
│  │  [Program] (+Seviye şeridi, Odak ikonu, Gün Sonu Kartı)        │  │
│  │  [Video Süreleri]   [Kaynaklar]   [Başarım] (Ödüller & Rozet) │  │
│  └────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

### Data Model & State

- **Kalıcı Oyun Durumu** (`yks_program_game_v1` + bulut JSON içinde opsiyonel senkronizasyon):
  - `soundEnabled`: boolean (varsayılan `true`)
  - `comboCount` / `comboLastTs`: ardışık tamamlama sayısı ve zaman damgası (60 dk aktif pencere; her 1 tamamlamada yükselir, en fazla `x2.0`)
  - `focusBonusIds`: odak oturumuyla tamamlanan görev ID’leri (`+%50` bonus bir kez yazılır)
  - `focusSessions`: toplam tamamlanan oturum sayısı ve dakika toplamı
  - `dayClearAwarded`: `%100` tamamlanma bonusu verilmiş tarih ISO listesi (`+150 XP / +80 Puan`)
  - `unlockedBadges`: `{ badgeId: timestamp }` (her rozet tek seferlik `+100..500 XP` ve puan verir)
  - `rewards`: `[{ id, title, cost, note, createdAt }]` (kullanıcının düzenleyebildiği ödül listesi)
  - `claimLog`: `[{ id, rewardTitle, cost, claimedAt }]` (harcama geçmişi ve geri alma için)
  - `nightTaskCompleted`: 21:00 sonrası tamamlanan görev bayrağı (*Gece Kuşu* rozeti)
- **Seviye Eğrisi**: `10` kademeli rütbe (`Başlangıç`, `Isınma`, `Düzenli`, `Odak Çırağı`, `Sistem Ustası`, `Ritim Avcısı`, `Kampçı`, `Deneme Fatihi`, `Son Düzlük`, `YKS Efsanesi`); tüm 126 saat + makul bonuslar son rütbeye rahatça ulaştırır.

### Interactive Component & State Mapping

- **Checkbox Tıklama**: İşaretleme → kombo güncelle → `+XP`/`+Puan` hesapla → tok ses & parçacık patlat → rozet & gün `%100` kontrolü → seviye atlandıysa bildirim, gün `%100` ise kutlama kartı göster → yerel + bulut kaydet.
- **Odak Penceresi**: Mod seçimi / özel dakika doğrulaması (`1–240 dk`) → `setInterval` geri sayım (arka planda sekme kalsa bile `Date.now()` hedefiyle sapmasız!) → duraklat/sıfırla → bitişte ses + `focusBonusIds` yazıp görevi otomatik tamamla.
- **Ödül Mağazası**: Form doğrulaması (`başlık boş değil`, `maliyet 10–5000 arası tam sayı`) → ekle / sil → `Al` butonunda bakiye kontrolü → `claimLog`’a ekle, ses çal, bakiyeyi güncelle; `Geri al` son harcamayı iade eder.
- **Sıfırla Akışı**: Mevcut iki adımlı inline sıfırlamada yalnızca görev işaretleri veya isteğe bağlı tüm oyun ilerlemesini temizleme seçeneği korunur; kullanıcının tanımladığı özel ödüller silinmez.
- **Hata / Boş Durumlar**: Web Audio tarayıcı tarafından engellenirse sessizce devam eder; ödül listesi boşaltılırsa net bir `"İlk ödülünü ekle"` mesajı ve form görünür; Supabase `user_plan_state` tablosu yoksa sessizce yerel depolamayla çalışır.
