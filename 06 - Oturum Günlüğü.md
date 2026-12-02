---
tags: [az-oyunlari, gunluk]
---
# Oturum Günlüğü

Yeni oturum en üste eklenir.

## 2026-12-02 · Takımsız 101 (F-08, A-14)
- **Motor:** `RoundN`, `MatchN`, `deal_hands_n` (`domino/engine.py` sonuna; eski sınıflar aynı). Testler `tests/test_n_player.py` T-N1..T-N9 (dağıtım, tek-tek ve cüt-cüt çekiş ve son taş(lar), bitirme ve kapanma puanı, eşitlik havuzu, maç puanı ve 13 eşiği, açılış merdiveni ve yeniden dağıtım, rastgele 300 maçta değişmezler, kopya). Motor test grubu 136/136.
- **Uygulama:** `DemoGame(teams, draw)`, `DominoRoom` seçenekleri (`teams=0`, `draw=1`), `create=3`; durumda `teams`/`draw`, tur sonunda `counted` (oyuncu başına). Testler T-DM17 (3 kişi tek-tek ve cüt-cüt, 4 kişi takımsız tam maç; kayıtlar RoundN ile yeniden oynatılır, bağımsız MatchN ile skor aynı) ve T-DM17b (WebSocket özel masa). Demo testleri 30/30.
- **Mutasyon:** 102/102 yakalandı (ilk koşuda 101/102: "takımsızda seviye uygulanıyor" yaşadı; T-DM17b'ye seviyeli takımsız masa eklendi, mutant tek başına yeniden koşuldu: yakalandı) (F-08 motor 16, uygulama 13; değişen metne 4 kalıp uyarlandı; motor mutantları yalnız `--only nplayer` grubuyla koşar, mutasyon aracına 5. öğe olarak test grubu eklendi).
- **Ekran:** masa kurma 4 / 3 / 2 kişi, Takımlı / Takımsız, Tek-tek / Cüt-cüt; 3 kişide yan koltuklar; skor ve tur sonu oyuncu başına. vitest 32 (N-1..N-3), e2e 16/16 (mutasyon koşarken bir kez E-10 zaman aşımı; tek başına 3/3 ve yük yokken tam koşuda geçti) (yeni E-13 3 kişi tek-tek, E-14 4 kişi takımsız; E-9'da "Takımsız" artık açık). Yerel önizlemede telefonda 3 kişilik masa kurma, oyun ve tur sonu ekranına bakıldı.
- Canlıya alınmadı (onay gerekir).

## 2026-12-01 · Ü2 başladı: otomatik odada bot devralma
- Kullanıcı: "güzel baktım çevirilere, şimdi devam et" → U-14 kapandı, Ü2'ye geçildi.
- **Bot devralma (otomatik 4 kişilik oda):** önceden süre dolunca jeton siliniyordu ve kopan insanın sırası gelince oyun takılıyordu. Artık `roomhub._drop`/`expire_seat` başlamış her oyunda aynı yolu izler: kopan için süre tanınır, süre dolunca ya da bilerek çıkınca (`leave`) yerine bot oynar, jeton kalır, dönen koltuğunu geri alır; son insan çıkınca oda silinir. Bekleme odasından çıkan için eski davranış (koltuk tutulmaz).
- **Testler:** T-DM8 genişledi (süre dolunca bot, dönüşte koltuk geri, bilerek çıkınca kalan insan yeni turu botlarla bitirir, iki kayıt da yeniden oynatmada TAMAM, son çıkışta oda silinir). Backend demo testleri 28/28. Mutasyon 73/73 (yeni: "otomatik odada kopan oyuncu bot yerine düşürülüyor", "otomatik odada dönen koltuğunu bottan geri almıyor"; değişen metne 5 kalıp uyarlandı; ilk koşuda bir mutantın sözdizimi bozuktu, düzeltilip tek başına yeniden koşuldu: yakalandı; artık her mutant derlenerek kontrol ediliyor).
- **F-08 kural soruları cevaplandı** ([[04 - Oyun Kuralları]]): 3 kişide bazar masa ayarı (tek-tek / cüt-cüt), bazar puana girmez, takımsızda 101'e ilk ulaşan kazanır, kapanma ve R-19 yeniden başlama takımsızda da var.
- Canlıya alınmadı (onay gerekir).

## 2026-12-01 · Ü1 uygulama iskeleti (A-13)
- Kullanıcı: 2 kişilik oyun için ajan eğitimi gerekmez (07'ye yazıldı); "Evet, Ü1'e geç", "Do it here".
- **Dil:** `i18n.ts` (≈150 anahtar, az/tr/ru), `t()`, `errText()`; view/model'deki bütün Türkçe metinler buraya taşındı. Sunucuya kodlar eklendi: hata `reason` (seat_locked, seat_taken, not_host_seats, seat_occupied, not_host_start, no_draw, not_turn, illegal, invalid; no_room/started/full zaten vardı), `game_started.round_no/starter`, `game_over.round_no/points/pot_add/waiting13`. Tur sonu ayrıntı satırları ve bildirimler (çekiş, ayrıldı, döndü, tur başı) arayüz dilinde kurulur.
- **Ana menü:** oyun kartları + dil seçimi; domino menüsü = eski lobi + "← Oyunlar". Davetle gelen doğrudan domino menüsünde.
- **Oda katmanı:** `main.py` (674 satır) → `roomhub.py` (oyundan bağımsız) + `domino_session.py` (DominoRoom) + ince `main.py`. Testlerdeki `main.BOT_DELAY` vb. yeni modüllere (`main.domino_session.BOT_DELAY`, `main.roomhub.RECONNECT_GRACE`, `main.roomhub.ROOM_SEED`). Mutantlar yeni dosyalara taşındı (kalıplar aynı; 4'ü yeni metne uyarlandı).
- **Testler:** backend tam 155 geçti (yeni T-RH1..4 sahte oyunla oda katmanı, T-DM16 dil bağımsız alanlar). Mutasyon: 72/72 yakalandı (yeni 7 mutant: oda katmanı 3, Ü1 dil kodları 4). Frontend: tsc temiz, vitest 29 (dil sözlüğü üç dilde dolu ve yer tutucular aynı, hata kodu çevirisi, RU bildirimler), e2e 14/14 (E-8 kararsızlığı düzeltildi: bot oynayıp sıra bazara gelince panel açık olması doğru; 8/8 tekrar) (yeni E-12 ana menü + dil; testler `locale: tr-TR`, `openDomino` yardımcısı). Yerel önizlemede AZ ana menü/domino menüsü ve RU 2 kişilik oyun ekranı bakıldı.
- **Canlıya alındı** (kullanıcı: "Evet, canlıya al"; önce pano boş, `/rooms` bekleme yok). Push: backend 1cc6d33, frontend 6aa2a21, docs 62190c8. Canlı kontrol: dil seçimi silinmiş tarayıcıda AZ ana menü (Domino açık, Nərd/Şahmat/Loto "tezliklə" kapalı) → domino menüsü → 2 kişilik oyun, bildirim "Raund 1: … açır"; RU'ya geçip yenileyince oyuna geri döndü ("Вы", "Раунд 1", "Базар"), bir tur sonuna kadar oynandı (13 hamle, 6 çekiş), tur sonu ekranı RU ve "меньше 13, ждёт: 6" satırıyla doğru. Sunucu `game_started.round_no/starter` gönderiyor.
- Açık: AZ/RU çevirilerinin anadili konuşan biri tarafından gözden geçirilmesi (U-14).

## 2026-11-30 · Otomatik 4 kişilik odada seviye (A-12 ek)
- Kullanıcı: "önerdiğin sırayla gidelim"; sıra 1: "Oyna (4 kişi)" odasında seviye.
- Karar (Claude): seviyeye göre ayrı bekleme kuyruğu (aynı seviyeyi seçen iki kişi eşleşir). Kurucunun seviyesini dayatmak yerine bu seçildi: ikinci gelen istemediği seviyeye düşmez. Bedeli: oyuncu azken farklı seviye seçenler birbirini bulamaz; bekleme ekranında seviye yazılı.
- Backend: `waiting_room` → `waiting_rooms` (seviye → oda), `unwait`; otomatik oda `?level=`; `joined` mesajında `level`; `/rooms`'ta `waiting_levels`. Seviyesiz gelen varsayılan (zor) kuyruğuna girer, botu sunucu varsayılanı.
- Frontend: ana kartta "Yapay zekâ" seçimi (Oyna düğmesinin üstünde, masa kur ile aynı seçim, `localStorage`'da hatırlanır); bekleme ekranında "Yapay zekâ: Orta". Telefon yatayda kart uzadığı için ekranlar kaydırılabilir yapıldı (kart sığarsa ortada).
- **Testler:** backend uygulama 23 geçti (yeni T-DM15: farklı seviye eşleşmez, aynı eşleşir, vazgeçen kuyruktan düşer, kayıtta DMC). Mutasyon: **65/65 yakalandı** (3 yeni otomatik oda mutantı dahil). tsc temiz, vitest 26, e2e 13/13 (yeni E-11). İlk e2e koşusunda E-6 telefon yatay düştü (Oyna düğmesi ekran dışında), kaydırma düzeltmesiyle geçti.
- **Canlıda** (2026-12-01, kullanıcı onayıyla push: backend `0b0aaf8`, frontend `6635173`): iki sekmeyle denendi. A Orta seçip bekledi; B Usta seçince ayrı bekledi (`/rooms` `waiting_levels` = orta, usta), B vazgeçip Orta seçince A ile eşleşti. Oyun Orta botlarıyla başladı, tur 17 sn'de bitti. Seçim tarayıcıda hatırlandı. İki sekme de çıktı, bekleme kuyruğu boş.

## 2026-11-29 · Yapay zekâ seviyeleri (A-12)
- Kullanıcı sordu: eğitilmiş ajan uygulamada var mı? Yoktu (kodu çatallamayla geldi, ağırlıkları gelmemişti; canlı bot `ismcts-rand@200`, 2 kişide `greedy`). "Evet, ekle".
- Backend: `models/E-04r_l1.npz` (tezden kopya), `game.LEVELS` (kolay/orta/zor/usta), `level_bot`; özel masa `create=4&level=...`, lobi mesajında `level`; `requirements.txt`'e `numpy` (DMC ağı numpy ile çalışır). Frontend: "Masa kur"da "Yapay zekâ" seçimi (2 kişide kapalı), masa ekranında "Yapay zekâ: Orta".
- Hız (bu bilgisayar, 10 tur): kolay ~0, orta 0,50, zor 25,5, usta 63,4 ms/karar.
- **Testler:** backend uygulama testleri 22 geçti (yeni T-DM14 seviye eşlemesi + her seviye tam tur, T-DM14b WebSocket özel masa `level=orta` kayıtta DMC); tsc temiz, vitest 26, e2e 12/12 (E-9'a seviye seçimi eklendi). Mutasyon: **62/62 yakalandı** (4 yeni seviye mutantı dahil). Yerel önizlemede masa Orta ile kuruldu, üç bot koltukla oyun başladı. **Canlıda** (kullanıcı onayıyla push: backend `02b3715`, frontend `d0d4cd2`): Usta seviyeli masa açıldı, tur sonuna kadar oynandı; Render sunucusunda bot gecikmesi fark edilmedi.

## 2026-11-29 · Ürün yol haritası (A-09)
- Kullanıcı kararları: ilk sürüm yalnız domino; gezinme oyun önce (ana menü → oyunun kendi menüsü).
- Yeni not [[07 - Ürün Yol Haritası]]: Ü0 kararlar, Ü1 uygulama iskeleti (ana menü, oda katmanını oyundan ayırma), Ü2 domino içeriği, Ü3 hesap ve arkadaşlar, Ü4 yayına hazırlık, Ü5 ilk sürüm, Ü6+ sonraki oyunlar.
- Öneri (onay bekliyor): hesap ve arkadaş listesi uygulama geneli, kurallar/masa/bot/istatistik oyuna özel. Yeni açık sorular U-04..U-09.
- Kullanıcı cevapları (A-10): hesap var (uygulama geneli, öneri onaylandı); iOS + Android birlikte; olabildiğince çabuk; ilk sürümde domino tam (101 2/3/4 kişi, takımlı/takımsız, Telefon); 3 dil (AZ, TR, RU); ürün öncelikli (tezin ilk taslağı bitti, tez vault'una bakıldı). Kalan: U-10 giriş yöntemi, U-11 geliştirici hesapları, U-12 motorun sahibi.
- Kullanıcı cevapları (A-11): giriş telefonun alışılmış yoluyla (iOS Apple, Android Google); geliştirici hesapları yayın aşamasında; **motor uygulamaya çatallansın**.
- **Motor çatallandı:** son kopya tez `f82f9c9` (motorda `engine.py` `a0cd8b0`'dan beri aynı; değişen yalnız `agents.py`, `dmc.py`, `features.py`, `search.py`: E-08/E-09 ablation seçenekleri, varsayılanlar aynı). `tools/sync_domino.py` ve T-DM6 kalktı; tezin 11 motor test modülü `backend/tests/`'e kopyalandı (tez araçlarına bağlı 5 kayıt testi hariç). `tests/run.py` uygulama + motor: **147 geçti, 0 atlandı** (161 sn; tez klasörü artık gerekmiyor). Mutasyon aracı uygulama mutantlarını yalnız uygulama testleriyle, motor mutantını motor + uygulama testleriyle koşar. Tam mutasyon: **58/58 yakalandı** (R-12 mutantı artık motor testleriyle). Push edildi (backend `0ad3bcc`, kullanıcı onayıyla); canlı `/` `domino_version` f82f9c9 gösteriyor, bota karşı 2 kişilik oyunda bot açtı ve hamleme cevap verdi.

## 2026-11-29 · Bazardan elle çekiş (A-08)
- Kullanıcı isteği: 2 kişilikte bazar kendiliğinden çekilmesin; oynanacak taş yoksa önüne bazar paneli gelsin, kapalı taşlara dokunarak tek tek çeksin.
- **Arka uç:** `DemoGame.pending` (insanın bekleyen çekişi, bazar sırasıyla), `draw_one`, `must_draw`, `visible_hand`; durumda `must_draw`, el ve el sayısı bekleyen taşlar hariç, bazar sayısı onlar dahil; bekleyen varken hamle reddedilir. Yeni istemci mesajı `draw`, her dokunuşta `drew` (count 1) yayını. Devralmada bekleyeni bot tamamlar. Motor değişmedi.
- **Arayüz:** `.bazar` paneli (başlık, kalan sayı, kapalı taşlar); dokunulan taş kalkar, yeni taş o noktadan ele uçar; panel açıkken pas düğmesi ve ipucu yok; kendi çekişimde bildirim yok, rakibin çekişi toplanarak bildirilir.
- **Testler:** arka uç `tests/run.py` 20 geçti, 1 atlandı (yeni T-DM13; T-DM9, T-DM9b, T-DM9c ve yardımcılar elle çekişe uyarlandı); arayüz `vitest` 26 (yeni M-14), `tsc` temiz, uçtan uca 12/12 (E-8 artık bazar panelinden çeker, en az bir çekiş şart). Tarayıcıda telefon boyutunda elle denendi: panel açıldı, her dokunuş bir taş, ikili bitince oynanacak taş yoksa panel açık kaldı, taş gelince kapandı (6 taş, bazar 14 → 8).
- **Mutasyon:** 57/58 (çekiş için 9 yeni mutant, hepsi yakalandı; hayatta kalan yalnız "R-12 yok", çünkü T-DM6 tez klasörü olmadan atlanıyor, bilinen durum). Eski 3 kalıp yeni koda uyarlandı.
- **Canlıya alındı** (kullanıcı onayı, 2026-11-29): backend `6761413`, frontend `9462fd3`, vault `c09c1b7`. Canlıda telefon boyutunda 2 kişilik bot oyununda denendi: oynanacak taş kalmayınca bazar paneli açıldı (Bazar 12, pas düğmesi yok), her dokunuş bir taş getirdi (el 4 → 5 → 6 → 7 → 8, bazar 12 → 9), iki ikiliden sonra oynanacak taş gelince panel kapandı ve hamle açıldı.
- Panel arka planı opak yapıldı (kullanıcı isteği; tahta zinciri altından seçiliyordu): frontend `597cfbd`, `tsc` temiz, `vitest` 26, uçtan uca 12/12, yerelde telefon boyutunda görsel kontrol. Kullanıcı onayıyla canlıya alındı (2026-11-29); canlı CSS paketinde yeni arka plan doğrulandı.

## 2026-11-28 · F-02 oyun yaratma + arkadaş davet
- Tasarım kullanıcıyla netleşti (A-07): 4 kişide her koltuk arkadaş ya da bot; gelen koltuğunu kendisi seçer; kurucu "Başlat"a basar, boş koltuğa yapay zekâ; 60 sn kopanın yerine bot, dönen geri alır.
- **Arka uç** (`backend`, yerel, commit yok): `ws/{ad}?create=2|4` masa kurar (5 karakterli kod), `?code=KOD` katılır (önce partner koltuğu); lobi mesajı `lobby`; istemci mesajları `seat`, `bot` (yalnız kurucu, boş koltuk), `start` (yalnız kurucu), `leave`. Girilemeyince `error` + `fatal` + `reason` (`no_room`, `full`, `started`), bağlantı 4001 ile kapanır. `DemoGame(human_seats=...)`, `take_over`/`release`; durumda `seat_names`, `bot_seats`; kayıtta `human_seats` gerçek koltuklar, yeni `bot_takeover`. `same_player` koltuk bazlı (yalnız aynı takım). Otomatik eşleşme değişmedi.
- **Arayüz** (`frontend`, yerel, commit yok): lobide "Arkadaşlarla" bölümü: "Masa kur" (F-06 yeri: Oyun 101 / Telefon yakında; 4 kişi 2'ye 2 / 2 kişi; Takımlı / Takımsız yakında), kodla katıl; `?oda=KOD` bağlantısıyla gelende kod yazılı, Enter katılır; masa ekranı (kod, paylaş/kopyala, benden göreli koltuklar, takım rengi, kurucu: "Bota ver"/"Arkadaşa aç", Başlat, Masadan çık). Oyunda adlar ve botlar sunucudan; HUD ve tur sonu benim takımıma göre (B takımında oturan da "Biz" görür), rakip insan ise "Rakip" ya da adı.
- **Testler:** arka uç `tests/run.py` 19 geçti (yeni T-DM10, T-DM11, T-DM11b, T-DM12; T-DM7 koltuk bazına uyarlandı); arka uç mutasyonu 49 mutantta 47 (19 yeni F-02 mutantının hepsi yakalandı). Hayatta kalan: "R-12 yok" (bu koşuda T-DM6 atlandığı için) ve kalıbı iki kez eşleşen eski bir mutant (kalıp tekilleştirildi, elle koşuldu, T-DM8 yakalıyor). Arayüz `vitest` 25 geçti (M-11..M-13 yeni), `tsc` temiz, uçtan uca 12/12 (yeni E-9 4 kişilik davet akışı, E-10 yanlış kod + 2 kişilik iki insan).
- Tarayıcıda iki sekmeyle elle denendi: masa kur → davet bağlantısıyla gelen Enter ile katıldı → rakip koltuğa geçti → kurucu başlattı; iki ekranda koltuklar doğru, konsol hatası yok.
- **Açık:** T-DM6 eskiden beri kırık: tezde `agents.py`, `dmc.py`, `features.py`, `search.py` a0cd8b0'dan sonra değişti (E-08/E-09 ablation, `da12dcf`), `engine.py` aynı. Senkron (`tools/sync_domino.py`) demo botunun kopyasını günceller, kullanıcı kararı. Otomatik 4 kişilik odada kopan oyuncu hâlâ masayı bekletir (bot devralma yalnız özel masada).
- **Canlıya alındı (2026-11-29, kullanıcı onayıyla):** backend `ee13654` (Render), frontend `4deaacf` (Vercel). Önce testler yeniden: arka uç 19 geçti (T-DM6 atlandı), `vitest` 25, `tsc` temiz. `/rooms` boştu (`private_rooms` alanı yeni sürümü gösteriyor). Canlıda iki sekme: Murad masa MKR44'ü kurdu, Leyla `?oda=` bağlantısıyla katılıp rakip koltuğa (1) geçti, Murad başlattı; boş iki koltuğa yapay zekâ oturdu, iki ekranda adlar ve koltuklar doğru, HUD'da 'Rakip', konsol hatası yok. Sekmeler kapatıldı (masa 60 sn sonra kendiliğinden silinir).

## 2026-11-27 · Oturum 1 devamı
- F-01 motoru tez reposunda bitti: `Round2`/`Match2` (R-20..R-28), tez commit `a0cd8b0`; 215 test geçti, `--only 2p` 11/11, 4 kişilik iz bit bit aynı (T-2P0). Tam mutasyon (238) tezde koşuyor.
- **Yerelde 2 kişilik oyun (kullanıcı: "Evet, yerelde kur"):** motor arka uca senkronlandı (`DOMINO_VERSION` a0cd8b0). Arka uç: `ws/{ad}?mode=2` bekleme olmadan tek insan + bot odası açar; zorunlu çekişler `drew` mesajıyla yayınlanır (kim, kaç taş; taşlar gizli); durumda `num_players`, `boneyard_size`; 2 kişide pas yokluğu gösterilmez (R-28). Bot 2 kişide `greedy` (arama ajanları 4 kişilik gözlem varsayıyor; güç ölçülmedi). Kayıt ayrı dosyada (`records/demo2p.jsonl`), başlangıç bazarı ve çekişlerle, `Round2` ile yeniden oynatılabilir. Arayüz: lobide "Bota karşı (2 kişi)", yalnız karşı koltuk, HUD'da bazar sayısı, çekiş bildirimi, büyüyen el taşları üst üste binerek sığar.
- Testler: arka uç `tests/run.py` 16 geçti (T-DM9, T-DM9b, T-DM9c yeni); arka uç mutasyonu 30 mutant (7 yeni "2p"); arayüz `vitest` 22 geçti (M-8..M-10, G-3, G-4 yeni), `tsc` temiz, uçtan uca 9/9 (4 kişilik, değişmedi) + E-8 (2 kişilik, telefon boyu, 2 tur) geçti. Tarayıcıda elle de denendi (masaüstü ve telefon boyu): çekiş, tur sonu, sonraki tur son taşı koyanla başlıyor.
- Commit/push yok: `domino-ai-backend` ve `domino-ai-frontend` repolarına ve canlıya dokunulmadı (değişiklikler yerel çalışma ağacında). Canlıya almak kullanıcı onayı ister.
- Açık: 2 kişilik bot (arama ajanını 2 kişiye uyarlamak tez kodunda iş: belief/search 4 koltuk varsayıyor); 2 kişilik arkadaş odası (iki insan) F-02 ile.
- Takımsız 101 kapanma eşitliği (kullanıcı): puan kenarda bekler, sonraki turu kazanan alır; ikiye bölme kalktı; kenarda bekleyen = bütün ellerin toplamı (101 gibi) ([[04 - Oyun Kuralları]]). Motor henüz yok (F-08).
- **Canlıya alındı (kullanıcı: "Canlıya al"):** backend `228b0e8..c02e31a` (Render, `domino_version` a0cd8b0 doğrulandı), frontend `935a6c5..88668b0` (Vercel). Canlı duman testi: "Bota karşı (2 kişi)" ile tam tur, 0 hata, 5 çekiş, kapanmada bazarda 2 taş kaldı (R-22), 13 eşiği bekletti; 4 kişilik giriş çalışıyor. Yan etki: 4 kişilik giriş denemesinde bekleyen gerçek bir oyuncuyla eşleşildi ve hemen çıkıldı (o odada partner 60 sn "koptu" göründü). Ders: canlıda 4 kişilik duman testi bekleme odasını boşken (`/rooms` → `waiting: false`) yapılmalı.

## 2026-11-26 · Oturum 1 (kuruluş)
**Hedef:** Tezden ayrı çok oyunlu uygulama projesini kurmak, domino ilk özellik sırasını belirlemek.
**Yapılanlar**
- Vault açıldı: 00..06 notları (`.obsidian/` oluşturulmadı, kullanıcı kendisi açacak)
- Karar A-01 (tek uygulama, ayrı vault ve repo); tez vault'unda karşılığı D-42
- Domino ilk özellik sırası onaylandı: F-01 2 kişilik → F-02 davet → F-03 Capacitor (A-03, [[02 - Yol Haritası]])
- Özel repo `Muradaliev-1/azegames` kullanıcı tarafından açıldı, vault push edildi (A-02)
- 2 kişilik ana kurallar alındı, ilk tur başlangıcı dahil ([[04 - Oyun Kuralları]])
- Domino'ya Telefon (365) ve ayarlanabilir kurallar eklendi (A-05, F-06..F-08); Telefon motoru uygulama reposunda yazılacak; Telefon kurallarının bir kısmı alındı
**Testler:** Uygulama kodu yazılmadı.
- 2 kişilik kurallar tamamlandı, tezde R-20..R-28
**Açık:** U-01..U-03
