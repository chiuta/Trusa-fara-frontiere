# Trusa fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.2.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila (2.1.0). Ĉiuj moduloj estas lokaj; datumoj estas konservataj nekriptitaj en ĉi tiu retumilo.

**Senrete:** jes, tute. Neniu reta peto entute (CSP `connect-src 'none'`); la RSS/Atom-legilo legas alŝutitan aŭ algluitan XML, ĝi ne elŝutas fluojn.

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Ilaro de 16 malgrandaj iloj en unu HTML-dosiero: regex, JSON, diff, haketo, pasvortoj, subreto, notoj, kalkultabelo, Kanban kaj pli. Ĝi funkcias loke en la retumilo, sen konto.

**Vive:** https://chiuta.github.io/Trusa-fara-frontiere/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

Aro de malgrandaj moduloj, skribitaj de nulo, inspiritaj de la baza funkcio de iuj kategorioj de aplikaĵoj en la katalogo de YunoHost (dev, oficejo, utilaĵoj, sistemaj iloj, produktiveco, legado). Ĝi ne estas rekonstruo de tiuj aplikaĵoj kaj ne rilatas al YunoHost; aplikaĵoj kiuj dependas de servilo (babilo, sinkronigo, socia reto) ne havas ekvivalenton en loka dosiero.

## Funkcioj

