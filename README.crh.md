# Trusa fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.2.3 · **Soñki yañılama:** 2026-11-22

**Vaziyet:** sabit (2.1.0). Cümle modullar yerlidir; malümat bu brauzerde şifrelenmegen alda saqlanır.

**Oflayn:** aya, tamamen. Hiç bir tarmaq soravı yoq (CSP `connect-src 'none'`); RSS/Atom oquvcısı yüklengen yaki yapıştırılğan XML'ni oqur, aqımlarnı yüklemez.

Arayüz tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Bir HTML dosyasında 16 kiçik asbabnıñ toplamı: regex, JSON, diff, hash, parollar, alt tarmaq, notlar, elektron cedvel, Kanban ve ziyade. Brauzerde yerli çalışır, hesapsız.

**Canlı:** https://chiuta.github.io/Trusa-fara-frontiere/

![Ekran körünişi](screenshot.en.png)

## Bu nedir

YunoHost kataloğındaki bazı ilâve kategoriyalarınıñ (devlepme, ofis, yardımcı programlar, sistema asbapları, mahsuldarlıq, oquv) esas işleviyetinden ilhamlanıp, noldan yazılğan kiçik modullar toplamı. Bu ilâvelerniñ yañıdan yapılmasından ibaret degil ve YunoHost ile bağlı degil; serverge bağlı ilâvelerniñ (çat, sinhronizatsiya, içtimaiy) yerli dosyada mukabili yoqtır.

## İmkânlar

