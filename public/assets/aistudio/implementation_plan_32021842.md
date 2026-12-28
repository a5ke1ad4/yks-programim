# YKS Çalışma Programı Uygulaması — Ultimate Klonlama & AI Program Rehberi

Bu plan, mevcut uygulamada tek bir satır bile değiştirmeden, başka YKS öğrencilerinin kendi yapay zeka araçlarına (ChatGPT, Claude, Gemini vb.) vererek bu uygulamanın birebir aynı kalitede çalışan sürümünü ve kendilerine özel ders programlarını sıfırdan üretebilmeleri için hazırlanacak tek parça Markdown rehberinin yapısını tanımlar.

## User Review & Critical Decisions

> [!IMPORTANT]
> Mevcut uygulama koduna kesinlikle dokunulmayacaktır. Rehber, paylaşılmaya hazır tek bir bağımsız Markdown dosyası olarak üretilecek ve hiçbir gerçek Supabase adresi veya anahtarı içermeyecektir.

- **Onaylanan Karar 1 — Format:** Tek parça Markdown rehber dosyası (uygulama koduna dokunulmaz).
- **Onaylanan Karar 2 — Prompt Kapsamı:** Sadece YKS öğrencilerine özel şablon (TYT/AYT ders düzeni, tek konu + ertesi gün soru bankası, deneme ve toplu analiz blokları, okul/dershane saat kısıtları).
- **Onaylanan Karar 3 — Bulut Eşitleme:** Çevrimdışı (`localStorage`) başlangıç ana akış olacak; çoklu cihaz için opsiyonel Supabase kurulum bölümü eklenecek.
- **Tasarım Standardı (Varsayılan):** Rehberin içindeki AI promptu, başka AI'ların jenerik/parlak "AI slop" arayüz üretmesini engelleyen kesin tasarım kurallarını (koyu arduvaz editoryal tema, `Plus Jakarta Sans` + `IBM Plex Mono`, tablo rakam hizalaması, sıfır gereksiz hap/parlama) doğrudan kural olarak dayatacaktır.

## 1. Overview & Core Concept

- **Ne İşe Yarar:** Bir YKS öğrencisinin rehberi kopyalayıp kendi AI'ına yapıştırmasıyla 2 adımlı bir üretim süreci başlatır: önce kendi seviyesine, okul/dershane saatlerine, izlediği kanallara ve tarih aralığına göre gerçekçi bir program çıkarır; ardından bu programı tek dosyalı, kurulumsuz, oyunlaştırılmış bir takip uygulamasına dönüştürür.
- **Hedef Kitle:** Kendi çalışma düzenine göre (Sayısal, EA, Sözel fark etmeksizin) taktiksel, dikkat dağıtmayan ama motive eden kişisel bir YKS takip aracı kurmak isteyen öğrenciler.
- **Temel Değer:** Mevcut uygulamanın tüm çalışan mekaniklerini (XP/Seviye, 60 dk kombo, odak sayacı, toplu indirimli ödül mağazası, 48 rozet mantığı, otomatik tarihli dönem etkinlikleri ve 26 günlük orantılı çalışma yükü final grafiği) sıfırdan tarif etmek yerine net, test edilmiş bir şartname olarak aktarır.

## 2. User Experience & Visual Design

### Rehberin Akış Yapısı

