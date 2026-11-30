# Trusa fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.2.3 · **Ostatnia aktualizacja:** 2026-11-22

**Status:** stabilna (2.1.0). Wszystkie moduły są lokalne; dane są przechowywane bez szyfrowania w tej przeglądarce.

**Offline:** tak, w pełni. Żadnych żądań sieciowych (CSP `connect-src 'none'`); czytnik RSS/Atom czyta przesłany lub wklejony XML, nie pobiera kanałów.

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Zestaw 16 małych narzędzi w jednym pliku HTML: regex, JSON, diff, hash, hasła, podsieci, notatki, arkusz kalkulacyjny, Kanban i więcej. Działa lokalnie w przeglądarce, bez konta.

**Na żywo:** https://chiuta.github.io/Trusa-fara-frontiere/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

Zestaw małych modułów, napisanych od zera, zainspirowanych podstawową funkcjonalnością niektórych kategorii aplikacji z katalogu YunoHost (programowanie, biuro, narzędzia, narzędzia systemowe, produktywność, czytanie). Nie jest rekonstrukcją tych aplikacji i nie jest powiązany z YunoHost; aplikacje zależne od serwera (czat, synchronizacja, sieci społecznościowe) nie mają odpowiednika w pliku lokalnym.

## Funkcje

Zweryfikowane w kodzie i przetestowane w headless Chromium:
- **Łańcuchy transformacji (2.0)**: łącz kroki (trim, wielkość liter, sortowanie/usuwanie duplikatów/pustych linii, zamiana lub wyodrębnianie regexem, prefiks/sufiks, slug, Base64/URL/Hex/HTML, JSON pretty/minify, hash SHA) w jeden przepływ; zobacz wynik po każdym kroku, uruchom łańcuch w trybie **batch** (każda linia osobno), zapisuj nazwane łańcuchy (`chains`, uwzględnione w eksporcie/imporcie), zacznij od 4 szablonów i udostępnij łańcuch jako JSON. Wszystko lokalnie; krok, który się nie powiedzie, jest zgłaszany i nigdy nie psuje strony.
- **Regex Lab**: podświetlone dopasowania, grupy (także nazwane), flagi g/i/m/s/u, podgląd zamiany (`$1`, `$<name>`, `$&`, `$$`, `` $` ``, `$'`); działa w Workerze z limitem 1,5 s, więc wzorzec z katastrofalnym backtrackingiem nie może zawiesić strony.
- **JSON Lab**: walidacja, formatowanie (2/4 spacje/tab), minifikacja, rekurencyjne sortowanie kluczy, wyszukiwanie po ścieżce (`a.b[0].c`) i konwersja listy obiektów → CSV.
- **Diff Viewer**: diff liniowy (LCS), z podświetlonymi zmienionymi słowami w parach zmodyfikowanych linii, z limitem rozmiaru.
- **Hash & Encoding Lab**: SHA-1/256/384/512 i HMAC z kluczem (Web Crypto), weryfikacja znanego hasha, Base64 (UTF-8), kodowanie URL, hex.
- **Inspektor plików**: metadane, podgląd obrazu, statystyki tekstu, SHA-256, wszystko lokalnie.
- **Generator haseł**: hasło ze znaków i fraza hasłowa ze 150 słów, z `crypto.getRandomValues` (bez awaryjnego użycia `Math.random`) i oszacowaniem entropii.
- **Kalkulator podsieci IPv4/CIDR**, **Konwerter jednostek** (długość, masa, objętość, dane, temperatura).
- **Notatnik Markdown** (podzbiór: nagłówki, listy punktowane i numerowane, cytaty, linia pozioma, tabele z `|`, kod, linki http/https/mailto; „Export .md” pobiera wybraną notatkę), **Mini arkusz kalkulacyjny** (8×20, SUM/AVG/MIN/MAX/COUNT; „Export CSV” z obliczonymi wartościami i „Import CSV” z separatorem przecinek, średnik lub tabulator), **Mapa myśli** (mysz, dotyk, klawiatura), **Tablica Kanban**, **Księga finansowa**, **Skarbiec fragmentów**.
- **Czytnik RSS/Atom** dla przesłanych lub wklejonych plików XML (nie pobiera kanałów).
- Eksport/import JSON wszystkich danych lokalnych; motyw dzienny/nocny.

## 16 modułów (wymienionych na podstawie kodu)

Przegląd wspominał o 15 modułach; kod rejestruje **16** (16., Łańcuchy transformacji, pojawił się w wersji 2.0.0).

| # | Moduł | Kategoria |
|---|---|---|
| 1 | Regex Lab | programowanie |
| 2 | JSON Lab | programowanie |
| 3 | Diff Viewer | programowanie |
| 4 | Hash & Encoding Lab | programowanie |
| 5 | Łańcuchy transformacji | programowanie |
| 6 | Notatnik Markdown | biuro |
| 7 | Mini arkusz kalkulacyjny | biuro |
| 8 | Mapa myśli | biuro |
| 9 | Inspektor plików | małe narzędzia |
| 10 | Konwerter jednostek | małe narzędzia |
| 11 | Skarbiec fragmentów | małe narzędzia |
| 12 | Kalkulator podsieci | narzędzia systemowe |
| 13 | Tablica Kanban | produktywność |
| 14 | Księga | produktywność |
| 15 | Czytnik RSS/Atom | czytanie |
| 16 | Generator haseł | synchronizacja |

Ta sama lista znajduje się w aplikacji, w „about & sources”.

## Instrukcja użytkownika

1. Wybierz moduł z menu po lewej (na telefonie przyciskiem ☰).
2. Wprowadź dane w polach modułu; wyniki aktualizują się natychmiast (w Diff i Passwords naciska się przycisk).
3. Notatki, arkusz, mapa myśli, Kanban, księga i fragmenty zapisują się automatycznie w przeglądarce.
4. Aby wykonać kopię zapasową, naciśnij „export data” (pobiera plik JSON); „import data” wczytuje go ponownie i po potwierdzeniu zastępuje dane modułów znalezionych w pliku.
5. „about & sources” wyjaśnia projekt i jego ograniczenia.

## Prywatność i sieć

- Aplikacja nie wysyła żadnych żądań sieciowych: CSP strony ma `connect-src 'none'` i `script-src` według hasha SHA-256 (bez `'unsafe-inline'`), bez zewnętrznych skryptów, czcionek ani obrazów. Brak telemetrii, konta i plików cookie.
- Przechowywanie: `localStorage`, klucze z prefiksem `trusa-fara-frontiere.` (`notebook`, `spreadsheet`, `mindmap`, `kanban`, `ledger`, `paste`), **bez szyfrowania**. Jeśli przechowywanie jest zablokowane (tryb prywatny), aplikacja działa, ale pokazuje ostrzeżenie, że dane nie są zachowywane.
- Zewnętrzne hosty: brak, poza linkiem do github.com/YunoHost/apps w oknie „about” (otwiera się tylko po kliknięciu, z `noopener noreferrer`) oraz linkami w notatkach/kanałach, które klikasz samodzielnie.
- Uprawnienia przeglądarki: żadne. Wybrane pliki pozostają w przeglądarce. Używane są Worker z Blob (Regex Lab) i schowek (przyciski „Copy”).

## Ograniczenia i ostrzeżenia

- Dane w `localStorage` giną po wyczyszczeniu danych witryny lub zmianie przeglądarki/urządzenia; eksportuj okresowo. Dwie jednocześnie otwarte karty mogą nadpisać nawzajem swoje dane.
- Nie przechowuj haseł, kluczy ani danych wrażliwych w notatniku, arkuszu ani skarbcu: są zapisane w przeglądarce jako zwykły tekst.
- Hasła są generowane lokalnie, ale nie gwarantują obecności każdego rodzaju znaku. Fraza hasłowa korzysta z małej listy (150 słów, ≈7,2 bita/słowo): do czegokolwiek ważnego użyj 10–12 słów. Szybkie hashe SHA nie nadają się do przechowywania haseł; SHA-1 jest przestarzały.
- Arkusz i Markdown to proste podzbiory i nie zastępują pełnych programów. Księga finansowa to prosta osobista ewidencja, nie oprogramowanie księgowe, i nie określa waluty.
- Liczby całkowite powyżej 2^53 tracą precyzję w JSON Lab (ograniczenie JavaScriptu). Diff odrzuca bardzo duże teksty.
- Mapy i moduły przetestowano w Chromium; innych przeglądarek nie testowano.

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce; nie ma zależności. Dla serwera lokalnego: `python3 -m http.server`.

## Historia / Lista zmian


### 2.0.1 — 2026-10-27

Tylko tekst: lista 16 modułów (z kodu) w aplikacji i w README, linie Status / Offline. Zob. CHANGELOG.md.
### 1.2.7 — 2026-10-23
- Notatnik Markdown: adresy URL zawierające `*` lub `` ` `` nie są już psute (linki są wyodrębniane przed formatowaniem).

### 1.2.6 — 2026-10-23

- Klucze magazynu lokalnego używają teraz prefiksu `trusa-fara-frontiere.` (`FFF.store.migrate` przy starcie, przed jakimkolwiek odczytem): istniejące dane są zachowywane automatycznie, a stare kopie `.fff.json` nadal można importować.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: obszary dotykowe i minimalny rozmiar tekstu

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 z 600 000 iteracji, ochrona przed clickjackingiem.

### 1.2.1 — 2026-10-22
- Poprawki tłumaczenia: tytuł strony i metaznaczniki podążają za językiem interfejsu; przykładowe teksty Regex Lab i notatnika są teraz przetłumaczone.

### 1.1.0 — 2026-10-14
- Kopia zapasowa i etykietowanie danych (fff-kit).

### 1.0.0 — 12 października 2026
- Wersja i data ostatniej aktualizacji są wyświetlane w aplikacji (okno „about & sources”).

### 11.10.2026 (trzecia aktualizacja) — 11 października 2026
- Regex Lab: podgląd zamiany (zbudowany z dopasowań znalezionych w Workerze, więc zachowuje limit 1,5 s), nazwane grupy i flaga `u`.
- JSON Lab: wyszukiwanie po ścieżce i lista obiektów → CSV. Diff Viewer: zmienione słowa są podświetlane wewnątrz zmodyfikowanych linii. Hash & Encoding Lab: HMAC z kluczem i weryfikacja znanego hasha.

### 11.10.2026 (druga aktualizacja) — 11 października 2026
- Bezpieczeństwo: `script-src` w CSP używa hasha SHA-256 zamiast `'unsafe-inline'`.
- Notatnik: tabele Markdown, listy numerowane, linia pozioma i „Export .md”. Arkusz: „Export CSV” (z ochroną przed formułami w innych programach: wartości tekstowe zaczynające się od `=`, `+`, `-`, `@` dostają apostrof) i „Import CSV” (maks. 8 kolumn × 20 wierszy, z potwierdzeniem).
- Styl wydruku: drukowany jest tylko bieżący moduł, na białym tle.

### 11.10.2026 — 11 października 2026
- Rutynowa kontrola 11.10.2026: axe bez naruszeń przy 1280 i 360 px, bez błędów w konsoli; bez zmian w kodzie.

## Licencja

MIT — zob. plik LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf. Stworzone z Claude (Anthropic) na prośbę autora.

## Podsumowanie

Trusa fără frontiere („Zestaw narzędzi bez granic”) to jednoplikowy, rumuńskojęzyczny zestaw 16 małych narzędzi offline: tester regexów (Worker z limitem czasu), JSON, diff, hash/kodowanie, inspektor plików, generator haseł i fraz hasłowych CSPRNG, kalkulator podsieci, konwerter jednostek, notatnik Markdown, mini arkusz kalkulacyjny, mapa myśli, Kanban, księga, skarbiec fragmentów i czytnik plików RSS/Atom. Bez żądań sieciowych (CSP `connect-src 'none'`), bez telemetrii; dane pozostają bez szyfrowania w `localStorage` z eksportem/importem JSON. Licencja: MIT (zob. plik LICENSE).
