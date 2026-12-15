# Trusa fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.2.3 · **Përditësuar së fundi:** 2026-11-22

**Statusi:** i qëndrueshëm (2.1.0). Të gjitha modulet janë lokale; të dhënat ruhen të pashifruara në këtë shfletues.

**Offline:** po, plotësisht. Asnjë kërkesë rrjeti (CSP `connect-src 'none'`); lexuesi RSS/Atom lexon XML të ngarkuar ose të ngjitur, nuk shkarkon burime.

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Një set me 16 mjete të vogla në një skedar të vetëm HTML: regex, JSON, diff, hash, fjalëkalime, subnet, shënime, tabelë llogaritëse, Kanban e të tjera. Funksionon lokalisht në shfletues, pa llogari.

**Live:** https://chiuta.github.io/Trusa-fara-frontiere/

![Pamja e ekranit](screenshot.en.png)

## Çfarë është

Një set modulesh të vogla, të shkruara nga e para, të frymëzuara nga funksionaliteti bazë i disa kategorive aplikacionesh të katalogut YunoHost (dev, zyrë, shërbime, mjete sistemi, produktivitet, lexim). Nuk është rindërtim i atyre aplikacioneve dhe nuk është i lidhur me YunoHost; aplikacionet që varen nga një server (chat, sinkronizim, rrjete sociale) nuk kanë ekuivalent në një skedar lokal.

## Veçoritë

