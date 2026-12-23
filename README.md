# Kovuk

12 bölümlük, yandan kaydırmalı orman platform oyunu. Tek dosya (`index.html`), kütüphane yok, tarayıcıda oynanır.

**Oyna:** https://nurakinhakan.github.io/kovuk/

Kahraman bir meşe palamudu. Koşar, zıplar, düşmanlara ateş eder, gizli geçitleri ve altın yaprakları bulur, üç boss'la dövüşür. Ormanı ele geçiren Kök Kral'ı yenince oyun biter.

## Kontroller

| Eylem | Klavye | Kol | Dokunmatik |
|---|---|---|---|
| Yürü | Sol / Sağ ok, A / D | Sol çubuk, yön tuşları | Sol alttaki pad |
| Zıpla | ↑, W, Z | A | Büyük zıplama düğmesi |
| Eğil | ↓, S | Aşağı | Padin alt kısmı |
| Kapıdan gir | Kapının önünde ↓ | Aşağı | "Gir" düğmesi |
| Ateş | Boşluk | X, B, RT | Kırmızı düğme |
| Silah değiştir | F | Y, LB, RB | Üstteki silah düğmesi |
| Duraklat | P, Esc | Start | Üstteki duraklat düğmesi |
| Ses aç/kapa | M | | Duraklat menüsünde |

- Kol tarayıcıya ilk tuşa basınca tanıtılır. Bağlanınca "Kol bağlandı" yazar. Menülerde yön tuşları gezer, A seçer, Start duraklatmadan çıkarır.
- Çömelince tek karoluk dar geçitlerden geçilir. Meşe özü ile büyüyünce havada ikinci kez zıplanır.

## İçerik

- **12 bölüm**, haritada kıvrımlı bir yol üstünde. Her bölümde 3 altın yaprak saklı (toplam 36).
- **Boss'lar:** 4. bölüm Yaban Domuzu, 8. bölüm Gece Baykuşu, 12. bölüm Kök Kral.
- **Gizli çıkışlar (kestirme):** 3. bölümden 6.'ya, 7. bölümden 11.'ye. Haritada kesik altın yol olarak görünür.
- **3 zorluk:** Kolay (5 kalp), Normal (4), Zor (3 kalp, hızlı düşman, ara kontrol noktası yok).
- **Silahlar:** Sapan, Bumerang, Ateşböceği (dükkândan ve sandıklardan seviye atlar, en çok 3).
- **Geçici güçler:** Kabuk zırh, Meşe özü (büyütür), Rüzgâr hızı, Güneş gücü, Meyve mıknatısı.
- **Dükkân:** Kalp, silah seviyesi, Dev tohum (her bölüme büyük başla), Uzun güç, Meyve mıknatısı. Meyve ile alınır.

Bölümler: 1 Güneşli Açıklık, 2 Mantar Tepeleri, 3 Dere Boyu, 4 Yaban İni, 5 Ağaç Tepeleri, 6 Kristal Mağara, 7 Sisli Bataklık, 8 Baykuş Gecesi, 9 Sonbahar Fırtınası, 10 Dikenli Labirent, 11 Karlı Orman, 12 Kök Kral.

## Geliştirme notları

- Dosya: `index.html` (HTML + CSS + JS bir arada). Bölümler dosyanın başındaki `LV` dizisinde, küçük bir metin diliyle yazılı; dilin açıklaması hemen üstündeki yorumda.
- İlerleme `localStorage`'da, anahtar `kovuk1`. Her tarayıcı ve cihazın kaydı ayrı.
- Karakter boyu: `HS` (küçük 38), `HB` (büyük 51), `HC` (eğilmiş 22), `LG` (bacak boyu 4). Çizim `hero()` içinde. Boyları değiştirirsen 1 karoluk (32 px) ve 2 karoluk (64 px) geçitlere sığmayı kontrol et.
- Tuşlar `KM` tablosunda, kol `gp()` içinde, alttaki tuş şeridi `KEYS` dizisinden çıkar.
- Yayın: `main`'e push et, GitHub Pages kendiliğinden yeniden yayınlar (1-2 dk).
- Tarayıcı testi: başsız Chrome'u uzaktan hata ayıklama portuyla açıp sayfa fonksiyonlarını (`start`, `win`, `pause`, `K`, `S`) çağırarak denedim. Test betikleri repoda yok.
- İlk hâli claude.ai'da "Kovuk orman oyunu" artifact'i olarak yazıldı. Artifact ayrı bir kopya, repoyla otomatik eşitlenmez.

## Bilinen küçük kusurlar

- Haritada "Sıradaki" etiketi, üst satırdaki bölüm adına bazen biraz biniyor.
- Gerçek kolla ve gerçek telefonda denenmedi. Kol girişleri sahte bir gamepad nesnesiyle sınandı.
- Yazı tipi Google Fonts'tan geliyor, çevrimdışıyken yedek yazı tipine düşer.