1. **Hızlı Başlangıç (3 Adım):** Öğrencinin rehberi AI'ına nasıl vereceğini, ne zaman onay verip ne zaman kod isteyeceğini anlatan 1 dakikalık özet.
2. **Aşama 1 — Kişisel YKS Programı Çıkarma Promptu:** Öğrencinin dolduracağı kısa bilgi formu (tarih aralığı, alan, okul/dershane günleri, günlük maks saat, hedef kanallar/kaynaklar, deneme günleri, bitmemiş konular) ve AI'ın uyması gereken planlama kuralları (ör. pazartesi hafif blok, ağır konu + ertesi gün soru bankası eşleşmesi, toplu deneme analizi, gerçekçi saat toplamları).
3. **Aşama 2 — Uygulama İnşa Promptu (Master Spec):** Tek dosyalı PWA uygulamasını ürettiren eksiksiz teknik & görsel talimat seti:
   - *Arayüz & Anti-Slop Tasarım Kuralları:* `#0e1013` koyu arduvaz zemin, `#15181d` yüzeyler, ölçülü altın (`#eab308`) ve tamamlandı yeşili (`#38a879`) vurgular; `Plus Jakarta Sans` + `IBM Plex Mono` (`tabular-nums`); köşe parlaması/gereksiz hap kutusu/yapay rol yapma dili yok.
   - *4 Sekmeli Yapı:* Program (takvim ısı haritası, filtre, arama, görev düzenleme/erteleme), Video Süreleri, Kaynaklar, Başarım (Mağaza + Rozetler).
   - *Oyunlaştırma & Matematik:* `1 saat = 100 XP / 50 puan`, 10 rütbeli seviye tablosu (`0`–`20.000 XP`), 60 dk pencereli kombo çarpanı (`x1.0`–`x2.0`), `Date.now()` tabanlı Odak Sayacı (`25 dk / 50 dk / Görev / Sayaç / Özel`), Web Audio API sentez ses efektleri ve tik mikro animasyonları.
   - *Ödül Mağazası (Dikkat Dağıtmayan Kurallar):* Kaydırma tuzağı olmayan net ödüller (ör. müzik, oyun/YouTube, anime bölümü, film), adet seçici (`1–8`), toplu alım indirimi (`2+: -%10`, `3+: -%15`, `4+: -%20`, `5+: -%25`), dönem indirimiyle birleşik maks `-%35` tavanı ve ödül versiyon göçü.
   - *Otomatik Tarihli Dönem Etkinlikleri & Rozetler:* Gerçek tarihe göre otomatik değişen tema paleti (ör. Yılbaşı çam-lacivert/kar, Kamp kobalt, Deneme gül-bordo, Karne bronz-altın), mini görevler, kalıcı rozetler + sadece o dönemde açılan sezonluk rozetler.
   - *N Günlük Büyük Final (Editoryal Yük Grafiği):* Sayfa altında kutusuz, üstten ince ilerleme çizgili, her günün gerçek saat yüküne göre yükselen etkileşimli sütun grafiği, hover canlı okuma satırı, güne tıklayıp atlama ve `%100` tamamlanınca `+2.500 XP / +1.250 puan` + özet kopyalama ekranı.
   - *Geri Alma & Tam Sıfırlama Güvenliği:* Tik kaldırınca ilgili gün bonusu, kombo, etkinlik görevi, rozet ve final bonusunun otomatik geri sarılması; "Her şeyi sıfırla" yapıldığında çalışan odak sayacı dahil tüm puanların sıfırlanıp kullanıcının özel ödülleri ve ses tercihinin korunması.
4. **Aşama 3 — Opsiyonel Supabase Çoklu Cihaz Eşitleme:** Ücretsiz proje açma, güvenli yer tutucularla (`<YOUR_SUPABASE_URL>`, `<YOUR_SUPABASE_ANON_KEY>`) istemci bağlantısı, hazır SQL tabloları (`task_progress` ve `user_plan_state`) ve RLS güvenlik kuralları.
5. **Test & Doğrulama Kontrol Listesi:** Öğrencinin AI çıktısını kabul etmeden önce 5 dakikada kontrol edeceği liste (sıfırlama testi, tik geri alma testi, mobil görünüm, saat toplamı doğrulaması, odak sayacı testi).

### İnce Görsel & Dil Tonu

- **Dil:** Akıcı, doğrudan, sade Türkçe; gereksiz İngilizce terim yığını yok.
- **Okunabilirlik:** Kopyalanacak promptların tamamı ayrı kod blokları içinde sunulur; öğrenci sadece `[...]` alanlarını doldurup tek tıkla kopyalayabilir.

## 3. Key Product Decisions & Trade-Offs

