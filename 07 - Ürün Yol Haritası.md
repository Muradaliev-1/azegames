---
tags: [az-oyunlari, yol-haritasi, urun]
guncelleme: 2026-11-29
---
# Ürün Yol Haritası (büyük resim)

Bu not uygulamanın kullanıcıya açılmasına kadar olan büyük sırayı tutar. Dominonun özellik ayrıntısı (F-xx) [[02 - Yol Haritası]]'nda kalır; burada fazlar ve "bitti" tanımları var. Kararlar [[03 - Karar Günlüğü]]'nde (A-09).

## Kararlar (kullanıcı, 2026-11-29)
- **İlk sürüm yalnız domino.** Loto, nərd, şahmat sonraki sürümlerde eklenir.
- **Gezinme oyun önce:** ana menüde oyun seçilir, sonra o oyunun kendi menüsü açılır (hızlı oyun, bota karşı, masa kur, koda katıl, kurallar, oyuna özel ayarlar). "Önce arkadaşı davet et, sonra oyun seç" değil. Gerekçe: her oyunun menüsü ve kuralları kendi içinde kalır, ekranlar karmaşıklaşmaz.

## Ürün kararları (A-10, 2026-11-29)
- **Hesap var**, uygulama geneli. Giriş: iOS'ta Apple, Android'de Google ile (A-11).
- **iOS ve Android birlikte.** Geliştirici hesapları yayın aşamasında (Ü4) açılır (A-11).
- **Hedef: olabildiğince çabuk** (rakip yalnız domino yaptı).
- **Domino tam:** 101 (2, 3, 4 kişi; 4'te takımlı/takımsız) + Telefon (365). Kurallar büyük ölçüde alındı ([[04 - Oyun Kuralları]]); **motor uygulamaya çatallandı** (A-11), yeni kurallar burada yazılır.
- **Üç dil:** Azərbaycanca, Türkçe, Rusça.
- **Ürün öncelikli** (tezin ilk taslağı bitti).

## Neyin uygulama geneli, neyin oyuna özel olduğu (onaylandı, A-10)
| Uygulama geneli (bir kez) | Oyuna özel (her oyunun kendi menüsünde) |
|---|---|
| Hesap / profil (ad, avatar) | Kurallar ve masa ayarları (101 / Telefon, 2/4 kişi…) |
| **Arkadaş listesi** | Masa kurma, koda katılma, hızlı oyun |
| Davet bildirimi (davet hangi oyun ve masa olduğunu taşır) | Bot ve zorluk |
| Ayarlar (dil, ses, titreşim) | İstatistik ve sıralama (oyun başına) |
| Şikâyet / engelleme | Oyun ekranı ve öğretici analiz |

Neden arkadaşlık uygulama geneli: dominoda eklediğin arkadaşı nərd gelince yeniden eklemen gerekmez. Arkadaşına giden davet "Domino 101, 4 kişi, masa ABCDE" gibi oyunu ve masayı zaten içerir; arkadaş dokununca doğrudan o oyunun masasına düşer. Böylece senin istediğin "önce oyun seç" akışı bozulmaz: arkadaş listesi yalnız kimi çağıracağını tutar, oyunu sen menüden seçmiş olursun.

## Fazlar
### Ü0 · Kararlar (şimdi)
**Bitti (2026-11-29):** U-04..U-12 cevaplandı (A-10, A-11), motor çatallandı. Ü4'e kadar bekleyebilenler: U-02 ad, U-01 repo yapısı, geliştirici hesapları; U-13 (hesap birleştirme) Ü3'te.

### Ü1 · Uygulama iskeleti (domino içinde, çok oyuna hazır)
- Ana menü: oyun kartları (Domino açık; Nərd, Şahmat, Loto "yakında").
- Domino menüsü: bugünkü lobi buraya taşınır (hızlı oyun, bota karşı, masa kur, katıl, kurallar).
- **Üç dil altyapısı** (Azərbaycanca, Türkçe, Rusça): bütün metinler tek dil dosyasından; erken yapılırsa ucuz, sonra her ekranda tek tek aranır.
- Arka uçta oda katmanı oyundan ayrılır: oda, koltuk, davet kodu, yeniden bağlanma, bot devralma ortak; oyun yalnız "yeni oyun, oyuncuya durum, hamle uygula, bot hamlesi" arayüzünü sağlar. Domino bu arayüze ilk takılan oyun olur. İkinci oyun gelmeden yapılırsa ucuz, sonra yapılırsa oda/davet kodu yeniden yazılır.
**Bitti:** ana menü → domino menüsü → oyun akışı canlıda; oda katmanı domino koduna dokunmadan testli; mevcut testler ve uçtan uca testler geçer.
- **Durum (2026-12-01, A-13):** canlıda ve testli (ana menü, üç dil, `roomhub.py` + `domino_session.py`); canlı kontrol 06'da. Çeviriler kullanıcı tarafından gözden geçirildi (U-14 kapandı).

### Ü2 · Domino ilk sürüm içeriği
- ~~Otomatik 4 kişilik odada bot devralma~~ **yapıldı (2026-12-01):** özel masadaki gibi; kopan oyuncu süre dolunca ya da bilerek çıkınca yerine bot, dönen koltuğunu geri alır. (Tezle senkron kalktı, A-11.)
- **Yapay zekâ seviyeleri (A-12, yapıldı):** özel masada Kolay / Orta (tezin eğitilmiş ajanı) / Zor / Usta (melez). Otomatik 4 kişilik odada da seviye var (aynı seviye eşleşir, 2026-11-30). 2 kişide seviye ve 2 kişilik ajan eğitimi yapılmayacak (kullanıcı, 2026-12-01: "gerek yok"); 2 kişilik bot `greedy` kalır.
- **Domino tam (A-10):** 101'in 3 kişilik ve takımsız 4 kişilik modları (F-08) ve Telefon (365) (F-07): motor + test + mutant, masa kurma ekranında açılır. Her ayarda bot oynar (gücü ölçülmeden "güçlü" denmez).
  - **F-08 yapıldı ve canlıda (2026-12-02, A-14):** motor, oda, ekran, testler; canlı kontrol 06'da. Otomatik odada bot devralma da canlıda.
  - **F-07 Telefon yapıldı (2026-12-02, A-15):** motor, oda, çatallı tahta, masa kurma; testli ve canlıda (2026-12-02). Açık kural soruları kapandı (0|0 = 10, ek turda eşitse bir tur daha); telefon kuralı düzeltildi ve çiftleri birlikte atma eklendi (A-16, A-17, canlıda 2026-12-03). Sırada kurallar ekranı, istatistik, ayarlar.
- ~~Kurallar ekranı~~ **yapıldı (2026-12-04):** domino menüsünde 101 ve Telefon sekmeleri, üç dilde (06). ~~Temel istatistik~~ **yapıldı (2026-12-04):** oyun türüne göre biten ve kazanılan maç, bu cihazda (06). ~~Ayarlar~~ **yapıldı (2026-12-05):** ses ve titreşim (kullanıcının seçtiği kapsam, 06). Kalan: kapalı test.
**Bitti:** kapalı testte (5 ila 10 gerçek kullanıcı) bir hafta hatasız oynanır.

### Ü3 · Hesap ve arkadaşlar (uygulama geneli)
- Giriş: iOS'ta Apple, Android'de Google (A-11); misafir ve iki platformda aynı hesap U-13. Profil.
- Arkadaş ekleme (kod ya da bağlantıyla), arkadaş listesi, çevrimiçi durumu, oyuna davet.
- Veritabanı: **sunucu tarafı yapıldı (2026-12-06, A-18):** Neon Postgres / yerelde SQLite, misafir hesabı, arkadaş kodu, arkadaş ekle/listele/sil uçları, testli (06). **Ekran yapıldı (2026-12-07):** ana menüde profil ve arkadaşlar penceresi (06). **Canlıda, Neon'a bağlı (2026-12-07).** **Arkadaşı masaya çağırma ve çevrimiçi durum yapıldı (2026-12-07, A-19; canlıda 2026-12-08).** Kalan: Apple/Google girişi.
**Bitti:** iki telefonda iki hesap birbirini ekler, biri diğerini domino masasına davet eder, davet bildirimden açılır.

### Ü4 · Yayına hazırlık
- Telefon paketi (Capacitor, F-03): **iOS ve Android birlikte** (A-10). **Android ilk APK derlendi (2026-12-08, A-20):** Capacitor 9, hata ayıklama APK'sı; telefonda deneme kullanıcıda. Kalan: telefonda deneme ve düzeltmeler, davet bağlantısının uygulamayı açması, bildirimler, imzalı sürüm, iOS (U-03).
- Sunucu: ücretsiz Render gerçek kullanıcıyı kaldırmaz (uykuya geçer, bellek sınırlı); ücretli plan ve maliyet hesabı.
- Hata kaydı ve izleme; gizlilik politikası; şikâyet / engelleme; mağaza sayfası, ad (U-02), simge, ekran görüntüleri.
- Hukuk: KVKK ve Azerbaycan veri kuralları, reşit olmayan kullanıcılar (incelenmedi).
**Bitti:** mağazada kapalı test kanalında yayında.

### Ü5 · İlk sürüm: yalnız domino
Açık yayın, kullanıcı geri bildirimi, hata düzeltme.

### Ü6+ · Sonraki oyunlar (her biri aynı kalıp)
Sıra [[01 - Vizyon]]'daki gibi: loto ve nərd, sonra şahmat. Her oyun için: kurallar kullanıcıdan ([[04 - Oyun Kuralları]]) → motor + test + mutant → bot → oyunun menüsü → oda katmanına takma → kapalı test → yayın. Loto gerçek parasız; şahmatta motor lisansı (GPL) önce incelenir.

### Sonra
Sesli sohbet (A-04, yalnız arkadaş özel odaları), öğretici maç sonu analizi ([[05 - Öğretici Analiz]]).

## Hız için paralel yürüyebilecekler
Hedef "olabildiğince çabuk" olduğu için birbirine dokunmayan işler aynı anda yürüyebilir:
- Ü1 arayüz (ana menü, dil altyapısı) ile Ü2 motor işleri (3 kişilik, takımsız, Telefon) farklı dosyalarda.
- Ü4'ün kod dışı işleri (geliştirici hesapları, gizlilik politikası, mağaza metni, ad) kullanıcı tarafında şimdiden başlayabilir.

## Sıra neden böyle
- Ü1 önce, çünkü oda/davet katmanı şu an dominoya gömülü; ikinci oyun ya da hesap sistemi bunun üstüne kurulur.
- Ü3 yayından önce, çünkü "arkadaşınla oyna" uygulamanın ana vaadi; davet kodu tek başına ilk sürüm için yeterli sayılırsa Ü3 yayından sonraya kayabilir (U-04).
- Telefon paketi (Ü4) arayüz kararlı olunca; arayüz değişirken paketlemek tekrar iş çıkarır (A-03 gerekçesi).
