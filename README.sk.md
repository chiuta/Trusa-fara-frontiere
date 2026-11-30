# Trusa fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.2.3 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná (2.1.0). Všetky moduly sú lokálne; údaje sa v tomto prehliadači ukladajú nezašifrované.

**Offline:** áno, úplne. Žiadne sieťové požiadavky (CSP `connect-src 'none'`); čítačka RSS/Atom číta nahraný alebo vložený XML, kanály nesťahuje.

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Súprava 16 malých nástrojov v jedinom súbore HTML: regex, JSON, diff, haš, heslá, podsiete, poznámky, tabuľkový kalkulátor, Kanban a ďalšie. Beží lokálne v prehliadači, bez účtu.

**Naživo:** https://chiuta.github.io/Trusa-fara-frontiere/

![Snímka obrazovky](screenshot.en.png)

## Čo to je

Súbor malých modulov napísaných od nuly, inšpirovaných základnou funkcionalitou niektorých kategórií aplikácií z katalógu YunoHost (vývoj, kancelária, pomôcky, systémové nástroje, produktivita, čítanie). Nie je to rekonštrukcia týchto aplikácií a nie je s YunoHost nijako spojený; aplikácie závislé od servera (chat, synchronizácia, sociálne siete) nemajú v lokálnom súbore ekvivalent.

## Funkcie