Verifikuar në kod dhe testuar në Chromium pa ndërfaqe (headless):
- **Zinxhirë transformimi (2.0)**: kombinoni hapa (trim, shkronja të mëdha/të vogla, renditje/heqje dublikatash/rreshta bosh, zëvendësim ose nxjerrje me regex, prefiks/sufiks, slug, Base64/URL/Hex/HTML, JSON pretty/minify, hash SHA) në një rrjedhë; shihni rezultatin pas çdo hapi, ekzekutoni zinxhirin në mënyrën **batch** (çdo rresht veç e veç), ruani zinxhirë me emër (`chains`, përfshirë në eksport/import), nisni nga 4 shabllone dhe ndani një zinxhir si JSON. Gjithçka lokale; një hap që dështon raportohet, nuk e prish kurrë faqen.
- **Regex Lab**: përputhje të theksuara, grupe (përfshirë ato me emër), flamuj g/i/m/s/u, parapamje e zëvendësimit (`$1`, `$<name>`, `$&`, `$$`, `` $` ``, `$'`); ekzekutohet në një Worker me kufi 1.5 s, që një model me backtracking katastrofik të mos bllokojë faqen.
- **JSON Lab**: validim, formatim (2/4 hapësira/tab), minifikim, renditje rekursive e çelësave, kërkim sipas shtegut (`a.b[0].c`) dhe konvertim i një liste objektesh → CSV.
- **Diff Viewer**: diff rreshtash (LCS), me fjalët e ndryshuara të theksuara në çifte rreshtash të modifikuar, me kufi madhësie.
- **Hash & Encoding Lab**: SHA-1/256/384/512 dhe HMAC me çelës (Web Crypto), verifikim i një hash-i të njohur, Base64 (UTF-8), URL-encode, hex.
- **Inspektori i skedarëve**: metadata, parapamje e imazhit, statistika teksti, SHA-256, gjithçka lokale.
- **Gjeneratori i fjalëkalimeve**: fjalëkalim me karaktere dhe frazëkalim nga 150 fjalë, me `crypto.getRandomValues` (pa kthim te `Math.random`) dhe vlerësim entropie.
- **Kalkulator subnet IPv4/CIDR**, **Konvertues njësish** (gjatësi, masë, vëllim, të dhëna, temperaturë).
- **Fletore Markdown** (nëngrup: tituj, lista me pika dhe të numëruara, citime, vijë horizontale, tabela me `|`, kod, lidhje http/https/mailto; "Export .md" shkarkon shënimin e zgjedhur), **Mini tabelë llogaritëse** (8×20, SUM/AVG/MIN/MAX/COUNT; "Export CSV" me vlerat e llogaritura dhe "Import CSV" me ndarës presje, pikëpresje ose tab), **Hartë mendore** (mi, prekje, tastierë), **Tabelë Kanban**, **Libër financiar**, **Kasafortë snippet-esh**.
- **Lexues RSS/Atom** për skedarë XML të ngarkuar ose të ngjitur (nuk shkarkon burime).
- Eksport/import JSON i të gjitha të dhënave lokale; temë ditë/natë.

## 16 modulet (të renditura nga kodi)

Shqyrtimi përmendte 15 module; kodi regjistron **16** (i 16-ti, Zinxhirët e transformimit, erdhi në 2.0.0).

| # | Moduli | Kategoria |
|---|---|---|
| 1 | Regex Lab | dev |
| 2 | JSON Lab | dev |
| 3 | Diff Viewer | dev |
| 4 | Hash & Encoding Lab | dev |
| 5 | Zinxhirë transformimi | dev |
| 6 | Fletore Markdown | zyrë |
| 7 | Mini tabelë llogaritëse | zyrë |
| 8 | Hartë mendore | zyrë |
| 9 | Inspektor skedarësh | shërbime të vogla |
| 10 | Konvertues njësish | shërbime të vogla |
| 11 | Kasafortë snippet-esh | shërbime të vogla |
| 12 | Kalkulator subnet | mjete sistemi |
| 13 | Tabelë Kanban | produktivitet |
| 14 | Libër | produktivitet |
| 15 | Lexues RSS/Atom | lexim |
| 16 | Gjenerator fjalëkalimesh | sinkronizim |

E njëjta listë është në aplikacion, te "rreth & burimet".

## Udhëzues përdorimi

1. Zgjidhni një modul nga menyja majtas (në telefon, butoni ☰).
2. Futni të dhëna në fushat e modulit; rezultatet përditësohen menjëherë (te Diff dhe Fjalëkalimet shtypni butonin).
3. Shënimet, tabela llogaritëse, harta mendore, Kanban, libri dhe snippet-et ruhen automatikisht në shfletues.
4. Për kopje rezervë, shtypni "eksporto të dhënat" (shkarkon një skedar JSON); "importo të dhënat" e ngarkon përsëri dhe zëvendëson të dhënat e moduleve të gjetura në skedar, pas konfirmimit.
5. "rreth & burimet" shpjegon projektin dhe kufizimet e tij.

## Privatësia dhe rrjeti

- Aplikacioni nuk bën asnjë kërkesë rrjeti: CSP e faqes ka `connect-src 'none'` dhe `script-src` me hash SHA-256 (pa `'unsafe-inline'`), pa skripte, fonte ose imazhe të jashtme. Nuk ka telemetri, llogari ose cookie.
- Ruajtja: `localStorage`, çelësa me prefiksin `trusa-fara-frontiere.` (`notebook`, `spreadsheet`, `mindmap`, `kanban`, `ledger`, `paste`), **të pashifruara**. Nëse ruajtja është e bllokuar (mënyra private), aplikacioni funksionon por shfaq një paralajmërim se të dhënat nuk ruhen.
- Hoste të jashtëm: asnjë, përveç lidhjes te github.com/YunoHost/apps në dialogun "rreth" (hapet vetëm nëse e shtypni, me `noopener noreferrer`) dhe lidhjeve në shënime/burime që i shtypni vetë.
- Leje të shfletuesit: asnjë. Skedarët që zgjidhni mbeten në shfletues. Përdoren një Worker nga Blob (Regex Lab) dhe clipboard-i (butonat "Kopjo").

## Kufizime dhe paralajmërime

- Të dhënat në `localStorage` humbasin nëse pastroni të dhënat e sajtit ose ndërroni shfletues/pajisje; eksportoni periodikisht. Dy skeda të hapura njëkohësisht mund ta mbishkruajnë njëra-tjetrën.
- Mos mbani fjalëkalime, çelësa ose të dhëna të ndjeshme në Fletore, tabelë llogaritëse ose Kasafortë: ruhen si tekst i thjeshtë në shfletues.
- Fjalëkalimet gjenerohen lokalisht, por nuk garantojnë praninë e çdo lloji karakteri. Frazëkalimi përdor një listë të vogël (150 fjalë, ≈7.2 bit/fjalë): përdorni 10–12 fjalë për çdo gjë të rëndësishme. Hash-et e shpejta SHA nuk janë të përshtatshme për ruajtjen e fjalëkalimeve; SHA-1 është i vjetruar.
- Tabela llogaritëse dhe Markdown janë nëngrupe të thjeshta dhe nuk zëvendësojnë programe të plota. Libri financiar është regjistrim i thjeshtë personal, jo softuer kontabiliteti, dhe nuk specifikon monedhën.
- Numrat e plotë mbi 2^53 humbasin saktësinë në JSON Lab (kufi i JavaScript). Diff refuzon tekste shumë të mëdhenj.
- Hartat dhe modulet u testuan në Chromium; shfletuesit e tjerë nuk u testuan.

## Ekzekutimi lokal / offline

Shkarkoni `index.html` dhe hapeni në një shfletues; nuk ka varësi. Për një server lokal: `python3 -m http.server`.

## Historiku / Changelog


### 2.0.1 — 2026-10-27

Vetëm tekst: lista e 16 moduleve (nga kodi) në aplikacion dhe në README, rreshtat Statusi / Offline. Shihni CHANGELOG.md.
### 1.2.7 — 2026-10-23
- Fletore Markdown: URL-të që përmbajnë `*` ose `` ` `` nuk shtrembërohen më (lidhjet nxirren para formatimit).

### 1.2.6 — 2026-10-23

- Çelësat e ruajtjes lokale tani përdorin prefiksin `trusa-fara-frontiere.` (`FFF.store.migrate` në nisje, para çdo leximi): të dhënat ekzistuese mbahen automatikisht, dhe kopjet e vjetra `.fff.json` mund të importohen ende.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: objektiva prekjeje dhe madhësi minimale teksti

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600,000 përsëritje, mbrojtje kundër clickjacking.

### 1.2.1 — 2026-10-22
- Korrigjime përkthimi: titulli i faqes dhe meta etiketat ndjekin gjuhën e ndërfaqes; tekstet shembull të Regex Lab dhe Fletores tani janë të përkthyera.

### 1.1.0 — 2026-10-14
- Kopje rezervë dhe etiketim i të dhënave (fff-kit).

### 1.0.0 — 12 tetor 2026
- Versioni dhe data e përditësimit të fundit shfaqen në aplikacion (dritarja "rreth & burimet").

### 11.10.2026 (përditësimi i tretë) — 11 tetor 2026
- Regex Lab: parapamje e zëvendësimit (ndërtuar nga përputhjet e gjetura në Worker, kështu që ruan kufirin 1.5 s), grupe me emër dhe flamuri `u`.
- JSON Lab: kërkim sipas shtegut dhe listë objektesh → CSV. Diff Viewer: fjalët e ndryshuara theksohen brenda rreshtave të modifikuar. Hash & Encoding Lab: HMAC me çelës dhe verifikim i një hash-i të njohur.

### 11.10.2026 (përditësimi i dytë) — 11 tetor 2026
- Siguria: `script-src` në CSP përdor një hash SHA-256 në vend të `'unsafe-inline'`.
- Fletorja: tabela Markdown, lista të numëruara, vijë horizontale dhe "Export .md". Tabela llogaritëse: "Export CSV" (me mbrojtje ndaj formulave në programe të tjera: vlerat tekst që fillojnë me `=`, `+`, `-`, `@` marrin një apostrof) dhe "Import CSV" (maks. 8 kolona × 20 rreshta, me konfirmim).
- Stili i printimit: printohet vetëm moduli aktual, në sfond të bardhë.

### 11.10.2026 — 11 tetor 2026
- Kontroll rutinë më 11.10.2026: axe pa shkelje në 1280 dhe 360 px, pa gabime në konsolë; pa ndryshime kodi.

## Licenca

MIT — shihni skedarin LICENSE.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Ndërtuar me Claude (Anthropic) me kërkesë të autorit.

## Përmbledhje

Trusa fără frontiere ("Set mjetesh pa kufij") është një set mjetesh me një skedar të vetëm, në gjuhën rumune, me 16 mjete të vogla offline: testues regex (Worker me timeout), JSON, diff, hash/encoding, inspektor skedarësh, gjenerator fjalëkalimesh dhe frazëkalimesh CSPRNG, kalkulator subnet, konvertues njësish, fletore Markdown, mini tabelë llogaritëse, hartë mendore, Kanban, libër, kasafortë snippet-esh dhe lexues skedarësh RSS/Atom. Pa kërkesa rrjeti (CSP `connect-src 'none'`), pa telemetri; të dhënat qëndrojnë të pashifruara në `localStorage` me eksport/import JSON. Licenca: MIT (shihni skedarin LICENSE).
