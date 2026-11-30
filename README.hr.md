# Trusa fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.2.3 · **Posljednje ažuriranje:** 2026-11-22

**Status:** stabilna (2.1.0). Svi moduli su lokalni; podaci se pohranjuju nešifrirano u ovom pregledniku.

**Izvan mreže:** da, potpuno. Nema nikakvih mrežnih zahtjeva (CSP `connect-src 'none'`); RSS/Atom čitač čita učitani ili zalijepljeni XML, ne preuzima izvore.

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Alatni set od 16 malih alata u jednoj HTML datoteci: regex, JSON, diff, hash, lozinke, podmreže, bilješke, proračunska tablica, Kanban i drugo. Radi lokalno u pregledniku, bez računa.

**Uživo:** https://chiuta.github.io/Trusa-fara-frontiere/

![Snimka zaslona](screenshot.en.png)

## Što je to

Skup malih modula, napisanih od nule, inspiriranih osnovnom funkcionalnošću nekih kategorija aplikacija iz kataloga YunoHost (razvoj, ured, uslužni programi, sistemski alati, produktivnost, čitanje). Nije rekonstrukcija tih aplikacija i nije povezan s YunoHostom; aplikacije koje ovise o poslužitelju (chat, sinkronizacija, društvene mreže) nemaju ekvivalent u lokalnoj datoteci.

## Značajke

