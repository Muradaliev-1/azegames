---
tags: [az-oyunlari, giris]
guncelleme: 2026-11-26
---
# START HERE (Azerbaycan Oyunları uygulaması)

> **Claude için:** Uygulama işine başlarken önce bu dosyayı, sonra [[03 - Karar Günlüğü]]'nü ve [[06 - Oturum Günlüğü]]'nün son girişini oku. Tez işleri bu vault'ta değil, tez vault'unda (`C:\Users\murad\Projects\domino-research\docs\Domino-Tez\`) tutulur.

## Proje (tek cümle)
Domino, nərd, şahmat ve lotonun tek uygulamada oynandığı, arkadaş davetli, telefonda da çalışan bir "Azerbaycan oyunları" uygulaması. Domino tarafı tez projesinin motorunu ve sızıntısız botunu kullanır.

## Tezle ilişki (sınır)
- Tez reposu `Muradaliev-1/domino-research` tek başına kalır, uygulama ürün ayrıntısı oraya yazılmaz (tez vault'u D-42).
- **Motor çatallandı (A-11, 2026-11-29):** `backend/domino/` artık uygulamanın kendi motoru (kaynak: tez `f82f9c9`, `DOMINO_VERSION`). Motor değişikliği burada, testli ve mutantlı yapılır; tezden senkron yok, teze de geri yazılmaz.
- Motoru etkileyen kurallar (ör. 2 kişilik domino) tez `03 - Kurallar.md`'ye R-xx kimlikleriyle yazılır, motorda seçenek olur; 4 kişilik davranış bit bit aynı kalır (test + mutant).
- **Ürün öncelikli (A-10, 2026-11-29):** tezin ilk taslağı bitti; tez kodu ve sonuçlarına yine dokunulmaz, motor artık uygulamada (A-11).

## Çalışma ilkeleri
1. **Uydurma kural yok.** Her oyunun kuralı kullanıcıdan alınır ([[04 - Oyun Kuralları]]); belirsiz nokta açık soru olarak yazılır.
2. **Bot hile yapmaz.** Domino botu yalnız kendi gözlemini görür (tez ilkesi). "Eller açıkken" analizi ayrı ve etiketli ([[05 - Öğretici Analiz]]).
3. **Test olmadan "bitti" yok.** Gerçek test çıktısı raporlanır.
4. **Canlıya (Render/Vercel) ve GitHub'a push kullanıcı onayıyla.**
5. Her anlamlı değişiklikten hemen sonra bu vault güncellenir.

## Kimlikler
| Önek | Anlamı | Yer |
|---|---|---|
| A-xx | Uygulama kararı | [[03 - Karar Günlüğü]] |
| U-xx | Açık soru | [[03 - Karar Günlüğü]] (Açık sorular) |
| F-xx | Özellik | [[02 - Yol Haritası]] |
| K-<oyun>-xx | Oyun kuralı (dominonun motor kuralları tezde R-xx) | [[04 - Oyun Kuralları]] |

## Durum (2026-11-28)
- F-02 (oyun yaratma + arkadaş davet, A-07) **canlıda** (2026-11-29, backend `ee13654`, frontend `4deaacf`): masa kur (2/4 kişi), davet kodu + `?oda=` bağlantısı, koltuk seçimi, boş koltuğa bot, kopanın yerine bot; F-06'nın ekran yeri hazır (yalnız 101 2/4 açık). 2 kişilikte bazardan elle, tek tek çekiş (A-08) de canlıda (2026-11-29, backend `6761413`, frontend `9462fd3`). Açık: otomatik 4 kişilik odada bot devralma. **Yapay zekâ seviyeleri (A-12, 2026-11-29):** 4 kişilik özel masada ve otomatik odada (aynı seviye eşleşir, 2026-11-30) Kolay / Orta (tezin eğitilmiş DMC ajanı) / Zor / Usta (melez).
- F-01: 2 kişilik 101 motoru tez reposunda hazır (`Round2`/`Match2`); **canlıda** (2026-11-27, kullanıcı onayıyla: backend `c02e31a` Render, frontend `88668b0` Vercel; bota karşı, `?mode=2`, bot şimdilik `greedy`).
- Vault açıldı (iskelet). Uygulama kodu henüz yok; mevcut domino demosu ayrı repolarda canlıda:
  - backend `C:\Users\murad\Downloads\DominoAI\backend` → `Muradaliev-1/domino-ai-backend` → Render (FastAPI + WebSocket, bot `ismcts-rand@200`)
  - frontend `C:\Users\murad\Downloads\DominoAI\frontend` → `Muradaliev-1/domino-ai-frontend` → Vercel (TypeScript + Vite + DOM, PWA)
  - Bu iki repo ve Render/Vercel bağlantıları şimdilik olduğu gibi kalır; yeni yapıya taşınması ayrı karar (U-01).
- Domino ilk özellik sırası: [[02 - Yol Haritası]]. Domino'da iki oyun türü: 101 ve Telefon (365) (A-05).

- Repo: özel `Muradaliev-1/azegames` (A-02), kökü bu `docs/` klasörü, dal `main`.
- Domino sırası onaylı (A-03). 2 kişilik ana kurallar alındı: 7'şer taş + 14'lük bazar, yalnız zorunluyken çekme, ilk tur 1|1 → 2|2 → … → 6|6 → 0|0 (hiçbiri yoksa yeniden dağıtım), puanlama 4 kişilikle aynı.

## Sıradaki işler
0. **Büyük sıra [[07 - Ürün Yol Haritası]]'nda (A-09, A-10).** Ü0 kararları alındı (A-10, A-11; motor çatallandı). Geliştirici hesapları Ü4'te. Ü1 (ana menü, 3 dil, oda katmanı ayrı) canlıda (A-13, 2026-12-01), çeviriler gözden geçirildi. Ü2 sürüyor: otomatik odada bot devralma ve takımsız 101 (3 kişi, 4 kişi herkes kendine; F-08, A-14) yapıldı ve canlıda (2026-12-02); Telefon (F-07, A-15) yapıldı ve canlıda (2026-12-02); sıradaki kurallar ekranı, istatistik, ayarlar.
1. ~~2 kişilik kurallar (R-20..R-28) ve motor seçeneği~~ bitti (2026-11-27, tez `a0cd8b0`, 215 test, 11/11 mutant).
2. ~~Arka uca senkron + 2 kişilik oda (yerel)~~ bitti (2026-11-27). Canlıya alındı (2026-11-27). 2 kişilik güçlü bot yapılmayacak (A-06).
3. ~~Oyun yaratma + arkadaş davet (F-02)~~ bitti, canlıda (2026-11-29, A-07). Sonra F-03 Capacitor (A-03).
4. Telefon (365): kalan kural soruları ([[04 - Oyun Kuralları]]), motor uygulama reposunda (A-05).

## Vault haritası
- [[01 - Vizyon]] · [[02 - Yol Haritası]] · [[03 - Karar Günlüğü]]
- [[04 - Oyun Kuralları]] · [[05 - Öğretici Analiz]] · [[06 - Oturum Günlüğü]]
- [[07 - Ürün Yol Haritası]] (büyük resim: ilk sürüm yalnız domino, fazlar Ü0..Ü6)