Kodda tekşerildi ve başsız (headless) Chromium'da sınaldı:
- **Çevirme zincirleri (2.0)**: adımlarnı (kesip qırpuv, regist, tizmek/tekrarlarnı çıqarmaq/boş satırlar, regex ile deñiştirüv yaki çıqarıv, ögünlik/soñluq, slug, Base64/URL/Hex/HTML, JSON pretty/minify, SHA hash) bir akımda birleştiriñiz; er adımdan soñ netijeni köriñiz, zincirni **toplu** (batch) alda (er satır ayrı) çalıştırıñız, adlandırılğan zincirlerni saqlañız (`chains`, eksport/import'qa kire), 4 şablondan başlañız ve zincirni JSON olaraq paylaşıñız. Cümlesi yerli; hatalı çıqqan adım bildirilir, saifeni asla bozmaz.
- **Regex Lab**: işaretlengen kelişmeler, gruppalar (adlandırılğanlar da), g/i/m/s/u bayraqları, deñiştirüv ög körünişi (`$1`, `$<name>`, `$&`, `$$`, `` $` ``, `$'`); 1,5 san. çek ile Worker'de çalışır, boylece felâketli backtracking'li ürüntü saifeni doñdıramaz.
- **JSON Lab**: tekşerüv, biçimlendirüv (2/4 boşluq/tab), kiçildüv, açarlarnı rekursiv tizüv, yol boyunca qıdıruv (`a.b[0].c`) ve obyektler tizmesini → CSV'ge çevirüv.
- **Diff Viewer**: satır farqı (LCS); deñişken satır cüftlerinde deñişken sözler işaretlenir, ölçü çegi bar.
- **Hash & Encoding Lab**: SHA-1/256/384/512 ve açarlı HMAC (Web Crypto), belli bir hash'ni tekşerüv, Base64 (UTF-8), URL-encode, hex.
- **Dosya teftişçisi**: meta malümat, resim ög körünişi, metin statistikası, SHA-256, cümlesi yerli.
- **Parol yaratıcısı**: işaretlerge esaslanğan parol ve 150 sözden ibaret parol cümlesi; `crypto.getRandomValues` ile (`Math.random`'ğa qaytuv yoq) ve entropiya taqmini ile.
- **IPv4/CIDR alt tarmaq hesaplayıcısı**, **Birlik çeviricisi** (uzunlıq, kütle, hacim, malümat, ısı).
- **Markdown defteri** (alt toplam: serlevhalar, belgili ve sanlı tizmeler, alıntılar, yatay çizgi, `|` ile cedveller, kod, http/https/mailto bağlantıları; "Export .md" saylanğan notnı yükler), **Kiçik elektron cedvel** (8×20, SUM/AVG/MIN/MAX/COUNT; esaplanğan qıymetlerli "Export CSV" ve vergül, noqtalı vergül yaki tab ayırıcılı "Import CSV"), **Fikir haritası** (çıbıq, sezgi, klaviatura), **Kanban tahtası**, **Mali defter**, **Parça (snippet) hazinesi**.
- Yüklengen yaki yapıştırılğan XML dosyaları içün **RSS/Atom oquvcısı** (aqımlarnı yüklemez).
- Cümle yerli malümatnıñ JSON eksport/importı; kündüz/gece temasını.

## 16 modul (koddan tizilgen)

Közden keçirüv 15 moduldan bahs etti; kod **16** modulni qayd ete (16-ncısı, Çevirme zincirleri, 2.0.0'da keldi).

| # | Modul | Kategoriya |
|---|---|---|
| 1 | Regex Lab | devlepme |
| 2 | JSON Lab | devlepme |
| 3 | Diff Viewer | devlepme |
| 4 | Hash & Encoding Lab | devlepme |
| 5 | Çevirme zincirleri | devlepme |
| 6 | Markdown defteri | ofis |
| 7 | Kiçik elektron cedvel | ofis |
| 8 | Fikir haritası | ofis |
| 9 | Dosya teftişçisi | kiçik yardımcı programlar |
| 10 | Birlik çeviricisi | kiçik yardımcı programlar |
| 11 | Parça (snippet) hazinesi | kiçik yardımcı programlar |
| 12 | Alt tarmaq hesaplayıcısı | sistema asbapları |
| 13 | Kanban tahtası | mahsuldarlıq |
| 14 | Defter | mahsuldarlıq |
| 15 | RSS/Atom oquvcısı | oquv |
| 16 | Parol yaratıcısı | sinhronizatsiya |

Şu tizme ilâvede de "about & sources" bölümindedir.

## Qullanıcı rehberi

1. Soldaki menüden bir modul saylañız (telefonda ☰ düymesi).
2. Modulniñ saalarına malümat kirsetiñiz; netijeler derhal yañılanır (Diff ve Parollarda düymege basasıñız).
3. Notlar, elektron cedvel, fikir haritası, Kanban, defter ve parçalar brauzerde özünden saqlanır.
4. Zapas nusha içün "export data" düymesine basıñız (JSON dosyasını yükler); "import data" tasdıqtan soñ onı qayta yükler ve dosyada tapılğan modularnıñ malümatını deñiştirir.
5. "about & sources" proyektni ve onıñ çeklerini añlata.

## Mahremiyet ve tarmaq

- İlâve hiç bir tarmaq soravı yapmaz: saifeniñ CSP'sinde `connect-src 'none'` ve SHA-256 hash'ine esaslanğan `script-src` bar (`'unsafe-inline'` yoq), tışqı skript, şrift yaki resim yoq. Telemetriya, hesap yaki çerezler yoq.
- Saqlav: `localStorage`, `trusa-fara-frontiere.` ögünlikli açarlar (`notebook`, `spreadsheet`, `mindmap`, `kanban`, `ledger`, `paste`), **şifrelenmegen**. Saqlav bloklanğan olsa (hususiy alet), ilâve çalışır, amma malümatnıñ saqlanmağanı aqqında ihtar kösterir.
- Tışqı hostlar: yoq; yalñız "about" diyalogındaki github.com/YunoHost/apps bağlantısı (yalñız ona basqanıñızda açılır, `noopener noreferrer` ile) ve notlardaki/aqımlardaki, özüñiz basqan bağlantılar müstesna.
- Brauzer ruhsetleri: yoq. Saylağan dosyalarıñız brauzerde qala. Blob'dan Worker (Regex Lab) ve panoğa (clipboard) ("Copy" düymeleri) qullanıla.

## Çekler ve ihtarlar

- `localStorage`'daki malümat sayt malümatını temizlesiñiz yaki brauzer/aygıtnı deñiştirsiñiz yoq olur; muntazam eksport yapıñız. Bir vaqıtta açıq eki sekme biri-birinin üstünden yazıp ketebilir.
- Defterde, elektron cedvelde yaki Hazinede parol, açar yaki hassas malümat tutmañız: olar brauzerde açıq metin olaraq saqlanır.
- Parollar yerli yaratıla, amma er işaret türüniñ bulunmasını kafillemez. Parol cümlesi kiçik bir tizme qullana (150 söz, ≈7,2 bit/söz): ehemiyetli er şey içün 10–12 söz qullanıñız. Tez SHA hash'leri parol saqlamağa yaramaz; SHA-1 eskirgen.
- Elektron cedvel ve Markdown sade alt toplamlardır ve tam programlarnıñ yerini tutmaz. Mali defter sade şahsiy kayd tutuv olıp, muhasebe programması degil ve para birligini kösterip bermez.
- 2^53'ten büyük tam sanlar JSON Lab'de aniqlıqnı yoqtara (JavaScript çegi). Diff pek büyük metinlerni red ete.
- Haritalar ve modullar Chromium'da sınaldı; diger brauzerler sınalmadı.

## Yerli / oflayn çalıştıruv

`index.html` dosyasını yükleñiz ve brauzerde açıñız; hiç bir bağlılığı yoq. Yerli server içün: `python3 -m http.server`.

## Tarih / Deñişiklik jurnalı


### 2.0.1 — 2026-10-27

Yalñız metin: ilâvede ve README'de 16 modulniñ tizmesi (koddan), Status / Offline satırları. Bakıñız CHANGELOG.md.
### 1.2.7 — 2026-10-23
- Markdown defteri: `*` yaki `` ` `` olğan URL'ler endi bozulmay (bağlantılar biçimlendirüvden evel çıqarıla).

### 1.2.6 — 2026-10-23

- Yerli saqlav açarları endi `trusa-fara-frontiere.` ögünligini qullana (`FFF.store.migrate`, başlanğıçta, er bir oquvdan evel): bar olğan malümat özünden saqlanır, eski `.fff.json` zapas nusxaları ise endi de import etilebilir.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: tokunuv nişanları ve eñ az metin ölçüsi

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 tekrarlama, clickjacking'ge qarşı qorçalav.

### 1.2.1 — 2026-10-22
- Tercime tüzetmeleri: saife serlevhası ve meta etiketleri arayüz tilini ardınca bara; Regex Lab ve Defterniñ nümune metinleri endi tercime etilgen.

### 1.1.0 — 2026-10-14
- Zapas nusxa ve malümat etiketlev (fff-kit).

### 1.0.0 — 12 Ekim 2026
- Versiya ve soñki yañılama tarihi ilâvede kösterile ("about & sources" penceresi).

### 11.10.2026 (üçünci yañılama) — 11 Ekim 2026
- Regex Lab: deñiştirüv ög körünişi (Worker'de tapılğan kelişmelerden qurula, şunıñ içün 1,5 san. çegini saqlay), adlandırılğan gruppalar ve `u` bayrağı.
- JSON Lab: yol boyunca qıdıruv ve obyektler tizmesi → CSV. Diff Viewer: deñişken satırlar içinde deñişken sözler işaretlene. Hash & Encoding Lab: açarlı HMAC ve belli bir hash'ni tekşerüv.

### 11.10.2026 (ekinci yañılama) — 11 Ekim 2026
- Emniyet: CSP'deki `script-src` `'unsafe-inline'` yerine SHA-256 hash'ini qullana.
- Defter: Markdown cedvelleri, sanlı tizmeler, yatay çizgi ve "Export .md". Elektron cedvel: "Export CSV" (diger programlarda formulalarğa qarşı qorçalav ile: `=`, `+`, `-`, `@` ile başlağan metin qıymetleri apostrof ala) ve "Import CSV" (eñ çoq 8 sütun × 20 satır, tasdıq ile).
- Basma uslübı: yalñız cari modul, aq zemin üzerinde basıla.

### 11.10.2026 — 11 Ekim 2026
- 11.10.2026 tarihli adet tekşerüv: 1280 ve 360 px'te axe ihlalsiz, konsolda hata yoq; kodda deñişiklik yoq.

## Lisenziya

MIT — LICENSE dosyasına bakıñız.

## Müellif

Alexio — Alexandru-Ionuț Chiuță, aloqa: alexio@trom.tf. Müellifniñ talebi üzerine Claude (Anthropic) ile yapılğan.

## Hulâsa

Trusa fără frontiere ("Serhatsız asbaplar toplamı") — romen tilinde, bir dosyalı, 16 kiçik oflayn asbabnıñ toplamıdır: regex sınavcısı (vaqıt çeklı Worker), JSON, diff, hash/kodlama, dosya teftişçisi, CSPRNG parol ve parol cümlesi yaratıcısı, alt tarmaq hesaplayıcısı, birlik çeviricisi, Markdown defteri, kiçik elektron cedvel, fikir haritası, Kanban, defter, parça hazinesi ve RSS/Atom dosya oquvcısı. Tarmaq soravı yoq (CSP `connect-src 'none'`), telemetriya yoq; malümat `localStorage`'da şifrelenmegen alda qala, JSON eksport/importı bar. Lisenziya: MIT (LICENSE dosyasına bakıñız).
