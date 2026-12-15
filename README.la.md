# Trusa fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.2.3 · **Ultima renovatio:** 2026-11-22

**Status:** stabilis (2.1.0). Omnia moduli localia sunt; data in hoc navigatro non cryptata servantur.

**Sine rete:** ita, plene. Nullae omnino petitiones retis (CSP `connect-src 'none'`); lector RSS/Atom XML impositum vel inlitum legit, fontes non deponit.

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Instrumentarium XVI instrumentorum parvorum in uno tabulario HTML: regex, JSON, diff, hash, tesserae, subreticulum, notae, tabula calculatoria, Kanban et plura. In navigatro localiter operatur, sine ratione.

**In vivo:** https://chiuta.github.io/Trusa-fara-frontiere/

![Imago tegumenti](screenshot.en.png)

## Quid sit

Series modulorum parvorum, de integro scriptorum, ex praecipua functione quarundam categoriarum applicationum catalogi YunoHost inspiratorum (dev, officium, utilia, instrumenta systematis, productivitas, lectio). Non est horum applicationum reconstructio neque cum YunoHost coniungitur; applicationes quae a servo pendent (colloquium, synchronizatio, retia socialia) in tabulario locali nihil simile habent.

## Facultates

In codice verificatae et in Chromium sine interfacie (headless) probatae:
- **Catenae transformationis (2.0)**: gradus coniunge (trim, maiusculae/minusculae, ordinatio/deletio duplorum/linearum vacuarum, substitutio vel extractio per regex, praefixum/suffixum, slug, Base64/URL/Hex/HTML, JSON pretty/minify, hash SHA) in unum fluxum; resultatum post singulos gradus vide, catenam modo **batch** (singulas lineas separatim) age, catenas nominatas serva (`chains`, in exportationem/importationem inclusae), ex 4 exemplaribus incipe et catenam ut JSON communica. Omnia localia; gradus deficiens nuntiatur, paginam numquam frangit.
- **Regex Lab**: congruentiae illustratae, greges (etiam nominati), vexilla g/i/m/s/u, praevisio substitutionis (`$1`, `$<name>`, `$&`, `$$`, `` $` ``, `$'`); in Worker cum limite 1.5 s exsequitur, ne exemplar cum backtracking catastrophico paginam congelet.
- **JSON Lab**: validatio, formatio (2/4 spatia/tab), minificatio, ordinatio clavium recursiva, quaestio per viam (`a.b[0].c`) et conversio indicis obiectorum → CSV.
- **Diff Viewer**: diff linearum (LCS), cum verbis mutatis in paribus linearum modificatarum illustratis, cum limite magnitudinis.
- **Hash & Encoding Lab**: SHA-1/256/384/512 et HMAC cum clave (Web Crypto), verificatio hash noti, Base64 (UTF-8), URL-encode, hex.
- **Inspector tabulariorum**: metadata, praevisio imaginis, statistica textus, SHA-256, omnia localia.
- **Generator tesserarum**: tessera ex signis et tessera-locutio (passphrase) ex CL verbis, cum `crypto.getRandomValues` (sine recursu ad `Math.random`) et aestimatione entropiae.
- **Calculator subreticuli IPv4/CIDR**, **Conversor unitatum** (longitudo, massa, volumen, data, temperatura).
- **Codex Markdown** (pars: tituli, indices cum punctis et numerati, citationes, linea horizontalis, tabulae cum `|`, codex, nexus http/https/mailto; "Export .md" notam electam deponit), **Tabula calculatoria minima** (8×20, SUM/AVG/MIN/MAX/COUNT; "Export CSV" cum valoribus computatis et "Import CSV" cum separatore comma, semicolon vel tab), **Mappa mentis** (mus, tactus, claviatura), **Tabula Kanban**, **Liber rationum pecuniariarum**, **Thesaurus snippetorum**.
- **Lector RSS/Atom** pro tabulariis XML impositis vel inlitis (fontes non deponit).
- Exportatio/importatio JSON omnium datorum localium; thema diurnum/nocturnum.

## Moduli XVI (ex codice enumerati)

Recensio XV modulos memorabat; codex **XVI** registrat (sextus decimus, Catenae transformationis, in 2.0.0 advenit).

| # | Modulus | Categoria |
|---|---|---|
| 1 | Regex Lab | dev |
| 2 | JSON Lab | dev |
| 3 | Diff Viewer | dev |
| 4 | Hash & Encoding Lab | dev |
| 5 | Catenae transformationis | dev |
| 6 | Codex Markdown | officium |
| 7 | Tabula calculatoria minima | officium |
| 8 | Mappa mentis | officium |
| 9 | Inspector tabulariorum | utilia parva |
| 10 | Conversor unitatum | utilia parva |
| 11 | Thesaurus snippetorum | utilia parva |
| 12 | Calculator subreticuli | instrumenta systematis |
| 13 | Tabula Kanban | productivitas |
| 14 | Liber rationum | productivitas |
| 15 | Lector RSS/Atom | lectio |
| 16 | Generator tesserarum | synchronizatio |

Idem index in applicatione est, sub "de opere & fontes".

## Manuale usus

1. Modulum ex indice sinistro elige (in telephono, bulla ☰).
2. Data in campis moduli insere; eventa statim renovantur (in Diff et Tesseris bullam premis).
3. Notae, tabula calculatoria, mappa mentis, Kanban, liber rationum et snippeta automatice in navigatro servantur.
4. Pro exemplari subsidiario preme "exporta data" (tabularium JSON deponit); "importa data" id rursus onerat et data modulorum in tabulario repertorum substituit, post confirmationem.
5. "de opere & fontes" opus eiusque fines explicat.

## Secretum et rete

- Applicatio nullam petitionem retis facit: CSP paginae habet `connect-src 'none'` et `script-src` per hash SHA-256 (sine `'unsafe-inline'`), sine scriptis, fontibus vel imaginibus externis. Telemetria, ratio vel crustula non sunt.
- Repositio: `localStorage`, claves cum praefixo `trusa-fara-frontiere.` (`notebook`, `spreadsheet`, `mindmap`, `kanban`, `ledger`, `paste`), **non cryptatae**. Si repositio impeditur (modus privatus), applicatio operatur sed monitum ostendit data non servari.
- Hospites externi: nulli, praeter nexum ad github.com/YunoHost/apps in dialogo "de opere" (aperitur solum si premitur, cum `noopener noreferrer`) et nexus in notis/fontibus quos ipse premis.
- Permissiones navigatri: nullae. Tabularia quae eligis in navigatro manent. Worker ex Blob (Regex Lab) et area transcriptionis (bullae "Exscribe") adhibentur.

## Fines et monita

- Data in `localStorage` pereunt si data situs delentur vel navigator/instrumentum mutatur; periodice exporta. Duae tabulae simul apertae se invicem superscribere possunt.
- Noli tesseras, claves vel data sensibilia in Codice, tabula calculatoria vel Thesauro servare: in navigatro ut textus simplex servantur.
- Tesserae localiter generantur, sed praesentiam cuiusque generis signorum non praestant. Tessera-locutio indice parvo utitur (CL verba, ≈7.2 bit/verbum): pro re gravi X–XII verba adhibe. Hash SHA celeres ad tesseras servandas non conveniunt; SHA-1 improbatur.
- Tabula calculatoria et Markdown partes simplices sunt nec programmata plena substituunt. Liber rationum pecuniariarum simplex est tabulatio personalis, non programma rationarium, nec monetam specificat.
- Numeri integri supra 2^53 accurationem in JSON Lab amittunt (limes JavaScript). Diff textus permagnos recusat.
- Mappae et moduli in Chromium probati sunt; alii navigatores non probati sunt.

## Localiter / sine rete currere

Depone `index.html` et in navigatro aperi; nullas dependentias habet. Pro servo locali: `python3 -m http.server`.

## Historia / Changelog


### 2.0.1 — 2026-10-27

Textus solus: index XVI modulorum (ex codice) in applicatione et in README, lineae Status / Sine rete. Vide CHANGELOG.md.
### 1.2.7 — 2026-10-23
- Codex Markdown: URL quae `*` vel `` ` `` continent non iam corrumpuntur (nexus ante formationem extrahuntur).

### 1.2.6 — 2026-10-23

- Claves repositionis localis nunc praefixo `trusa-fara-frontiere.` utuntur (`FFF.store.migrate` in initio, ante omnem lectionem): data exstantia automatice servantur, et exemplaria vetera `.fff.json` adhuc importari possunt.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: scopi tactus et magnitudo textus minima

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600,000 iterationes, tutela contra clickjacking.

### 1.2.1 — 2026-10-22
- Correctiones translationis: titulus paginae et meta-tabellae linguam interfaciei sequuntur; textus exempli Regex Lab et Codicis nunc translati sunt.

### 1.1.0 — 2026-10-14
- Exemplar subsidiarium et notatio datorum (fff-kit).

### 1.0.0 — 12 Octobris 2026
- Versio et dies ultimae renovationis in applicatione ostenduntur (fenestra "de opere & fontes").

### 11.10.2026 (tertia renovatio) — 11 Octobris 2026
- Regex Lab: praevisio substitutionis (ex congruentiis in Worker inventis constructa, itaque limitem 1.5 s servat), greges nominati et vexillum `u`.
- JSON Lab: quaestio per viam et index obiectorum → CSV. Diff Viewer: verba mutata intra lineas modificatas illustrantur. Hash & Encoding Lab: HMAC cum clave et verificatio hash noti.

### 11.10.2026 (secunda renovatio) — 11 Octobris 2026
- Securitas: `script-src` in CSP hash SHA-256 pro `'unsafe-inline'` adhibet.
- Codex: tabulae Markdown, indices numerati, linea horizontalis et "Export .md". Tabula calculatoria: "Export CSV" (cum tutela contra formulas in aliis programmatibus: valores textus a `=`, `+`, `-`, `@` incipientes apostrophum accipiunt) et "Import CSV" (max. 8 columnae × 20 versus, cum confirmatione).
- Stilus impressionis: solus modulus currens imprimitur, in fundo albo.

### 11.10.2026 — 11 Octobris 2026
- Probatio ordinaria die 11.10.2026: axe sine violationibus ad 1280 et 360 px, nullae errores consolae; nullae mutationes codicis.

## Licentia

MIT — vide tabularium LICENSE.

## Auctor

Alexio — Alexandru-Ionuț Chiuță, contactus: alexio@trom.tf. Cum Claude (Anthropic) ad petitionem auctoris constructum.

## Summarium

Trusa fără frontiere ("Instrumentarium sine finibus") est instrumentarium unius tabularii, lingua Romena, XVI instrumentorum parvorum sine rete: probator regex (Worker cum limite temporis), JSON, diff, hash/codificatio, inspector tabulariorum, generator tesserarum et tessera-locutionum CSPRNG, calculator subreticuli, conversor unitatum, codex Markdown, tabula calculatoria minima, mappa mentis, Kanban, liber rationum, thesaurus snippetorum et lector tabulariorum RSS/Atom. Nullae petitiones retis (CSP `connect-src 'none'`), nulla telemetria; data non cryptata in `localStorage` manent cum exportatione/importatione JSON. Licentia: MIT (vide tabularium LICENSE).