Kontrolitaj en la kodo kaj testitaj en senkapa Chromium (headless):
- **Transformaj ĉenoj (2.0)**: kombinu paŝojn (trim, usklo, ordigo/forigo de duoblaĵoj/malplenaj linioj, regex-anstataŭigo aŭ -ĉerpo, prefikso/sufikso, slug, Base64/URL/Hex/HTML, JSON pretty/minify, SHA-haketo) en unu fluon; vidu la rezulton post ĉiu paŝo, lanĉu la ĉenon en **batch**-reĝimo (ĉiu linio aparte), konservu nomitajn ĉenojn (`chains`, inkluzivitaj en eksporto/importo), komencu el 4 ŝablonoj kaj kunhavigu ĉenon kiel JSON. Ĉio loka; malsukcesa paŝo estas raportata, ĝi neniam rompas la paĝon.
- **Regex Lab**: elstarigitaj kongruoj, grupoj (ankaŭ nomitaj), flagoj g/i/m/s/u, antaŭvido de anstataŭigo (`$1`, `$<name>`, `$&`, `$$`, `` $` ``, `$'`); ĝi funkcias en Worker kun limo de 1.5 s, por ke ŝablono kun katastrofa retrokurado (backtracking) ne frostigu la paĝon.
- **JSON Lab**: validigo, formatado (2/4 spacoj/tab), minimumigo, rekursia ordigo de ŝlosiloj, serĉo laŭ vojo (`a.b[0].c`) kaj konverto de listo de objektoj → CSV.
- **Diff Viewer**: linia diff (LCS), kun la ŝanĝitaj vortoj elstarigitaj en paroj de modifitaj linioj, kun grandeca limo.
- **Hash & Encoding Lab**: SHA-1/256/384/512 kaj ŝlosila HMAC (Web Crypto), kontrolo de konata haketo, Base64 (UTF-8), URL-encode, hex.
- **Dosiera inspektilo**: metadatumoj, bildo-antaŭvido, tekstaj statistikoj, SHA-256, ĉio loke.
- **Pasvorta generilo**: pasvorto el signoj kaj pasfrazo el 150 vortoj, per `crypto.getRandomValues` (sen reveno al `Math.random`) kaj takso de entropio.
- **IPv4/CIDR-subreta kalkulilo**, **Unuo-konvertilo** (longo, maso, volumeno, datumoj, temperaturo).
- **Markdown-kajero** (subaro: titoloj, punktaj kaj numeritaj listoj, citaĵoj, horizontala streko, tabeloj per `|`, kodo, ligiloj http/https/mailto; "Export .md" elŝutas la elektitan noton), **Mini-kalkultabelo** (8×20, SUM/AVG/MIN/MAX/COUNT; "Export CSV" kun la kalkulitaj valoroj kaj "Import CSV" kun disigilo komo, punktokomo aŭ tab), **Menskarto** (muso, tuŝo, klavaro), **Kanban-tabulo**, **Financa libro**, **Kaŝejo de snippet-oj**.
- **RSS/Atom-legilo** por alŝutitaj aŭ algluitaj XML-dosieroj (ĝi ne elŝutas fluojn).
- JSON-eksporto/importo de ĉiuj lokaj datumoj; taga/nokta etoso.

## La 16 moduloj (listigitaj el la kodo)

La reviziado menciis 15 modulojn; la kodo registras **16** (la 16-a, Transformaj ĉenoj, alvenis en 2.0.0).

| # | Modulo | Kategorio |
|---|---|---|
| 1 | Regex Lab | dev |
| 2 | JSON Lab | dev |
| 3 | Diff Viewer | dev |
| 4 | Hash & Encoding Lab | dev |
| 5 | Transformaj ĉenoj | dev |
| 6 | Markdown-kajero | oficejo |
| 7 | Mini-kalkultabelo | oficejo |
| 8 | Menskarto | oficejo |
| 9 | Dosiera inspektilo | malgrandaj utilaĵoj |
| 10 | Unuo-konvertilo | malgrandaj utilaĵoj |
| 11 | Kaŝejo de snippet-oj | malgrandaj utilaĵoj |
| 12 | Subreta kalkulilo | sistemaj iloj |
| 13 | Kanban-tabulo | produktiveco |
| 14 | Libro | produktiveco |
| 15 | RSS/Atom-legilo | legado |
| 16 | Pasvorta generilo | sinkronigo |

La sama listo estas en la aplikaĵo, sub "pri & fontoj".

## Uzogvidilo

1. Elektu modulon el la maldekstra menuo (en telefono, la butono ☰).
2. Enigu datumojn en la kampoj de la modulo; rezultoj ĝisdatiĝas tuj (en Diff kaj Pasvortoj vi premas la butonon).
3. Notoj, kalkultabelo, menskarto, Kanban, libro kaj snippet-oj estas konservataj aŭtomate en la retumilo.
4. Por sekurkopio, premu "eksporti datumojn" (elŝutas JSON-dosieron); "importi datumojn" reŝargas ĝin kaj anstataŭigas la datumojn de la moduloj trovitaj en la dosiero, post konfirmo.
5. "pri & fontoj" klarigas la projekton kaj ĝiajn limojn.

## Privateco kaj reto

- La aplikaĵo faras neniun retan peton: la CSP de la paĝo havas `connect-src 'none'` kaj `script-src` per SHA-256-haketo (sen `'unsafe-inline'`), sen eksteraj skriptoj, tiparoj aŭ bildoj. Ne ekzistas telemetrio, konto aŭ kuketoj.
- Konservado: `localStorage`, ŝlosiloj kun la prefikso `trusa-fara-frontiere.` (`notebook`, `spreadsheet`, `mindmap`, `kanban`, `ledger`, `paste`), **nekriptitaj**. Se konservado estas blokita (privata reĝimo), la aplikaĵo funkcias sed montras averton ke datumoj ne estas konservataj.
- Eksteraj gastigantoj: neniu, krom la ligilo al github.com/YunoHost/apps en la dialogo "pri" (ĝi malfermiĝas nur se vi premas ĝin, kun `noopener noreferrer`) kaj la ligiloj en notoj/fluoj kiujn vi mem premas.
- Retumilaj permesoj: neniu. La dosieroj kiujn vi elektas restas en la retumilo. Estas uzataj Worker el Blob (Regex Lab) kaj la poŝtabulo (butonoj "Kopii").

## Limoj kaj avertoj

- Datumoj en `localStorage` perdiĝas se vi forviŝas la retejajn datumojn aŭ ŝanĝas retumilon/aparaton; eksportu periode. Du samtempe malfermitaj langetoj povas surskribi unu la alian.
- Ne konservu pasvortojn, ŝlosilojn aŭ sentemajn datumojn en la Kajero, kalkultabelo aŭ Kaŝejo: ili estas konservataj kiel simpla teksto en la retumilo.
- Pasvortoj estas generataj loke, sed ili ne garantias la ĉeeston de ĉiu signotipo. La pasfrazo uzas malgrandan liston (150 vortoj, ≈7.2 bitoj/vorto): uzu 10–12 vortojn por io grava. Rapidaj SHA-haketoj ne taŭgas por konservi pasvortojn; SHA-1 estas malrekomendita.
- La kalkultabelo kaj Markdown estas simplaj subaroj kaj ne anstataŭas plenajn programojn. La financa libro estas simpla persona registrado, ne kontada programaro, kaj ne specifas la valuton.
- Entjeroj super 2^53 perdas precizecon en JSON Lab (limo de JavaScript). Diff rifuzas tre grandajn tekstojn.
- La mapoj kaj moduloj estis testitaj en Chromium; aliaj retumiloj ne estis testitaj.

## Lokan / senretan ruli

Elŝutu `index.html` kaj malfermu ĝin en retumilo; ĝi ne havas dependaĵojn. Por loka servilo: `python3 -m http.server`.

## Historio / Changelog


### 2.0.1 — 2026-10-27

Nur teksto: la listo de la 16 moduloj (el la kodo) en la aplikaĵo kaj en la README, linioj Stato / Senrete. Vidu CHANGELOG.md.
### 1.2.7 — 2026-10-23
- Markdown-kajero: URL-oj enhavantaj `*` aŭ `` ` `` ne plu estas difektataj (ligiloj estas ĉerpataj antaŭ la formatado).

### 1.2.6 — 2026-10-23

- Lokaj konservaj ŝlosiloj nun uzas la prefikson `trusa-fara-frontiere.` (`FFF.store.migrate` ĉe starto, antaŭ iu ajn legado): ekzistantaj datumoj estas konservataj aŭtomate, kaj malnovaj `.fff.json`-sekurkopioj ankoraŭ povas esti importitaj.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: tuŝcelaj areoj kaj minimuma teksta grandeco

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600,000 iteracioj, protekto kontraŭ clickjacking.

### 1.2.1 — 2026-10-22
- Tradukaj korektoj: paĝa titolo kaj meta-etikedoj sekvas la interfacan lingvon; la ekzemplaj tekstoj de Regex Lab kaj Kajero nun estas tradukitaj.

### 1.1.0 — 2026-10-14
- Sekurkopio kaj datuma etikedado (fff-kit).

### 1.0.0 — 12 oktobro 2026
- La versio kaj la dato de la lasta ĝisdatigo estas montrataj en la aplikaĵo (la fenestro "pri & fontoj").

### 11.10.2026 (tria ĝisdatigo) — 11 oktobro 2026
- Regex Lab: antaŭvido de anstataŭigo (konstruita el la kongruoj trovitaj en la Worker, do ĝi konservas la limon de 1.5 s), nomitaj grupoj kaj la flago `u`.
- JSON Lab: serĉo laŭ vojo kaj listo de objektoj → CSV. Diff Viewer: ŝanĝitaj vortoj estas elstarigitaj ene de modifitaj linioj. Hash & Encoding Lab: ŝlosila HMAC kaj kontrolo de konata haketo.

### 11.10.2026 (dua ĝisdatigo) — 11 oktobro 2026
- Sekureco: `script-src` en la CSP uzas SHA-256-haketon anstataŭ `'unsafe-inline'`.
- Kajero: Markdown-tabeloj, numeritaj listoj, horizontala streko kaj "Export .md". Kalkultabelo: "Export CSV" (kun protekto kontraŭ formuloj en aliaj programoj: tekstaj valoroj komencantaj per `=`, `+`, `-`, `@` ricevas apostrofon) kaj "Import CSV" (maks. 8 kolumnoj × 20 vicoj, kun konfirmo).
- Presa stilo: presiĝas nur la nuna modulo, sur blanka fono.

### 11.10.2026 — 11 oktobro 2026
- Rutina kontrolo je 11.10.2026: axe sen malobservoj je 1280 kaj 360 px, neniuj konsolaj eraroj; neniuj kodŝanĝoj.

## Licenco

MIT — vidu la dosieron LICENSE.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf. Konstruita per Claude (Anthropic) laŭ peto de la aŭtoro.

## Resumo

Trusa fără frontiere ("Ilaro sen limoj") estas unudosiera, rumanlingva ilaro de 16 malgrandaj senretaj iloj: regex-testilo (Worker kun tempolimo), JSON, diff, haketo/kodado, dosiera inspektilo, CSPRNG-generilo de pasvortoj kaj pasfrazoj, subreta kalkulilo, unuo-konvertilo, Markdown-kajero, mini-kalkultabelo, menskarto, Kanban, libro, kaŝejo de snippet-oj kaj RSS/Atom-dosiera legilo. Neniuj retaj petoj (CSP `connect-src 'none'`), neniu telemetrio; datumoj restas nekriptitaj en `localStorage` kun JSON-eksporto/importo. Licenco: MIT (vidu la dosieron LICENSE).