- **Karar 1 — İki Aşamalı Prompt (Önce Program, Sonra Kod):**
  - *Seçilen Yaklaşım:* Program üretimi ve uygulama kodlamasını iki ayrı copy-paste prompta bölmek.
  - *Neden:* Tek seferde hem pedagojik olarak sağlam YKS planı hem 5000+ satırlık hata-serbest arayüz isteyen AI'lar genellikle ikisinden birini yarım bırakır; iki aşamalı akış öğrencinin önce programını kontrol etmesini sağlar.
  - *Alternatif:* Tek dev prompt (token limiti ve kalite düşüşü nedeniyle elendi).
- **Karar 2 — Sıfır Gizli Bilgi & Gerçekçi Örnekler:**
  - *Seçilen Yaklaşım:* Mevcut uygulamanın Supabase adres/anahtarını kesinlikle rehbere koymamak, sadece SQL şeması ve yer tutucu değişkenler vermek.
  - *Neden:* Güvenlik ve başka kullanıcıların verilerinin izole kalması.
- **Karar 3 — Sayısal Rakamları Mevcut Uygulamadan Birebir Almak:**
  - *Seçilen Yaklaşım:* XP, seviye eşikleri, kombo süresi, indirim tavanı (`-%35`), final bonusu (`+2.500 XP / +1.250 puan`) ve renk tokenlarını birebir gerçek sistemden aktarmak.
  - *Neden:* "Bu uygulamanın aynısı" beklentisini tam karşılamak.

## 4. Technical Architecture & Data Strategy

```text
┌───────────────────────────┐     Doldurulmuş [alanlar]      ┌─────────────────────────────┐
│  YKS Öğrencisi            │ ──────────────────────────────► │  Kendi Yapay Zekası         │
│  (Ultimate Guide .md)     │                                 │  (ChatGPT/Claude/Gemini)    │
└───────────────────────────┘                                 └──────────────┬──────────────┘
                                                                             │
                              ┌──────────────────────────────────────────────┴───────────────────┐
                              ▼                                                                  ▼
             ┌──────────────────────────────────┐                              ┌──────────────────────────────────┐
             │  Aşama 1 Çıktısı                 │   Onaylanan Plan             │  Aşama 2 Çıktısı                 │
             │  Kişisel YKS Programı            │ ───────────────────────────► │  Tek Dosyalı PWA Uygulaması      │
             │  (Gün/Saat/Ders/345 Eşleşmesi)   │                              │  (Tasarım + Oyunlaştırma + Ses)  │
             └──────────────────────────────────┘                              └──────────────┬───────────────────┘
                                                                                              │
                                                               ┌──────────────────────────────┴────────────────┐
                                                               ▼                                               ▼
                                              ┌────────────────────────────────┐              ┌────────────────────────────────┐
                                              │  Varsayılan: Çevrimdışı        │              │  Opsiyonel: Supabase           │
                                              │  localStorage (Sıfır Kurulum)  │              │  Auth + RLS + Realtime Sync    │
                                              └────────────────────────────────┘              └────────────────────────────────┘
```

- **Üretilecek Tek Dosya:** Çalışma dizininde uygulamayı etkilemeyen tek bir Markdown rehberi (ör. `YKS_PROGRAMIM_ULTIMATE_GUIDE.md`).
- **Uygulama İçi Veri Sözleşmesi (Rehberde Belgelenecek):**
  - Görev tamamlama haritası, erteleme/düzenleme geçersiz kılmaları ve oyunlaştırma durumu (`localStorage` anahtarları).
  - Geri sarma motoru (`reconcile`) ve tam sıfırlama davranışı (özel ödüller + ses ayarı korunur).
  - Opsiyonel Supabase tabloları: `task_progress` (kullanıcı + görev tikleri) ve `user_plan_state` (`jsonb overrides` içinde erteleme/düzenleme + `__gameState`).
- **Öncelikli Kalite Kuralı:** Rehberde ayrıca "hızlı bakım promptları" (ör. "şunu değiştir", "yeni ders ekle", "programı yeniden dengele", "tema tarihlerini güncelle") bölümü de yer alacak ki öğrenciler uygulamayı sonradan kendi AI'larıyla kolayca güncelleyebilsin.
