# Trusa fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.2.3 · **Palutni nevoimos:** 2026-11-22

**Statusi:** stabilo (2.1.0). Sa le modulura si locale; le datiya si źivdyon bi šifrimasqo ando custik browseri.

**Offline:** va, sa. Ni ek mrežakiri rodin (CSP `connect-src 'none'`); o ćitiboskiro RSS/Atom ćitel o XML kaj si čhido opre ya lipimo, na ladel le fluxuri.

Ćhiba e interfaćaqiri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Jekh kutija le 16 cikne instrumentenqiri ande jekh HTML fișiero: regex, JSON, diff, hash, parolǎ, subnet, notiće, tabela, Kanban thaj aver. Kerel buti locale ando browseri, bi konto.

**Live:** https://chiuta.github.io/Trusa-fara-frontiere/

![Screenshot](screenshot.en.png)

## So si

Jekh khetanimos cikne modulendar, ćerde katar o ćero, inspirime katar e fundamentalo funkcionalitate varesavke kategoriyenqiri le aplikaciyenqiri andar o katalogo YunoHost (dev, office, utilități, sistemosqe instrumentura, produktivitate, ćitiba). Naj rekonstrukcia kale aplikaciyengiri thaj naj legimo le YunoHost-esa; le aplikaciye save pendinen katar jekh server (chat, sinkronizacia, socialo) naj len ekvivalento ande jekh locale fișiero.

## Funkcii

