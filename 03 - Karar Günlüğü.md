---
tags: [az-oyunlari, karar]
---
# Karar Günlüğü

Yeni karar en üste eklenir. Biçim: ID · tarih · karar · gerekçe · geri alınabilir mi.

## A-20 · 2026-12-08 · Ü4 telefon paketi: önce Android, Capacitor 9, paket kimliği `az.azegames.domino`
- **Kullanıcı seçimi:** Ü4'e Android paketiyle başla (iOS Mac ve Apple hesabı ister, U-03 açık). Paket kimliği `az.azegames.domino` (Play'e ilk yüklemeden sonra değişmez; yüklemeden önce U-02 ile yeniden bakılabilir). Yalın kurulum: Android Studio yok; JDK 21 taşınabilir (`%LOCALAPPDATA%\DominoAI-tools`, mevcut Java 26'ya ve sistem ayarlarına dokunulmadı), Android komut satırı araçları ve SDK `%LOCALAPPDATA%\Android\Sdk`. SDK lisanslarını kullanıcı onayıyla Claude kabul etti (ücretsiz). Deneme kullanıcının kendi Android telefonunda, APK ile.
- **Uygulama (Claude):** Capacitor 9.1.1 (`frontend/android`, `capacitor.config.ts`); paket web derlemesini (`dist`) içerir, sunucu aynı (Render). Uygulamada paylaşılan davet bağlantısı web sitesine gider (`platform.ts`), servis çalışanı kapalı, güvenli alan payı Capacitor'un CSS değişkenlerinden. Simge ve açılış ekranı sitenin simgesinden (`scripts/android_icons.py`).
Geri alınabilir: evet (paket kimliği yalnız Play'e yüklenene kadar).

## A-19 · 2026-12-07 · Ü3 arkadaş ekleme hemen (U-15); arkadaşı masaya çağırma, çevrimiçi durum
- **Kullanıcı seçimi (U-15):** arkadaş kodu girilince iki taraf hemen arkadaş olur, istek/onay adımı yok. Gerekçe (Claude önerisi, kullanıcı kabul etti): kod yalnız bilerek paylaşılır, tahmini pratikte imkânsız (32^6 ≈ 1 milyar), istenmeyen kişi listeden iki yönlü çıkarılır. Kötüye kullanım görülürse onay adımı sonra eklenir (`friends` tablosuna durum sütunu).
- **Kod deneme sınırı:** aynı hesap 10 dakikada en çok 10 yanlış kod girebilir; sonra bir süre reddedilir (bellekte, sunucu yeniden başlayınca sıfırlanır).
- **Çevrimiçi durum:** uygulama açıkken hesap sunucuya ayrı bir canlı bağlantı açar. Yalnız arkadaşlar birbirinin çevrimiçi olup olmadığını görür; başka bilgi (hangi masada, ne oynuyor) gösterilmez.
- **Masaya çağırma:** özel masanın lobisinde çevrimiçi arkadaşa "Çağır" denir; arkadaşın ekranında "Katıl / Hayır" çıkar, Katıl masaya kodla girer. Yalnız masada oturan çağırabilir, yalnız arkadaşını, aynı kişiyi 15 sn'de bir kez. Çağrı yalnız ana menüdeyken gösterilir (masadaki ya da oyundaki kişi rahatsız edilmez).
Geri alınabilir: evet.

## A-18 · 2026-12-06 · Ü3 veritabanı: Neon Postgres; misafir hesabı ve arkadaş kodu
- **Kullanıcı seçimi:** hesap ve arkadaş kaydı Neon'da (ücretsiz Postgres, süresi dolmuyor). Render'ın ücretsiz veritabanı 30 günde siliniyor (Render değişiklik günlüğü), Supabase'in ücretsiz projeyi bir hafta kullanılmayınca durdurduğu bildiriliyor (ikincil kaynaklar, resmi sayfa doğrulanmadı). Neon'un bugünkü ücretsiz sınırları resmi sayfadan doğrulanmadı; hesap açılırken bakılmalı.
- **Uygulama (Claude):** `backend/store.py` düz SQL, iki veritabanında geçerli: canlıda `DATABASE_URL` (Neon), yerelde ve testte SQLite (`data/app.db`, git dışı). Ek kütüphane yalnız `psycopg` (yalnız Postgres adresinde yüklenir). Tablolar: `users` (ad, arkadaş kodu), `identities` (giriş yolu: şimdilik `guest`; Apple/Google aynı tabloya), `friends`.
- **Misafir hesabı:** sunucu gizli anahtar üretir, istemci saklar; veritabanında yalnız SHA-256 özeti. Başkasına yalnız ad ve 6 karakterli arkadaş kodu gösterilir.
- **Arkadaş ekleme:** kodla, iki yönlü (kodu paylaşmak onay sayılır). İstek/onay akışı açık soru U-15 (kapandı: A-19, hemen).
Geri alınabilir: evet (SQL düz; başka Postgres'e taşınır).

## A-17 · 2026-12-03 · Telefon: çiftleri birlikte atma
- Kural kullanıcıdan ([[04 - Oyun Kuralları]]): 2-4 çift, her biri ayrı uca, yalnız son uç toplamı 5'in katıysa, puan bir kez. Uygulama kararı (Claude): birlikte atma ayrı bir düğmeyle oynanır (sürükle-bırakta iki taşı birden taşımak zor ve tek taş hamlesiyle karışır); her geçerli grup bir düğme, üzerinde yazacağı puan.
- Test için istemciye `__domino.feed` (sunucu mesajını yalnız istemcide uygular) eklendi; oyun mantığı kullanmaz.
Geri alınabilir: evet.

## A-16 · 2026-12-03 · Telefon: iki yanı ilk kapanan çift; 0|0 = 10; lobide bağlantı bildirimi
- Kullanıcı canlı oyunda hatayı gösterdi: telefon masaya ilk gelen çift değil, **iki yanı ilk kapanan çift** ([[04 - Oyun Kuralları]]). Motor ve ekran düzeltildi (A-15'teki "masaya gelen ilk çift" yazımının yerine).
- Tek kalan 0|0 Telefon'da 10; ek tur sonrası eşitlikte bir tur daha; takımsız dominant yorumu: kullanıcı onayladı.
- Uyuyan sunucuda lobi sessiz kalmasın: bağlanırken bildirim ve kilitli düğme; sayfa açılınca sunucu uyandırılır (ücretsiz Render planı boşta uyur; kalıcı çözüm barındırma kararına bağlı).
Geri alınabilir: evet.

## A-15 · 2026-12-02 · Telefon (365) (F-07)
Kurallar kullanıcıdan ([[04 - Oyun Kuralları]], Telefon; açılış puanı, 365 anı ve iki taraf 365'i geçince ek tur 2026-12-02'de cevaplandı). Uygulama (Claude) kararları:
- **Motor:** ayrı dosya `domino/telefon.py` (101 motoruna dokunulmadı): `TelBoard` (ana sıra + çatal + U/D kolları, uç toplamı), `TelefonRound`, `TelefonMatch` (365 tur sonunda, ek tur, dominant, 35 nokaut, havuz), `TelefonGreedy` (en çok puanlı hamle; yalnız gözlemle). **Açık soru:** tek kalan 0|0 Telefon'da şimdilik 0 sayılır (`ZERO_ZERO_SINGLE_VALUE_TELEFON`, tek satır).
- **Ek tur sonrası eşitlik** (kuralda yok): motor bir tur daha oynatır (açık soru olarak 04'te).
- **Takımsız Telefon'da dominant:** kazananın rakiplerinden en yüksek puanlısı eşiğin altındaysa 2 (kuralda iki taraf anlatıldı; çok taraflı yorum Claude'un, 04'e not).
- **Masa:** yalnız özel masada; masa kurma ekranında Oyun: 101 / Telefon; Telefon'da 2/3/4 kişi, 4 kişide takımlı/takımsız, 2 ve 3 kişide tek-tek/cüt-cüt, 35 nokaut açık/kapalı, dominant eşiği 205/225/235/265. Seviye yok, bot `telefon-greedy` (gücü ölçülmedi).
- **Protokol:** durumda `game: "telefon"`, `arms`, `spinner`, `ends`, `round_points`; hamlede `side` (L/R/U/D); yayında `points`; maç skoru tur içinde canlı; tur sonunda `series` (genel skor).
- **Ekran:** çatallı dizilim: çatal ortada dik; sol/sağ kollar yatay yılan, yukarı kol yukarı gidip sağa, aşağı kol aşağı gidip sola döner (kollar birbirinin alanına girmez; sığmazsa masa küçülür). Puan yazan oynayış bildirilir ("+15 yazdı"). Kayıt `records/demotel.jsonl` ("tel" biçimi).
Geri alınabilir: evet.

## A-14 · 2026-12-02 · Takımsız 101 (F-08): 3 kişi ve 4 kişi herkes kendine
Kurallar kullanıcıdan ([[04 - Oyun Kuralları]], son sorular 2026-12-01). Uygulama (Claude) kararları:
- **Motor:** `domino/engine.py`'ye ayrı sınıflar `RoundN` / `MatchN` / `deal_hands_n` (4 ve 2 kişilik sınıflara dokunulmadı). Çekiş masa ayarı (`draw` 1 ya da 2, son `draw` taş çekilmez); kapanma = n art arda pas; bitirene bütün rakiplerin eli; kapanmada en düşük el, en düşük eşitse bütün eller herkesin bekleyenine; açılış çift merdiveni, çift yoksa yeniden dağıtım.
- **Masa:** yalnız özel masada (masa kurma ekranı): 4 / 3 / 2 kişi; 4 kişide Takımlı / Takımsız; 3 kişide Tek-tek / Cüt-cüt. Otomatik eşleşme değişmedi (4 kişilik takımlı ve 2 kişilik).
- **Bot:** takımsızda `greedy` (2 kişilik gibi), **seviye yok**: DMC ağı ve arama 4 kişilik takımlı gözlemle eğitildi/ölçüldü. Gücü ölçülmedi, "güçlü" denmez.
- **Ekran:** 3 kişide sıradaki oyuncu solda, sonraki sağda, üst koltuk boş (oyun sırası 4 kişilikteki gibi). Takımsızda partner yok: yalnız ben "kendi" rengindeyim. Skor çubuğunda sağda en yüksek puanlı rakip; tur sonunda her oyuncunun satırı. Birden çok yapay zekâ koltuk numarasıyla ayrılır ("Yapay zekâ 2").
- **Kayıt:** takımsız turlar ayrı dosyaya (`records/demonp.jsonl`), "np" biçiminde (oyuncu sayısı, çekiş modu, başlangıç bazarı, çekişler); `RoundN` ile yeniden oynatılır.
- Yeni metinler (3 dilde, Claude çevirisi): "3 kişi", "Takımsız", "Bazardan çekiş", "Tek-tek", "Cüt-cüt" ve iki açıklama satırı.
Geri alınabilir: evet.

## A-13 · 2026-12-01 · Ü1 uygulama iskeleti: ana menü, üç dil, oda katmanı ayrı
Kullanıcı: "Evet, Ü1'e geç". Uygulama (Claude) kararları:
- **Ana menü:** "Oyunlar" kartları (Domino açık; Nərd, Şahmat, Loto "yakında"), dil seçimi (AZ / TR / RU). Domino kartı bugünkü lobiyi açar ("← Oyunlar" ile geri). Davet bağlantısıyla gelen doğrudan domino menüsüne düşer. Menü seçimi sekmede hatırlanır (yenilemede kaybolmaz).
- **Dil:** bütün metinler tek dosyada (`frontend/src/i18n.ts`). Dil: kullanıcının seçimi, yoksa tarayıcı dili (az/tr/ru), hiçbiri değilse **Azərbaycanca** (hedef pazar). Dil değişince sayfa yenilenir (masa jetonu sekmede kalır, oyuna geri dönülür). Sunucu metin değil kod gönderir (hatada `reason`, tur başında `round_no`/`starter`, tur sonunda `points`/`pot_add`/`waiting13`); eski metin alanları geriye uyum için duruyor. **AZ ve RU metinleri Claude çevirisi:** yayından önce anadili konuşan biri gözden geçirmeli (U-14).
- **Oda katmanı:** `backend/roomhub.py` oyundan bağımsız (oda, koltuk, davet kodu, eşleşme kuyruğu, yeniden bağlanma, bot devralma); hiçbir oyunu içe aktarmaz (test T-RH1). Oyun `Room` alt sınıfı olarak takılır ve kancaları sağlar: `start_game`, `game_state_message`, `handle_game_message`, `resync`, `bot_takes_seat`, `seat_taken_over`/`release_seat`, `queue_key`/`lobby_extra`/`join_extra`. Domino: `backend/domino_session.py` (`DominoRoom`). `main.py` yalnız FastAPI uçları ve takma. Katman dominosuz sahte oyunla test edilir (`tests/test_roomhub.py`).
- Kurallar ekranı Ü2'de (yol haritasında orada).
Geri alınabilir: evet.

## A-12 · 2026-11-29 · Yapay zekâ seviyeleri; tezin eğitilmiş ajanı uygulamada
Kullanıcı: "Evet, ekle" (eğitilmiş ajan insanlara karşı oynasın). Uygulama (Claude): özel masa (4 kişi) kurulurken seviye seçilir, varsayılan Zor (bugünkü bot):
- **Kolay** `greedy` (oynayabildiği en büyük taş)
- **Orta** `dmc:models/E-04r_l1.npz`: tezin Faz 5 eğitilmiş ajanı (DMC, ağırlıklar tez `results/models/E-04r_l1.npz`'den kopya), ~0,5 ms/karar
- **Zor** `ismcts-rand@200` (değişmedi, otomatik 4 kişilik oda da bunu kullanır), ~25 ms/karar
- **Usta** `hyb-rand@200:c=1.0:lam=0.5` + aynı ağ: tezin E-06 melezi, ~63 ms/karar (bu bilgisayarda; Render'da daha yavaş olabilir)
Tezdeki ölçümler (tez 07, 4 kişilik L2 maç kazanma, `ismcts-rand@200:c=1.0`'a karşı): DMC E-04r_l1 %47,7 (yani Orta ile Zor güçte yakın, Orta'nın asıl farkı hız), melez aynı iterasyonda %55,3. Uygulamadaki Zor'da `c` varsayılan, tezin c = 1,0 ayarı değil: Zor'un tam gücü ölçülmedi. 2 kişide seviye yok (bot `greedy`): ağ ve arama 4 kişilik oyunla eğitildi/ölçüldü. Otomatik "Oyna (4 kişi)" odası şimdilik Zor (2026-11-30 ek: otomatik odada da seviye seçilir; aynı seviyeyi seçen iki kişi eşleşir, farklı seviye ayrı bekler. Seçim tarayıcıda hatırlanır).
Geri alınabilir: evet.

## A-11 · 2026-11-29 · Giriş telefonun kendi hesabıyla; geliştirici hesapları yayında; motor uygulamaya çatallandı
Kullanıcı cevapları (2026-11-29, U-10..U-12):
1. **Giriş:** telefon numarasıyla değil; uygulamalarda alışılmış yol: iOS'ta Apple ile giriş, Android'de Google ile giriş. Ayrıntı (misafir, iki platformda aynı hesap) Ü3'te, U-13.
2. **Geliştirici hesapları** (Apple, Google Play) şimdi yok; uygulama bitince, yayın aşamasında (Ü4) açılır. O zamana kadar web ve yerel testle ilerlenir.
3. **Motor çatallandı:** tezin bitmesini beklemeden ve teze dokunmadan uygulama kendi motorunu tutar. Uygulama (Claude, 2026-11-29): son kez tez `f82f9c9`'den kopyalandı (`DOMINO_VERSION` artık "çatallanma kaynağı"), `tools/sync_domino.py` ve T-DM6 (kaynakla birebir) kaldırıldı; tezin motor testleri (`test_round`, `test_match`, `test_invariants`, `test_belief`, `test_info`, `test_record`, `test_agents`, `test_oracle`, `test_search`, `test_weighted`, `test_two_player`) `backend/tests/`'e kopyalandı (tez araçlarına bağlı 5 kayıt testi hariç), `tests/run.py` artık uygulama + motor testlerini koşar (`--only demo|engine`). Bundan sonra motor değişikliği uygulama reposunda, testli ve mutantlı yapılır; tez reposu kendi işini ayrı yürütür, iki taraf birbirini beklemez.
Geri alınabilir: evet (tezden yeniden kopyalanabilir).

## A-10 · 2026-11-29 · Ürün kararları: hesap, iOS + Android, en kısa süre, domino tam, 3 dil, ürün öncelikli
Kullanıcı cevapları (2026-11-29, U-04..U-09):
1. **Hesap olacak**, uygulama geneli (hesap, profil, arkadaş listesi tek; sonraki oyunlarda kolaylık). Kurallar, masa, bot, istatistik oyuna özel. Giriş yöntemi: U-10.
2. **iOS ve Android birlikte** yayınlanır (U-03, U-05 kapandı). Hesaplar ve derleme: U-11.
3. **Hedef: olabildiğince çabuk.** Gerekçe: aynı fikri başkası yalnız domino olarak yaptı, hızlı geçmek gerek.
4. **İlk sürümde domino tam:** 101 (2, 3, 4 kişi; 4'te takımlı ve takımsız) ve Telefon (365); masayı kuran seçer (A-05). Motorun sahibi: U-12.
5. **Üç dil:** Azərbaycanca, Türkçe, Rusça.
6. **Ürün öncelikli:** tezin bütün bölümlerinin ilk taslağı bitti (tez vault'u, 2026-11-29); kalan tez işi kullanıcı okuması ve küçük düzeltmeler. "Tez öncelikli" ilkesi kalktı; tez kodu ve sonuçlarına yine dokunulmaz.
Geri alınabilir: evet.

## A-09 · 2026-11-29 · İlk sürüm yalnız domino; gezinme oyun önce
Kullanıcı kararları (2026-11-29): (1) İlk sürüm yalnız dominoyla yayınlanır; loto, nərd, şahmat sonra. (2) Ana menüde önce oyun seçilir, sonra oyunun kendi menüsü (masa kur, katıl, kurallar, ayarlar) açılır; "önce arkadaş davet, sonra oyun seç" değil, her oyunun menüsü ve kuralları kendi içinde kalsın. Büyük sıra [[07 - Ürün Yol Haritası]]'nda (Ü0..Ü6). Arkadaş listesinin uygulama geneli olması öneri, onay bekliyor (U-04). Geri alınabilir: evet.

## A-08 · 2026-11-29 · 2 kişilikte bazardan elle, tek tek çekiş
Kullanıcı isteği (2026-11-29): bazardan çekiş kendiliğinden olunca garip ve şüpheli görünüyor; oynanacak taşı olmayanın önüne bazar açılsın, oyuncu kapalı taşlara dokunarak tek tek çeksin.
Uygulama (Claude): kural değişmedi (R-21/R-22, 2'şer çekiş, son 2 taş çekilmez); motor (tez kodu) değişmedi. Motor zorunlu çekişi yine kendisi yapar; sunucu insanın çektiği taşları bazar sırasıyla bekletir, oyuncu her dokunuşta birini eline alır. O sırada hamle yok; rakip yalnız el sayısının adım adım arttığını görür. İkili tamamlanmadan panel kapanmaz (ilk taş oynanabilir olsa da ikincisi alınır, kurala uygun). Dürüst not: dokunulan kapalı taş ile gelen taş aynı değildir; gelen, karıştırılmış bazarın sıradaki taşıdır. Kapalı taşların hepsi eşit olasılıklı olduğu için olasılık açısından fark yok, kayıt ve yeniden oynatma da birebir kalır. Bot ve devralınan koltuk eskisi gibi kendiliğinden çeker. Geri alınabilir: evet.

## A-07 · 2026-11-28 · Özel masa (F-02): her koltuk serbest, gelen koltuğunu seçer, kurucu başlatır, kopanın yerine bot
Kullanıcı kararları (2026-11-28, dört soru): (1) 4 kişilik özel masada her koltuk arkadaş ya da bot olabilir: 4 insan 2'ye 2, insan+bot vs insan+bot, insanlar rakip de olabilir. (2) Davetle gelen boş koltuklardan birini kendisi seçer (takımını seçer), başlamadan değiştirebilir; ilk girişte önce partner koltuğuna oturtulur. (3) Oyunu masayı kuran "Başlat" ile başlatır; o an boş kalan koltuklara yapay zekâ oturur. Kurucu boş bir koltuğu önceden bota da verebilir. (4) Oyun sırasında bağlantısı 60 sn'den uzun kopanın koltuğunu bot oynar (yalnız o koltuğun kendi gözlemiyle); jetonla dönen koltuğunu geri alır. "Masadan çık" ile bilerek çıkanın yerine bot hemen geçer.
Uygulama kararları (Claude, kullanıcı itiraz etmedi): davet kodu 5 karakter (karışan I, L, O, 0, 1 yok), bağlantı `?oda=KOD`; masa kurma ekranında F-06'nın yeri var ama yalnız motorda olan modlar açık (101; 4 kişi takımlı ya da 2 kişi); Telefon ve takımsız "yakında". Otomatik eşleşme (4 kişilik bekleme odası, "Bota karşı (2 kişi)") değişmedi; bot devralma yalnız özel masada (otomatik odada eski davranış). Aynı ad bayrağı (`team_full_info`, tez D-27) artık koltuk bazlı: yalnız aynı takımın iki koltuğunda aynı ad. Kayıtta `human_seats` gerçek insan koltukları, yeni `bot_takeover` alanı o turda botun oynadığı insan koltukları. Geri alınabilir: evet.

## A-06 · 2026-11-27 · 2 kişilik 101 için güçlü bot yapılmaz
Kullanıcı kararı. Gerekçe (kullanıcının oyun deneyimi, ölçülmedi): 2 kişilikte bazar büyük (14 taş), sonuç çoğunlukla gelen ele bağlı, beceri payı az; güçlü arama botuna yatırım değmez. 2 kişilikte bot `greedy` kalır. Not: "2 kişilik çoğunlukla şans" bir ölçüm değil; istenirse bot farkı (ör. greedy vs rastgele vs arama) sonra ölçülebilir. Geri alınabilir: evet.

## A-05 · 2026-11-26 · Domino'da iki oyun türü (101, Telefon) ve masayı kuranın seçtiği kurallar
Kullanıcı isteği: oyun yaratan kişi kuralları kendisi belirler (oyun türü, 2/3/4 oyuncu, takımlı/takımsız, bazar tek-tek / cüt-cüt, Telefon'da dominant eşiği ve 35 nokaut). Telefon (365) yeni oyun türü olarak eklenir (F-07); kuralları [[04 - Oyun Kuralları]]. Kaynak: kullanıcının bilgisi; rakip uygulamanın (Yerli Domino) mağaza ekran görüntüleri yalnız hangi ayarların toplulukta yaygın olduğunu gösteren işaret olarak kullanıldı, tasarım ve metinleri kopyalanmaz. **Motor yeri (kullanıcı, önerilen):** Telefon motoru ve 101'in 3 kişilik / takımsız 4 kişilik modları **uygulama reposunda** yazılır; tez reposu yalnız 4 ve 2 kişilik 101 ile odaklı kalır. Geri alınabilir: evet.

## A-04 · 2026-11-26 · Sesli sohbet sonraya; açılırsa yalnız arkadaş özel odalarında
Kullanıcı fikri ve kararı (başka oturum üzerinden iletildi). Gerekçe: rastgele/sıralamalı maçta partnere el bilgisi sızdırmak haksızlık. Ses kaydedilmez; ses açık oyunlar kayıtta işaretlenir ve tez için temiz insan verisi sayılmaz. Ön koşul F-02. Ayrıntı [[01 - Vizyon]]. Geri alınabilir: evet.

## A-03 · 2026-11-26 · Domino ilk özellik sırası: F-01 2 kişilik → F-02 oyun yaratma + davet → F-03 Capacitor
Kullanıcı onayı (önerilen sıra). Gerekçe: F-01 motor kuralı gerektirir, tezi etkileyen tek iş, erken netleşmeli; F-02 hem 2 hem 4 kişilik odaları kapsar; F-03 arayüz oturunca. 2 kişilik kurallar kısmen alındı ([[04 - Oyun Kuralları]]): 7'şer taş + 14'lük bazar, yalnız zorunluyken çekme, puanlama 4 kişilikle aynı; ilk tur 1|1, yoksa 2|2 … 6|6, yoksa 0|0 sahibi başlar, hiçbiri yoksa yeniden dağıtım. Geri alınabilir: evet.

## A-02 · 2026-11-26 · Uygulama reposu: özel `Muradaliev-1/azegames`
Kullanıcı onayı (özel); önerilen ad `azerbaycan-oyunlari` idi, kullanıcı repoyu `azegames` adıyla kendisi açtı. Şimdilik yalnız bu vault'u (`docs/`) içerir; repo kökü `C:\Users\murad\Downloads\DominoAI\docs\`. Backend/frontend kodunun buraya taşınması U-01. Geri alınabilir: evet.

## A-01 · 2026-11-26 · Tek çok oyunlu uygulama, tezden ayrı proje ve ayrı vault
Kullanıcı kararları (2026-11-26): (1) Tek uygulama; içinden domino, nərd, şahmat ve loto oynanır. (2) Uygulama notları tez vault'undan ayrı bir Obsidian vault'unda: `C:\Users\murad\Downloads\DominoAI\docs\`. (3) Tez reposu `Muradaliev-1/domino-research` tek başına kalır, uygulama ayrı. Tez tarafında karşılığı: tez vault'u D-42 (tez D-34'teki demo rolü bu projeye dönüştü). Tez yalnız domino motoru, insan verisi ve olası öğretici analiz bölümüyle ilgilenir. Mevcut `domino-ai-backend` / `domino-ai-frontend` repoları ve Render/Vercel bağlantıları şimdilik değişmez (U-01). Geri alınabilir: evet.

## Açık sorular
- **U-01** Mevcut demo repoları (backend, frontend) yeni uygulama reposuna taşınacak mı (tek repo / ayrı repolar), Render/Vercel bağlantıları ne olacak? Şimdilik dokunulmuyor.
- **U-02** Uygulama adı (mağaza adı) ne olacak?
- **U-03** Capacitor paketinde önce Android mi, iOS mu? (iOS için Apple geliştirici hesabı ve Mac gerekir; doğrulanacak.)
- ~~U-04, U-05, U-06, U-07, U-08, U-09~~ cevaplandı (A-10, 2026-11-29).
- ~~U-10, U-11, U-12~~ cevaplandı (A-11, 2026-11-29).
- **U-13** Aynı kişi iPhone'da Apple, Android'de Google ile girerse iki ayrı hesap olur. Hesap birleştirme (ikisini bağlama) ilk sürümde gerekli mi? Ü3'te karar.
- ~~**U-15** Arkadaş ekleme hemen mi, onaylı mı?~~ **Kapandı (2026-12-07, A-19):** hemen; onay adımı gerekirse sonra.
- ~~**U-14** Azərbaycanca ve Rusça arayüz metinleri Claude çevirisi; kim gözden geçirecek?~~ **Kapandı (2026-12-01):** kullanıcı çevirilere baktı, uygun ("güzel baktım çevirilere").