Provjereno u kodu i testirano u headless Chromiumu:
- **Lanci transformacija (2.0)**: kombinirajte korake (trim, velika/mala slova, sortiranje/uklanjanje duplikata/praznih redaka, regex zamjena ili izdvajanje, prefiks/sufiks, slug, Base64/URL/Hex/HTML, JSON pretty/minify, SHA hash) u jedan tok; vidite rezultat nakon svakog koraka, pokrenite lanac u načinu **batch** (svaki redak zasebno), spremite imenovane lance (`chains`, uključeni u izvoz/uvoz), krenite od 4 predloška i podijelite lanac kao JSON. Sve je lokalno; korak koji ne uspije se prijavljuje, ali nikad ne ruši stranicu.
- **Regex Lab**: istaknuta podudaranja, grupe (uključujući imenovane), zastavice g/i/m/s/u, pregled zamjene (`$1`, `$<name>`, `$&`, `$$`, `` $` ``, `$'`); radi u Workeru s ograničenjem od 1,5 s, tako da uzorak s katastrofalnim backtrackingom ne može zamrznuti stranicu.
- **JSON Lab**: validacija, formatiranje (2/4 razmaka/tab), minifikacija, rekurzivno sortiranje ključeva, pretraživanje po putanji (`a.b[0].c`) i pretvorba popisa objekata → CSV.
- **Diff Viewer**: diff po recima (LCS), s istaknutim promijenjenim riječima u parovima izmijenjenih redaka, uz ograničenje veličine.
- **Hash & Encoding Lab**: SHA-1/256/384/512 i HMAC s ključem (Web Crypto), provjera poznatog hasha, Base64 (UTF-8), URL-kodiranje, hex.
- **Inspektor datoteka**: metapodaci, pregled slike, statistika teksta, SHA-256, sve lokalno.
- **Generator lozinki**: lozinka sastavljena od znakova i frazna lozinka od 150 riječi, uz `crypto.getRandomValues` (bez povratka na `Math.random`) i procjenu entropije.
- **Kalkulator IPv4/CIDR podmreža**, **Pretvarač jedinica** (duljina, masa, volumen, podaci, temperatura).
- **Markdown bilježnica** (podskup: naslovi, popisi s grafičkim oznakama i numerirani popisi, citati, vodoravna crta, tablice s `|`, kod, http/https/mailto poveznice; „Export .md“ preuzima odabranu bilješku), **Mini proračunska tablica** (8×20, SUM/AVG/MIN/MAX/COUNT; „Export CSV“ s izračunatim vrijednostima i „Import CSV“ sa zarezom, točkom sa zarezom ili tabulatorom kao razdjelnikom), **Mentalna mapa** (miš, dodir, tipkovnica), **Kanban ploča**, **Financijska knjiga**, **Trezor isječaka**.
- **RSS/Atom čitač** za učitane ili zalijepljene XML datoteke (ne preuzima izvore).
- JSON izvoz/uvoz svih lokalnih podataka; dnevna/noćna tema.

## 16 modula (navedeno prema kodu)

Pregled je spominjao 15 modula; kod registrira **16** (16. modul, Lanci transformacija, stigao je u verziji 2.0.0).

| # | Modul | Kategorija |
|---|---|---|
| 1 | Regex Lab | razvoj |
| 2 | JSON Lab | razvoj |
| 3 | Diff Viewer | razvoj |
| 4 | Hash & Encoding Lab | razvoj |
| 5 | Lanci transformacija | razvoj |
| 6 | Markdown bilježnica | ured |
| 7 | Mini proračunska tablica | ured |
| 8 | Mentalna mapa | ured |
| 9 | Inspektor datoteka | mali uslužni programi |
| 10 | Pretvarač jedinica | mali uslužni programi |
| 11 | Trezor isječaka | mali uslužni programi |
| 12 | Kalkulator podmreža | sistemski alati |
| 13 | Kanban ploča | produktivnost |
| 14 | Knjiga | produktivnost |
| 15 | RSS/Atom čitač | čitanje |
| 16 | Generator lozinki | sinkronizacija |

Isti se popis nalazi u aplikaciji, pod „about & sources“.

## Korisnički vodič

1. Odaberite modul iz izbornika slijeva (na telefonu, gumb ☰).
2. Unesite podatke u polja modula; rezultati se ažuriraju odmah (u Diffu i Passwords pritišće se gumb).
3. Bilješke, proračunska tablica, mentalna mapa, Kanban, knjiga i isječci spremaju se automatski u pregledniku.
4. Za sigurnosnu kopiju pritisnite „export data“ (preuzima JSON datoteku); „import data“ je ponovno učitava i nakon potvrde zamjenjuje podatke modula pronađenih u datoteci.
5. „about & sources“ objašnjava projekt i njegova ograničenja.

## Privatnost i mreža

- Aplikacija ne šalje nikakve mrežne zahtjeve: CSP stranice ima `connect-src 'none'` i `script-src` prema SHA-256 hashu (bez `'unsafe-inline'`), bez vanjskih skripti, fontova ili slika. Nema telemetrije, računa ni kolačića.
- Pohrana: `localStorage`, ključevi s prefiksom `trusa-fara-frontiere.` (`notebook`, `spreadsheet`, `mindmap`, `kanban`, `ledger`, `paste`), **nešifrirano**. Ako je pohrana blokirana (privatni način), aplikacija radi, ali prikazuje upozorenje da se podaci ne čuvaju.
- Vanjski poslužitelji: nijedan, osim poveznice na github.com/YunoHost/apps u dijaloškom okviru „about“ (otvara se samo ako je pritisnete, s `noopener noreferrer`) i poveznica u bilješkama/izvorima koje sami pritisnete.
- Dopuštenja preglednika: nijedno. Datoteke koje odaberete ostaju u pregledniku. Koriste se Worker iz Bloba (Regex Lab) i međuspremnik (gumbi „Copy“).

## Ograničenja i upozorenja

- Podaci u `localStorage` gube se ako obrišete podatke web-mjesta ili promijenite preglednik/uređaj; povremeno izvozite. Dvije istodobno otvorene kartice mogu prepisati jedna drugu.
- Ne čuvajte lozinke, ključeve ni osjetljive podatke u bilježnici, proračunskoj tablici ili trezoru: pohranjeni su kao običan tekst u pregledniku.
- Lozinke se generiraju lokalno, ali ne jamče prisutnost svake vrste znakova. Frazna lozinka koristi mali popis (150 riječi, ≈7,2 bita/riječ): za sve važno koristite 10–12 riječi. Brzi SHA hashevi nisu prikladni za pohranu lozinki; SHA-1 je zastario.
- Proračunska tablica i Markdown jednostavni su podskupovi i ne zamjenjuju potpune programe. Financijska knjiga je jednostavno osobno vođenje evidencije, a ne računovodstveni softver, i ne navodi valutu.
- Cijeli brojevi iznad 2^53 gube preciznost u JSON Labu (ograničenje JavaScripta). Diff odbija vrlo velike tekstove.
- Mape i moduli testirani su u Chromiumu; ostali preglednici nisu testirani.

## Lokalno pokretanje / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku; nema ovisnosti. Za lokalni poslužitelj: `python3 -m http.server`.

## Povijest / Popis promjena


### 2.0.1 — 2026-10-27

Samo tekst: popis 16 modula (prema kodu) u aplikaciji i u README-u, retci Status / Offline. Vidi CHANGELOG.md.
### 1.2.7 — 2026-10-23
- Markdown bilježnica: URL-ovi koji sadrže `*` ili `` ` `` više se ne kvare (poveznice se izdvajaju prije formatiranja).

### 1.2.6 — 2026-10-23

- Ključevi lokalne pohrane sada koriste prefiks `trusa-fara-frontiere.` (`FFF.store.migrate` pri pokretanju, prije svakog čitanja): postojeći podaci čuvaju se automatski, a stare sigurnosne kopije `.fff.json` i dalje se mogu uvesti.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: dodirne površine i minimalna veličina teksta

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 sa 600 000 iteracija, zaštita od clickjackinga.

### 1.2.1 — 2026-10-22
- Ispravci prijevoda: naslov stranice i meta oznake prate jezik sučelja; primjeri teksta u Regex Labu i bilježnici sada su prevedeni.

### 1.1.0 — 2026-10-14
- Sigurnosna kopija i označavanje podataka (fff-kit).

### 1.0.0 — 12. listopada 2026.
- Verzija i datum posljednjeg ažuriranja prikazuju se u aplikaciji (prozor „about & sources“).

### 11.10.2026 (treće ažuriranje) — 11. listopada 2026.
- Regex Lab: pregled zamjene (izgrađen od podudaranja pronađenih u Workeru, pa zadržava ograničenje od 1,5 s), imenovane grupe i zastavica `u`.
- JSON Lab: pretraživanje po putanji i popis objekata → CSV. Diff Viewer: promijenjene riječi ističu se unutar izmijenjenih redaka. Hash & Encoding Lab: HMAC s ključem i provjera poznatog hasha.

### 11.10.2026 (drugo ažuriranje) — 11. listopada 2026.
- Sigurnost: `script-src` u CSP-u koristi SHA-256 hash umjesto `'unsafe-inline'`.
- Bilježnica: Markdown tablice, numerirani popisi, vodoravna crta i „Export .md“. Proračunska tablica: „Export CSV“ (sa zaštitom od formula u drugim programima: tekstualne vrijednosti koje počinju s `=`, `+`, `-`, `@` dobivaju apostrof) i „Import CSV“ (najviše 8 stupaca × 20 redaka, uz potvrdu).
- Stil ispisa: ispisuje se samo trenutni modul, na bijeloj pozadini.

### 11.10.2026 — 11. listopada 2026.
- Rutinska provjera 11.10.2026.: axe bez povreda pri 1280 i 360 px, bez pogrešaka u konzoli; bez promjena koda.

## Licencija

MIT — vidi datoteku LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Izrađeno uz Claude (Anthropic) na zahtjev autora.

## Sažetak

Trusa fără frontiere („Alatni set bez granica“) je alatni set od 16 malih alata za rad izvan mreže, u jednoj datoteci i na rumunjskom jeziku: ispitivač regexa (Worker s vremenskim ograničenjem), JSON, diff, hash/kodiranje, inspektor datoteka, CSPRNG generator lozinki i frazne lozinke, kalkulator podmreža, pretvarač jedinica, Markdown bilježnica, mini proračunska tablica, mentalna mapa, Kanban, knjiga, trezor isječaka i čitač RSS/Atom datoteka. Bez mrežnih zahtjeva (CSP `connect-src 'none'`), bez telemetrije; podaci ostaju nešifrirani u `localStorage` uz JSON izvoz/uvoz. Licencija: MIT (vidi datoteku LICENSE).
