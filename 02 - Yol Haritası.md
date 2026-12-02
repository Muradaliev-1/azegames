---
tags: [az-oyunlari, yol-haritasi]
---
# Yol Haritası

Tez öncelikli; uygulama işleri tezi engellemez.

> Büyük resim (fazlar Ü0..Ü6, ilk sürüm yalnız domino): [[07 - Ürün Yol Haritası]]. Bu not dominonun özellik ayrıntısını tutar.

## Faz U0: Kuruluş
- [x] Uygulama vault'u (2026-11-26)
- [x] Uygulama GitHub reposu: özel `Muradaliev-1/azegames` (A-02, 2026-11-26)
- [ ] Mevcut demo repolarının (backend, frontend) yeni yapıdaki yeri (U-01)

## Faz U1: Domino (ilk özellikler, sıra)
Sıra kullanıcı tarafından onaylandı (2026-11-26, A-03).

| # | Özellik | Bağımlılık | Not |
|---|---|---|---|
| F-01 | **2 kişilik domino** | Kurallar (kullanıcıdan), tezde R-xx + motor seçeneği + test + mutant | **Motor bitti (2026-11-27, tez `a0cd8b0`); canlıda bota karşı oynanıyor** (2026-11-27; bot `greedy`). Güçlü 2 kişilik bot yapılmayacak (A-06). Kalan: iki insanlı oda (F-02). Bazardan elle, tek tek çekiş (A-08, 2026-11-29) |
| F-02 | **Oyun yaratma + arkadaş davet** | Backend oda modeli | **Bitti, canlıda (2026-11-29, A-07):** masa kur (2/4 kişi), 5 harfli kod + `?oda=` bağlantısı, koltuk seçimi, kurucu boş koltuğu bota verir ve başlatır, kopanın yerine bot. Backend `ee13654`, frontend `4deaacf` |
| F-03 | **Telefon uygulaması (Capacitor)** | Arayüz kararlı olmalı | Aynı TypeScript kodu (tez D-32); Android önce mi, iOS mu: U-03 |
| F-05 | **Sesli sohbet (sonra)** | F-02 odalar + davet | Yalnız arkadaş özel odalarında; WebRTC; ayrıntı A-04, [[01 - Vizyon]] |
| F-04 | Öğretici maç sonu analizi | Tezde analiz bölümü | [[05 - Öğretici Analiz]] |
| F-06 | **Kendi kurallarıyla masa kurma** | F-02 | Oyun türü, oyuncu sayısı, takımlı/takımsız, bazar çekimi, Telefon ayarları (A-05); F-02'nin "oyun yarat" ekranının parçası. **Ekran yeri hazır (2026-11-28):** "Masa kur" panelinde Oyun / Oyuncu / Takım seçimleri; açık olanlar 101, 4 kişi takımlı, 2 kişi; Telefon ve takımsız "yakında" (motor yok) |
| F-07 | **Telefon (365)** | Kurallar netleşmeli ([[04 - Oyun Kuralları]] açık sorular), ayrı motor | **Yapıldı** (2026-12-02, A-15): `domino/telefon.py`, çatallı tahta; bot `telefon-greedy` |
| F-08 | 101'in 3 kişilik / takımsız 4 kişilik modları | Kurallar (kullanıcıdan) | **Yapıldı** (2026-12-02, A-14): motor + masa kurma ekranı; bot `greedy` |

Gerekçe (öneri): F-01 motor kuralı gerektirir ve tezi en çok etkileyen iş, erken netleşmeli; F-02 hem 2 hem 4 kişilik odaları kapsar, bu yüzden F-01'in kural kararından sonra; F-03 en son, çünkü arayüz değişirken paketlemek tekrar iş çıkarır.

## Faz U2: Loto, nərd
- [ ] Loto kuralları (kullanıcıdan), gerçek parasız
- [ ] Nərd kuralları (kullanıcıdan), bot yaklaşımı

## Faz U3: Şahmat
- [ ] Motor ve lisans incelemesi (GPL)
