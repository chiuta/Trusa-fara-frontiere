# Trusa fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.2.3 · **Poslední aktualizace:** 2026-11-22

**Stav:** stabilní (2.1.0). Všechny moduly jsou lokální; data se v tomto prohlížeči ukládají nešifrovaně.

**Offline:** ano, úplně. Žádné síťové požadavky (CSP `connect-src 'none'`); čtečka RSS/Atom čte nahrané nebo vložené XML, kanály nestahuje.

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Sada 16 malých nástrojů v jediném souboru HTML: regex, JSON, diff, hash, hesla, podsítě, poznámky, tabulkový procesor, Kanban a další. Běží lokálně v prohlížeči, bez účtu.

**Naživo:** https://chiuta.github.io/Trusa-fara-frontiere/

![Snímek obrazovky](screenshot.en.png)

## Co to je

Sada malých modulů napsaných od nuly, inspirovaných základní funkcionalitou některých kategorií aplikací z katalogu YunoHost (vývoj, kancelář, utility, systémové nástroje, produktivita, čtení). Není to rekonstrukce těchto aplikací a není s YunoHost nijak spojena; aplikace závislé na serveru (chat, synchronizace, sociální sítě) nemají v lokálním souboru ekvivalent.

## Funkce

Ověřeno v kódu a otestováno v headless Chromiu:
- **Řetězce transformací (2.0)**: spojte kroky (trim, velikost písmen, řazení/odstranění duplicit/prázdných řádků, nahrazení nebo extrakce pomocí regexu, prefix/sufix, slug, Base64/URL/Hex/HTML, JSON pretty/minify, SHA hash) do jednoho toku; po každém kroku uvidíte výsledek, řetězec spustíte v režimu **batch** (každý řádek zvlášť), uložíte pojmenované řetězce (`chains`, zahrnuté v exportu/importu), začnete ze 4 šablon a řetězec sdílíte jako JSON. Vše lokálně; selhávající krok se ohlásí, nikdy nerozbije stránku.
- **Regex Lab**: zvýrazněné shody, skupiny (včetně pojmenovaných), příznaky g/i/m/s/u, náhled nahrazení (`$1`, `$<name>`, `$&`, `$$`, `` $` ``, `$'`); běží ve Workeru s limitem 1,5 s, takže vzor s katastrofickým backtrackingem nemůže stránku zamrazit.
- **JSON Lab**: validace, formátování (2/4 mezery/tab), minifikace, rekurzivní řazení klíčů, hledání podle cesty (`a.b[0].c`) a převod seznamu objektů → CSV.
- **Diff Viewer**: řádkový diff (LCS), se zvýrazněnými změněnými slovy v párech upravených řádků, s limitem velikosti.
- **Hash & Encoding Lab**: SHA-1/256/384/512 a HMAC s klíčem (Web Crypto), ověření známého hashe, Base64 (UTF-8), URL kódování, hex.
- **Inspektor souborů**: metadata, náhled obrázku, statistiky textu, SHA-256, vše lokálně.
- **Generátor hesel**: heslo ze znaků a heslová fráze ze 150 slov, s `crypto.getRandomValues` (bez záložního použití `Math.random`) a odhadem entropie.
- **Kalkulačka podsítí IPv4/CIDR**, **Převodník jednotek** (délka, hmotnost, objem, data, teplota).
- **Markdown zápisník** (podmnožina: nadpisy, odrážkové a číslované seznamy, citace, vodorovná čára, tabulky s `|`, kód, odkazy http/https/mailto; „Export .md“ stáhne vybranou poznámku), **Mini tabulkový procesor** (8×20, SUM/AVG/MIN/MAX/COUNT; „Export CSV“ s vypočtenými hodnotami a „Import CSV“ s oddělovačem čárka, středník nebo tabulátor), **Myšlenková mapa** (myš, dotyk, klávesnice), **Kanbanová tabule**, **Finanční kniha**, **Trezor úryvků**.
- **Čtečka RSS/Atom** pro nahrané nebo vložené soubory XML (kanály nestahuje).
- Export/import všech lokálních dat v JSON; denní/noční motiv.

## 16 modulů (vypsáno podle kódu)

Recenze zmiňovala 15 modulů; kód registruje **16** (16., Řetězce transformací, přibyl ve verzi 2.0.0).

| # | Modul | Kategorie |
|---|---|---|
| 1 | Regex Lab | vývoj |
| 2 | JSON Lab | vývoj |
| 3 | Diff Viewer | vývoj |
| 4 | Hash & Encoding Lab | vývoj |
| 5 | Řetězce transformací | vývoj |
| 6 | Markdown zápisník | kancelář |
| 7 | Mini tabulkový procesor | kancelář |
| 8 | Myšlenková mapa | kancelář |
| 9 | Inspektor souborů | malé utility |
| 10 | Převodník jednotek | malé utility |
| 11 | Trezor úryvků | malé utility |
| 12 | Kalkulačka podsítí | systémové nástroje |
| 13 | Kanbanová tabule | produktivita |
| 14 | Kniha | produktivita |
| 15 | Čtečka RSS/Atom | čtení |
| 16 | Generátor hesel | synchronizace |

Stejný seznam je v aplikaci, pod „about & sources“.

## Uživatelská příručka

1. Vyberte modul v nabídce vlevo (na telefonu tlačítkem ☰).
2. Zadejte data do polí modulu; výsledky se aktualizují okamžitě (v Diff a Passwords stisknete tlačítko).
3. Poznámky, tabulka, myšlenková mapa, Kanban, kniha a úryvky se ukládají automaticky v prohlížeči.
4. Pro zálohu stiskněte „export data“ (stáhne soubor JSON); „import data“ jej znovu načte a po potvrzení nahradí data modulů nalezených v souboru.
5. „about & sources“ vysvětluje projekt a jeho omezení.

## Soukromí a síť

- Aplikace nevytváří žádné síťové požadavky: CSP stránky má `connect-src 'none'` a `script-src` podle hashe SHA-256 (bez `'unsafe-inline'`), bez externích skriptů, písem nebo obrázků. Žádná telemetrie, účet ani cookies.
- Úložiště: `localStorage`, klíče s prefixem `trusa-fara-frontiere.` (`notebook`, `spreadsheet`, `mindmap`, `kanban`, `ledger`, `paste`), **nešifrovaně**. Pokud je úložiště blokováno (anonymní režim), aplikace funguje, ale zobrazí upozornění, že data nejsou uchována.
- Externí hostitelé: žádní, kromě odkazu na github.com/YunoHost/apps v dialogu „about“ (otevře se, jen když na něj kliknete, s `noopener noreferrer`) a odkazů v poznámkách/kanálech, na které kliknete sami.
- Oprávnění prohlížeče: žádná. Soubory, které vyberete, zůstávají v prohlížeči. Používá se Worker z Blobu (Regex Lab) a schránka (tlačítka „Copy“).

## Omezení a upozornění

- Data v `localStorage` se ztratí, pokud vymažete data webu nebo změníte prohlížeč/zařízení; pravidelně exportujte. Dvě současně otevřené karty se mohou navzájem přepsat.
- Neukládejte hesla, klíče ani citlivá data do zápisníku, tabulky nebo trezoru: v prohlížeči jsou uložena jako prostý text.
- Hesla se generují lokálně, ale nezaručují přítomnost každého typu znaku. Heslová fráze používá malý seznam (150 slov, ≈7,2 bitu/slovo): pro cokoli důležitého použijte 10–12 slov. Rychlé hashe SHA se nehodí k ukládání hesel; SHA-1 je zastaralý.
- Tabulka a Markdown jsou jednoduché podmnožiny a nenahrazují plnohodnotné programy. Finanční kniha je jednoduchá osobní evidence, ne účetní software, a neurčuje měnu.
- Celá čísla nad 2^53 ztrácejí v JSON Lab přesnost (limit JavaScriptu). Diff odmítá velmi velké texty.
- Mapy a moduly byly testovány v Chromiu; jiné prohlížeče testovány nebyly.

## Lokální spuštění / offline

Stáhněte `index.html` a otevřete jej v prohlížeči; nemá žádné závislosti. Pro lokální server: `python3 -m http.server`.

## Historie / Seznam změn


### 2.0.1 — 2026-10-27

Pouze text: seznam 16 modulů (podle kódu) v aplikaci a v README, řádky Status / Offline. Viz CHANGELOG.md.
### 1.2.7 — 2026-10-23
- Markdown zápisník: URL obsahující `*` nebo `` ` `` se již nekomolí (odkazy se extrahují před formátováním).

### 1.2.6 — 2026-10-23

- Klíče lokálního úložiště nyní používají prefix `trusa-fara-frontiere.` (`FFF.store.migrate` při spuštění, před jakýmkoli čtením): stávající data se zachovají automaticky a staré zálohy `.fff.json` lze stále importovat.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: dotykové plochy a minimální velikost textu

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 s 600 000 iteracemi, ochrana proti clickjackingu.

### 1.2.1 — 2026-10-22
- Opravy překladu: titulek stránky a meta značky se řídí jazykem rozhraní; ukázkové texty Regex Lab a zápisníku jsou nyní přeloženy.

### 1.1.0 — 2026-10-14
- Záloha a označování dat (fff-kit).

### 1.0.0 — 12. října 2026
- Verze a datum poslední aktualizace se zobrazují v aplikaci (okno „about & sources“).

### 11.10.2026 (třetí aktualizace) — 11. října 2026
- Regex Lab: náhled nahrazení (sestavený ze shod nalezených ve Workeru, takže zachovává limit 1,5 s), pojmenované skupiny a příznak `u`.
- JSON Lab: hledání podle cesty a seznam objektů → CSV. Diff Viewer: změněná slova se zvýrazní uvnitř upravených řádků. Hash & Encoding Lab: HMAC s klíčem a ověření známého hashe.

### 11.10.2026 (druhá aktualizace) — 11. října 2026
- Zabezpečení: `script-src` v CSP používá hash SHA-256 místo `'unsafe-inline'`.
- Zápisník: tabulky Markdown, číslované seznamy, vodorovná čára a „Export .md“. Tabulkový procesor: „Export CSV“ (s ochranou proti vzorcům v jiných programech: textové hodnoty začínající `=`, `+`, `-`, `@` dostanou apostrof) a „Import CSV“ (max. 8 sloupců × 20 řádků, s potvrzením).
- Styl tisku: tiskne se pouze aktuální modul, na bílém pozadí.

### 11.10.2026 — 11. října 2026
- Rutinní kontrola 11.10.2026: axe bez porušení při 1280 a 360 px, žádné chyby v konzoli; žádné změny kódu.

## Licence

MIT — viz soubor LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Vytvořeno s Claude (Anthropic) na žádost autora.

## Shrnutí

Trusa fără frontiere („Sada nástrojů bez hranic“) je jednosouborová sada 16 malých offline nástrojů v rumunštině: tester regexů (Worker s časovým limitem), JSON, diff, hash/kódování, inspektor souborů, generátor hesel a heslových frází CSPRNG, kalkulačka podsítí, převodník jednotek, Markdown zápisník, mini tabulkový procesor, myšlenková mapa, Kanban, kniha, trezor úryvků a čtečka souborů RSS/Atom. Žádné síťové požadavky (CSP `connect-src 'none'`), žádná telemetrie; data zůstávají nešifrovaně v `localStorage` s exportem/importem JSON. Licence: MIT (viz soubor LICENSE).