Overené v kóde a otestované v headless Chromium:
- **Reťazce transformácií (2.0)**: kombinujte kroky (orezanie, veľkosť písmen, triedenie/odstránenie duplicít/prázdne riadky, náhrada alebo extrakcia regexom, predpona/prípona, slug, Base64/URL/Hex/HTML, JSON pretty/minify, haš SHA) do jedného toku; po každom kroku vidíte výsledok, reťazec spustíte v **dávkovom** režime (každý riadok osobitne), môžete ukladať pomenované reťazce (`chains`, súčasť exportu/importu), začať zo 4 šablón a zdieľať reťazec ako JSON. Všetko lokálne; krok, ktorý zlyhá, sa ohlási a nikdy nepokazí stránku.
- **Regex Lab**: zvýraznené zhody, skupiny (aj pomenované), príznaky g/i/m/s/u, náhľad nahradenia (`$1`, `$<name>`, `$&`, `$$`, `` $` ``, `$'`); beží vo Worker-i s limitom 1,5 s, takže vzor s katastrofickým backtrackingom nemôže zablokovať stránku.
- **JSON Lab**: validácia, formátovanie (2/4 medzery/tabulátor), minifikácia, rekurzívne zoradenie kľúčov, vyhľadávanie podľa cesty (`a.b[0].c`) a konverzia zoznamu objektov → CSV.
- **Diff Viewer**: riadkový diff (LCS) so zvýraznenými zmenenými slovami v dvojiciach zmenených riadkov, s limitom veľkosti.
- **Hash & Encoding Lab**: SHA-1/256/384/512 a HMAC s kľúčom (Web Crypto), overenie známeho haša, Base64 (UTF-8), URL-encode, hex.
- **Inšpektor súborov**: metadáta, náhľad obrázka, štatistiky textu, SHA-256, všetko lokálne.
- **Generátor hesiel**: heslo zo znakov a prístupová fráza zo 150 slov, s `crypto.getRandomValues` (bez návratu k `Math.random`) a odhadom entropie.
- **Kalkulačka podsietí IPv4/CIDR**, **Prevodník jednotiek** (dĺžka, hmotnosť, objem, dáta, teplota).
- **Zápisník Markdown** (podmnožina: nadpisy, odrážkové a číslované zoznamy, citácie, vodorovná čiara, tabuľky s `|`, kód, odkazy http/https/mailto; „Export .md” stiahne vybranú poznámku), **Mini tabuľka** (8×20, SUM/AVG/MIN/MAX/COUNT; „Export CSV” s vypočítanými hodnotami a „Import CSV” s oddeľovačom čiarka, bodkočiarka alebo tabulátor), **Myšlienková mapa** (myš, dotyk, klávesnica), **Tabuľa Kanban**, **Finančná kniha**, **Trezor úryvkov (snippet)**.
- **Čítačka RSS/Atom** pre nahrané alebo vložené súbory XML (kanály nesťahuje).
- Export/import všetkých lokálnych údajov v JSON; denná/nočná téma.

## 16 modulov (vypísaných z kódu)

Prehľad spomínal 15 modulov; kód registruje **16** (16., Reťazce transformácií, pribudol vo verzii 2.0.0).

| # | Modul | Kategória |
|---|---|---|
| 1 | Regex Lab | vývoj |
| 2 | JSON Lab | vývoj |
| 3 | Diff Viewer | vývoj |
| 4 | Hash & Encoding Lab | vývoj |
| 5 | Reťazce transformácií | vývoj |
| 6 | Zápisník Markdown | kancelária |
| 7 | Mini tabuľka | kancelária |
| 8 | Myšlienková mapa | kancelária |
| 9 | Inšpektor súborov | malé pomôcky |
| 10 | Prevodník jednotiek | malé pomôcky |
| 11 | Trezor úryvkov (snippet) | malé pomôcky |
| 12 | Kalkulačka podsietí | systémové nástroje |
| 13 | Tabuľa Kanban | produktivita |
| 14 | Kniha | produktivita |
| 15 | Čítačka RSS/Atom | čítanie |
| 16 | Generátor hesiel | synchronizácia |

Rovnaký zoznam je v aplikácii, v časti „about & sources”.

## Používateľská príručka

1. Vyberte modul v menu vľavo (v telefóne tlačidlom ☰).
2. Zadajte údaje do polí modulu; výsledky sa aktualizujú okamžite (v Diff a Heslách stlačíte tlačidlo).
3. Poznámky, tabuľka, myšlienková mapa, Kanban, kniha a úryvky sa ukladajú automaticky v prehliadači.
4. Pre zálohu stlačte „export data” (stiahne súbor JSON); „import data” ho znova načíta a po potvrdení nahradí údaje modulov nájdených v súbore.
5. „about & sources” vysvetľuje projekt a jeho obmedzenia.

## Súkromie a sieť

- Aplikácia nevykonáva žiadne sieťové požiadavky: CSP stránky má `connect-src 'none'` a `script-src` podľa haša SHA-256 (bez `'unsafe-inline'`), bez externých skriptov, písem či obrázkov. Žiadna telemetria, účet ani cookies.
- Úložisko: `localStorage`, kľúče s predponou `trusa-fara-frontiere.` (`notebook`, `spreadsheet`, `mindmap`, `kanban`, `ledger`, `paste`), **nezašifrované**. Ak je úložisko zablokované (súkromný režim), aplikácia funguje, ale zobrazí upozornenie, že údaje sa neuchovávajú.
- Externé hostitele: žiadne, okrem odkazu na github.com/YunoHost/apps v dialógu „about” (otvorí sa len po stlačení, s `noopener noreferrer`) a odkazov v poznámkach/kanáloch, na ktoré kliknete sami.
- Povolenia prehliadača: žiadne. Súbory, ktoré vyberiete, zostávajú v prehliadači. Používa sa Worker z Blob (Regex Lab) a schránka (tlačidlá „Copy”).

## Obmedzenia a upozornenia

- Údaje v `localStorage` sa stratia, ak vymažete údaje stránky alebo zmeníte prehliadač/zariadenie; pravidelne exportujte. Dve súčasne otvorené karty sa môžu navzájom prepísať.
- Neukladajte heslá, kľúče ani citlivé údaje do Zápisníka, tabuľky alebo Trezoru: v prehliadači sú uložené ako obyčajný text.
- Heslá sa generujú lokálne, ale nezaručujú prítomnosť každého typu znakov. Prístupová fráza používa malý zoznam (150 slov, ≈7,2 bitu/slovo): pre čokoľvek dôležité použite 10–12 slov. Rýchle haše SHA nie sú vhodné na ukladanie hesiel; SHA-1 je zastaraný.
- Tabuľka a Markdown sú jednoduché podmnožiny a nenahrádzajú plnohodnotné programy. Finančná kniha je jednoduchá osobná evidencia, nie účtovný softvér, a neuvádza menu.
- Celé čísla nad 2^53 strácajú v JSON Lab presnosť (limit JavaScriptu). Diff odmieta veľmi veľké texty.
- Mapy a moduly boli testované v Chromium; iné prehliadače testované neboli.

## Spustenie lokálne / offline

Stiahnite `index.html` a otvorte ho v prehliadači; nemá žiadne závislosti. Pre lokálny server: `python3 -m http.server`.

## História / Zoznam zmien


### 2.0.1 — 2026-10-27

Iba text: zoznam 16 modulov (z kódu) v aplikácii a v README, riadky Status / Offline. Pozri CHANGELOG.md.
### 1.2.7 — 2026-10-23
- Zápisník Markdown: URL obsahujúce `*` alebo `` ` `` sa už nekazia (odkazy sa extrahujú pred formátovaním).

### 1.2.6 — 2026-10-23

- Kľúče lokálneho úložiska majú teraz predponu `trusa-fara-frontiere.` (`FFF.store.migrate` pri štarte, pred akýmkoľvek čítaním): existujúce údaje sa zachovajú automaticky a staré zálohy `.fff.json` sa stále dajú importovať.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: dotykové ciele a minimálna veľkosť textu

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu.

### 1.2.1 — 2026-10-22
- Opravy prekladu: názov stránky a meta značky sledujú jazyk rozhrania; ukážkové texty Regex Lab a Zápisníka sú teraz preložené.

### 1.1.0 — 2026-10-14
- Zálohovanie a označovanie údajov (fff-kit).

### 1.0.0 — 12. októbra 2026
- Verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii (okno „about & sources”).

### 11.10.2026 (tretia aktualizácia) — 11. októbra 2026
- Regex Lab: náhľad nahradenia (zostavený zo zhôd nájdených vo Worker-i, takže zachováva limit 1,5 s), pomenované skupiny a príznak `u`.
- JSON Lab: vyhľadávanie podľa cesty a zoznam objektov → CSV. Diff Viewer: zmenené slová sú zvýraznené vo vnútri zmenených riadkov. Hash & Encoding Lab: HMAC s kľúčom a overenie známeho haša.

### 11.10.2026 (druhá aktualizácia) — 11. októbra 2026
- Bezpečnosť: `script-src` v CSP používa haš SHA-256 namiesto `'unsafe-inline'`.
- Zápisník: tabuľky Markdown, číslované zoznamy, vodorovná čiara a „Export .md”. Tabuľka: „Export CSV” (s ochranou pred vzorcami v iných programoch: textové hodnoty začínajúce `=`, `+`, `-`, `@` dostanú apostrof) a „Import CSV” (max. 8 stĺpcov × 20 riadkov, s potvrdením).
- Štýl tlače: tlačí sa len aktuálny modul, na bielom pozadí.

### 11.10.2026 — 11. októbra 2026
- Rutinná kontrola 11.10.2026: axe bez porušení pri 1280 a 360 px, bez chýb v konzole; bez zmien v kóde.

## Licencia

MIT — pozri súbor LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Vytvorené s Claude (Anthropic) na žiadosť autora.

## Zhrnutie

Trusa fără frontiere („Súprava bez hraníc”) je jednosúborová súprava 16 malých offline nástrojov v rumunčine: tester regulárnych výrazov (Worker s časovým limitom), JSON, diff, haš/kódovanie, inšpektor súborov, generátor hesiel a prístupových fráz na CSPRNG, kalkulačka podsietí, prevodník jednotiek, zápisník Markdown, mini tabuľka, myšlienková mapa, Kanban, kniha, trezor úryvkov a čítačka súborov RSS/Atom. Žiadne sieťové požiadavky (CSP `connect-src 'none'`), žiadna telemetria; údaje zostávajú nezašifrované v `localStorage` s exportom/importom JSON. Licencia: MIT (pozri súbor LICENSE).