Verifikime ando kodo thaj testime ando headless Chromium:
- **Śirurya e trandafirimasqere (2.0)**: khetan o pașa (trim, mare/cikne literi, sortiripe/dedupe/ćućo rindura, regex zamena vaj ikalipe, prefikso/sufikso, slug, Base64/URL/Hex/HTML, JSON pretty/minify, SHA hash) ande jekh śiro; dikh o rezultato pala sa o pașo, startin o śiro ando **batch** režimo (sa rind alag), thov le śirurya le anavesa (`chains`, ale ande export/import), cin katar 4 šablonura thaj bući o śiro sar JSON. Sa locale; jekh pașo kaj ladel xaladimos si phendo, ni ekh drom na phagel e pagina.
- **Regex Lab**: sikade matchuri, grupe (thaj le anaveskere), flagurya g/i/m/s/u, previzualizacia e zamenakiri (`$1`, `$<name>`, `$&`, `$$`, `` $` ``, `$'`); phirel ando Worker le limita 1,5 s, so jekh pattern le katastrofalo backtracking te na zalogil e pagina.
- **JSON Lab**: validacia, formatiripe (2/4 spații/tab), minifikacia, rekursivo sortiripe le ćavengiro, rodipe pe drom (`a.b[0].c`) thaj konvertiripe jekh listake le objektenqiri → CSV.
- **Diff Viewer**: diff rindurenqiro (LCS), le paruvde lava sikade ande perechi paruvde rindurenqiri, le limita e baripaskiri.
- **Hash & Encoding Lab**: SHA-1/256/384/512 thaj HMAC le ćavesa (Web Crypto), verifikacia jekhe prindźarde hash, Base64 (UTF-8), URL-encode, hex.
- **Inspektori e fișierenqiro**: metadatiya, previzualizacia e imaźiskiri, statistika e textosqiri, SHA-256, sa locale.
- **Generatori parolenqiro**: parola katar karaktera thaj frază-parola katar 150 lava, le `crypto.getRandomValues` (bi fallback pe `Math.random`) thaj vazdipe e entropiyakiro.
- **Kalkulatori IPv4/CIDR subnet**, **Konvertori e miśimasqiro** (lunźimos, kilo, volumo, datiya, temperatura).
- **Notebooko Markdown** (subset: titluri, listi le punktenqe thaj numerotime, citatiya, orizontalo linia, tabeli le `|`, kodo, linkuri http/https/mailto; "Export .md" ladel i notiće alosardi), **Mini tabela** (8×20, SUM/AVG/MIN/MAX/COUNT; "Export CSV" le kalkulime valorenqe thaj "Import CSV" le separatori virgula, punkt-virgula vaj tab), **Mind map** (mouse, touch, tastatura), **Kanban tabla**, **Finanśiako registro**, **Snippet vault**.
- **RSS/Atom ćitiboskiro** vaś XML fișierya čhide opre vaj lipime (na ladel le fluxuri).
- JSON export/import e sa locale datiyenqiro; zi/rat tema.

## O 16 modulura (listime katar o kodo)

I recenzia phenda 15 modulura; o kodo registrisarel **16** (o 16-to, Śirurya e trandafirimasqere, avilo ande 2.0.0).

| # | Modulo | Kategoria |
|---|---|---|
| 1 | Regex Lab | dev |
| 2 | JSON Lab | dev |
| 3 | Diff Viewer | dev |
| 4 | Hash & Encoding Lab | dev |
| 5 | Śirurya e trandafirimasqere | dev |
| 6 | Notebooko Markdown | office |
| 7 | Mini tabela | office |
| 8 | Mind map | office |
| 9 | Inspektori e fișierenqiro | cikne utilități |
| 10 | Konvertori e miśimasqiro | cikne utilități |
| 11 | Snippet vault | cikne utilități |
| 12 | Subnet kalkulatori | sistemosqe instrumentura |
| 13 | Kanban tabla | produktivitate |
| 14 | Registro | produktivitate |
| 15 | RSS/Atom ćitiboskiro | ćitiba |
| 16 | Generatori parolenqiro | sinkronizacia |

I ista si i ista ande aplikacia, tele "about & sources".

## Ućhardo vaś o xasnaritori

1. Alos jekh modulo andar o meniu ando ćerxo (pe telefono, o buton ☰).
2. Ćhiv datiya ande le fieldurya e modulosqere; le rezultatura paruven pe lende (ande Diff thaj Parolǎ phutsavel o buton).
3. Le notiće, i tabela, o mind map, o Kanban, o registro thaj le snippeturya garavelen pe korkoro ando browseri.
4. Vaś backup, phutsav "export data" (ladel jekh JSON fișiero); "import data" le ladel palpale thaj zamenel le datiya le modulenqiri kaj si ando fișiero, pala konfirmacia.
5. "about & sources" sikavel o projekto thaj leskere limite.

## Privatnost thaj mreža

- I aplikacia na kerel ni jekh mrežakiri rodin: o CSP e paginakiro si `connect-src 'none'` thaj `script-src` pe SHA-256 hash (bi `'unsafe-inline'`), bi avrijal skriptura, fonturya vaj imaźi. Naj telemetria, konto vaj cookies.
- Garavipe: `localStorage`, ćavea le prefikso `trusa-fara-frontiere.` (`notebook`, `spreadsheet`, `mindmap`, `kanban`, `ledger`, `paste`), **bi šifrimasqo**. Te si o garavipe phandlo (privato režimo), i aplikacia kerel buti numa sikavel jekh upozorenje kaj le datiya na garuven pe.
- Avrijal hostura: ni jekh, avri katar o link kaj github.com/YunoHost/apps ando "about" prozoro (putrel pe numa te phutsaves leste, le `noopener noreferrer`) thaj le linkuri andar le notiće/fluxuri save korkoro phutsaves.
- Permisiye e browserosqe: ni jekh. Le fișierya save alosares ačhen ando browseri. Si xasnarde jekh Worker andar Blob (Regex Lab) thaj o clipboard (le butonura "Copy").

## Limite thaj upozorenye

- Le datiya ande `localStorage` xasaren pe te ćhiv avri le datiya e sajtosqere vaj te paruves browser/aparato; kam export periodiko. Duj tabi putrde ando ekh vrama šaj te pisinen opre jekh averes.
- Ma garav parolǎ, ćavea vaj senzitivo datiya ando Notebooko, ando tabela vaj ando Vault: si garavde ando čača textos ando browseri.
- Le parolǎ si generime locale, numa na garantisaren kaj si sa le karakteraqiro tipura. I frază-parola xasnarel jekh cikni lista (150 lava, ≈7,2 biti/lav): xasnar 10–12 lava vaś sa so si importanto. Le zurale SHA hashurya na si lalo vaś garavipe parolenqiro; SHA-1 si khinzardo.
- I tabela thaj o Markdown si simple subseturya thaj na zamenen le kompletne programe. O finanśiako registro si simplo personalo evidenca, na accounting program, thaj na phenel i valuta.
- Le sele numere pelal 2^53 xasaren e precizia ande JSON Lab (jekh JavaScript limita). O Diff na primil bare textura.
- Le hartya thaj le modulura si testime ande Chromium; aver browserya na si testime.

## Phirimos locale / offline

Ladel o `index.html` thaj putr les ando browseri; naj les dependenciye. Vaś locale server: `python3 -m http.server`.

## Istoria / Changelog


### 2.0.1 — 2026-10-27

Numa textos: i lista le 16 modulenqiri (katar o kodo) ande aplikacia thaj ando README, le rindura Status / Offline. Dikh CHANGELOG.md.
### 1.2.7 — 2026-10-23
- Markdown notebooko: le URL-i save si len `*` vaj `` ` `` na si buter phagle (le linkuri si ikalde angla o formatiripe).

### 1.2.6 — 2026-10-23

- Le ćavea e locale garavipaskere si akana le prefikso `trusa-fara-frontiere.` (`FFF.store.migrate` ande startiripe, angla sa ćitiba): le datiya save si ačhen korkoro, thaj le phurane `.fff.json` backupurya šaj te import-isaren.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: touch targeturya thaj minimalo baripe e textosqiro

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iteracie, arakhipe pa clickjacking.

### 1.2.1 — 2026-10-22
- Korektura e rodimasqiri: o titlo e paginakiro thaj le meta tagurya džan palal i ćhib e interfaćaqiri; le texturya-exemplurya Regex Lab-esqere thaj Notebooko-sqere si akana rodime.

### 1.1.0 — 2026-10-14
- Backup thaj markirimos e datiyenqiro (fff-kit).

### 1.0.0 — 12 oktombri 2026
- I versia thaj i data e palutne nevoimasqiri si sikade ande aplikacia (o prozoro "about & sources").

### 11.10.2026 (trito nevoimos) — 11 oktombri 2026
- Regex Lab: previzualizacia e zamenakiri (kerdi katar le matchuri arakhle ando Worker, so ačhel le limita 1,5 s), anaveskere grupe thaj o flag `u`.
- JSON Lab: rodipe pe drom thaj lista objektenqiri → CSV. Diff Viewer: le paruvde lava si sikade ande paruvde rindura. Hash & Encoding Lab: HMAC le ćavesa thaj verifikacia jekhe prindźarde hash.

### 11.10.2026 (dujto nevoimos) — 11 oktombri 2026
- Sigurantsa: `script-src` ando CSP xasnarel SHA-256 hash ando than le `'unsafe-inline'`.
- Notebooko: Markdown tabeli, numerotime listi, orizontalo linia thaj "Export .md". Tabela: "Export CSV" (le arakhipe pa formule ande aver programe: le textosqe valori save lakhen le `=`, `+`, `-`, `@` lel jekh apostrof) thaj "Import CSV" (max. 8 kolone × 20 rindura, le konfirmacia).
- Printiripaskiro stilo: printil pe numa o akanutno modulo, pe parno fundo.

### 11.10.2026 — 11 oktombri 2026
- Rutino verifikacia 11.10.2026: axe bi violacie pe 1280 thaj 360 px, bi greśale ando konsolo; ni ek paruvipe ando kodo.

## Licenca

MIT — dikh o fișiero LICENSE.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf. Kerdo le Claude (Anthropic) pala i rodin e autoresqiri.

## Rezumato

Trusa fără frontiere ("Kutija instrumentenqiri bi graniće") si jekh kutija ande jekh fișiero, ande rumunikani ćhib, le 16 cikne offline instrumentenqiri: regex testeri (Worker le timeout), JSON, diff, hash/encoding, inspektori e fișierenqiro, CSPRNG generatori parolenqiro thaj frazenqiro-parola, subnet kalkulatori, konvertori e miśimasqiro, Markdown notebooko, mini tabela, mind map, Kanban, registro, snippet vault thaj RSS/Atom fișiero ćitiboskiro. Ni ek mrežakiri rodin (CSP `connect-src 'none'`), bi telemetria; le datiya ačhen bi šifrimasqo ando `localStorage` le JSON export/import. Licenca: MIT (dikh o fișiero LICENSE).
