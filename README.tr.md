# Trusa fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.2.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı (2.1.0). Tüm modüller yereldir; veriler bu tarayıcıda şifrelenmeden saklanır.

**Çevrimdışı:** evet, tam olarak. Hiç ağ isteği yok (CSP `connect-src 'none'`); RSS/Atom okuyucusu yüklenen veya yapıştırılan XML'i okur, akışları indirmez.

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Tek bir HTML dosyasında 16 küçük aracı bir araya getiren bir araç takımı: regex, JSON, diff, özet (hash), parolalar, alt ağ, notlar, hesap tablosu, Kanban ve daha fazlası. Tarayıcıda yerel olarak çalışır, hesap gerektirmez.

**Canlı:** https://chiuta.github.io/Trusa-fara-frontiere/

![Ekran görüntüsü](screenshot.en.png)

## Nedir

YunoHost kataloğundaki bazı uygulama kategorilerinin (geliştirme, ofis, yardımcı programlar, sistem araçları, üretkenlik, okuma) temel işlevlerinden esinlenen, sıfırdan yazılmış küçük modüllerden oluşan bir takım. Bu uygulamaların yeniden yapımı değildir ve YunoHost ile bağlantılı değildir; bir sunucuya bağımlı uygulamaların (sohbet, eşitleme, sosyal) yerel bir dosyada karşılığı yoktur.

## Özellikler

Kodda doğrulandı ve başsız (headless) Chromium'da test edildi:
- **Dönüşüm zincirleri (2.0)**: adımları (kırpma, büyük/küçük harf, sıralama/yinelenenleri kaldırma/boş satırlar, regex ile değiştirme veya ayıklama, önek/sonek, slug, Base64/URL/Hex/HTML, JSON pretty/minify, SHA özeti) tek bir akışta birleştirin; her adımdan sonra sonucu görün, zinciri **toplu** modda (her satır ayrı ayrı) çalıştırın, adlandırılmış zincirleri kaydedin (`chains`, dışa/içe aktarmaya dahildir), 4 şablondan başlayın ve bir zinciri JSON olarak paylaşın. Hepsi yerel; başarısız olan bir adım bildirilir, sayfayı asla bozmaz.
- **Regex Lab**: vurgulanmış eşleşmeler, gruplar (adlandırılmışlar dahil), g/i/m/s/u bayrakları, değiştirme önizlemesi (`$1`, `$<name>`, `$&`, `$$`, `` $` ``, `$'`); 1,5 sn sınırıyla bir Worker içinde çalışır, böylece yıkıcı geri izleme (backtracking) içeren bir örüntü sayfayı donduramaz.
- **JSON Lab**: doğrulama, biçimlendirme (2/4 boşluk/sekme), küçültme, anahtarları özyinelemeli sıralama, yola göre arama (`a.b[0].c`) ve nesne listesini → CSV'ye dönüştürme.
- **Diff Viewer**: satır farkı (LCS); değiştirilmiş satır çiftlerinde değişen sözcükler vurgulanır, boyut sınırı vardır.
- **Hash & Encoding Lab**: SHA-1/256/384/512 ve anahtarlı HMAC (Web Crypto), bilinen bir özetin doğrulanması, Base64 (UTF-8), URL kodlama, hex.
- **Dosya denetleyici**: üst veriler, görüntü önizlemesi, metin istatistikleri, SHA-256, hepsi yerel.
- **Parola üreteci**: karakter tabanlı parola ve 150 sözcükten oluşan bir parola cümlesi; `crypto.getRandomValues` ile (`Math.random`'a geri dönüş yok) ve entropi tahminiyle.
- **IPv4/CIDR alt ağ hesaplayıcısı**, **Birim dönüştürücü** (uzunluk, kütle, hacim, veri, sıcaklık).
- **Markdown defteri** (alt küme: başlıklar, madde işaretli ve numaralı listeler, alıntılar, yatay çizgi, `|` ile tablolar, kod, http/https/mailto bağlantıları; "Export .md" seçili notu indirir), **Mini hesap tablosu** (8×20, SUM/AVG/MIN/MAX/COUNT; hesaplanmış değerlerle "Export CSV" ve virgül, noktalı virgül veya sekme ayırıcılı "Import CSV"), **Zihin haritası** (fare, dokunmatik, klavye), **Kanban panosu**, **Mali defter**, **Parça (snippet) kasası**.
- Yüklenen veya yapıştırılan XML dosyaları için **RSS/Atom okuyucusu** (akışları indirmez).
- Tüm yerel verilerin JSON olarak dışa/içe aktarımı; gündüz/gece teması.

## 16 modül (koddan listelenmiştir)

İnceleme 15 modülden söz ediyordu; kod **16** modül kaydediyor (16.'sı olan Dönüşüm zincirleri 2.0.0'da geldi).

| # | Modül | Kategori |
|---|---|---|
| 1 | Regex Lab | geliştirme |
| 2 | JSON Lab | geliştirme |
| 3 | Diff Viewer | geliştirme |
| 4 | Hash & Encoding Lab | geliştirme |
| 5 | Dönüşüm zincirleri | geliştirme |
| 6 | Markdown defteri | ofis |
| 7 | Mini hesap tablosu | ofis |
| 8 | Zihin haritası | ofis |
| 9 | Dosya denetleyici | küçük yardımcı programlar |
| 10 | Birim dönüştürücü | küçük yardımcı programlar |
| 11 | Parça (snippet) kasası | küçük yardımcı programlar |
| 12 | Alt ağ hesaplayıcısı | sistem araçları |
| 13 | Kanban panosu | üretkenlik |
| 14 | Defter | üretkenlik |
| 15 | RSS/Atom okuyucusu | okuma |
| 16 | Parola üreteci | eşitleme |

Aynı liste uygulamada "about & sources" bölümündedir.

## Kullanım kılavuzu

1. Soldaki menüden bir modül seçin (telefonda ☰ düğmesi).
2. Modülün alanlarına veri girin; sonuçlar anında güncellenir (Diff ve Parolalar'da düğmeye basarsınız).
3. Notlar, hesap tablosu, zihin haritası, Kanban, defter ve parçalar tarayıcıda otomatik olarak kaydedilir.
4. Yedek için "export data" düğmesine basın (bir JSON dosyası indirir); "import data" onaydan sonra onu yeniden yükler ve dosyada bulunan modüllerin verilerinin yerine geçer.
5. "about & sources" projeyi ve sınırlarını açıklar.

## Gizlilik ve ağ

- Uygulama hiçbir ağ isteği yapmaz: sayfanın CSP'sinde `connect-src 'none'` ve SHA-256 özetine dayalı `script-src` vardır (`'unsafe-inline'` yok); harici betik, yazı tipi veya görüntü yoktur. Telemetri, hesap veya çerez yoktur.
- Depolama: `localStorage`, `trusa-fara-frontiere.` önekli anahtarlar (`notebook`, `spreadsheet`, `mindmap`, `kanban`, `ledger`, `paste`), **şifrelenmemiş**. Depolama engellenmişse (gizli mod), uygulama çalışır ancak verilerin saklanmadığına dair bir uyarı gösterir.
- Harici ana makineler: yok; yalnızca "about" iletişim kutusundaki github.com/YunoHost/apps bağlantısı (yalnızca ona basarsanız açılır, `noopener noreferrer` ile) ve notlardaki/akışlardaki, kendiniz bastığınız bağlantılar hariç.
- Tarayıcı izinleri: yok. Seçtiğiniz dosyalar tarayıcıda kalır. Bir Blob'dan Worker (Regex Lab) ve pano ("Copy" düğmeleri) kullanılır.

## Sınırlar ve uyarılar

- Site verilerini temizlerseniz veya tarayıcı/cihaz değiştirirseniz `localStorage` içindeki veriler kaybolur; düzenli olarak dışa aktarın. Aynı anda açık iki sekme birbirinin üzerine yazabilir.
- Defterde, hesap tablosunda veya Kasada parola, anahtar ya da hassas veri tutmayın: tarayıcıda düz metin olarak saklanırlar.
- Parolalar yerel olarak üretilir, ancak her karakter türünün bulunmasını garanti etmezler. Parola cümlesi küçük bir liste kullanır (150 sözcük, ≈7,2 bit/sözcük): önemli her şey için 10–12 sözcük kullanın. Hızlı SHA özetleri parola saklamaya uygun değildir; SHA-1 kullanımdan kaldırılmıştır.
- Hesap tablosu ve Markdown basit alt kümelerdir ve tam programların yerini tutmaz. Mali defter basit bir kişisel kayıt tutma aracıdır, muhasebe yazılımı değildir ve para birimini belirtmez.
- 2^53'ün üzerindeki tamsayılar JSON Lab'de duyarlılığını yitirir (bir JavaScript sınırı). Diff çok büyük metinleri reddeder.
- Haritalar ve modüller Chromium'da test edildi; diğer tarayıcılar test edilmedi.

## Yerel olarak / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve bir tarayıcıda açın; hiçbir bağımlılığı yoktur. Yerel bir sunucu için: `python3 -m http.server`.

## Geçmiş / Değişiklik günlüğü


### 2.0.1 — 2026-10-27

Yalnızca metin: uygulamada ve README'de 16 modülün listesi (koddan), Status / Offline satırları. Bkz. CHANGELOG.md.
### 1.2.7 — 2026-10-23
- Markdown defteri: `*` veya `` ` `` içeren URL'ler artık bozulmuyor (bağlantılar biçimlendirmeden önce ayıklanır).

### 1.2.6 — 2026-10-23

- Yerel depolama anahtarları artık `trusa-fara-frontiere.` önekini kullanıyor (`FFF.store.migrate`, başlangıçta, herhangi bir okumadan önce): mevcut veriler otomatik olarak korunur ve eski `.fff.json` yedekleri hâlâ içe aktarılabilir.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.4: dokunma hedefleri ve asgari metin boyutu

### 1.2.3 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 yineleme, clickjacking karşıtı koruma.

### 1.2.1 — 2026-10-22
- Çeviri düzeltmeleri: sayfa başlığı ve meta etiketleri arayüz dilini izler; Regex Lab ve Defter'in örnek metinleri artık çevrildi.

### 1.1.0 — 2026-10-14
- Yedekleme ve veri etiketleme (fff-kit).

### 1.0.0 — 12 Ekim 2026
- Sürüm ve son güncelleme tarihi uygulamada görüntülenir ("about & sources" penceresi).

### 11.10.2026 (üçüncü güncelleme) — 11 Ekim 2026
- Regex Lab: değiştirme önizlemesi (Worker'da bulunan eşleşmelerden oluşturulur, dolayısıyla 1,5 sn sınırını korur), adlandırılmış gruplar ve `u` bayrağı.
- JSON Lab: yola göre arama ve nesne listesi → CSV. Diff Viewer: değiştirilmiş satırların içinde değişen sözcükler vurgulanır. Hash & Encoding Lab: anahtarlı HMAC ve bilinen bir özetin doğrulanması.

### 11.10.2026 (ikinci güncelleme) — 11 Ekim 2026
- Güvenlik: CSP'deki `script-src`, `'unsafe-inline'` yerine bir SHA-256 özeti kullanır.
- Defter: Markdown tabloları, numaralı listeler, yatay çizgi ve "Export .md". Hesap tablosu: "Export CSV" (diğer programlarda formüllere karşı korumayla: `=`, `+`, `-`, `@` ile başlayan metin değerleri bir kesme işareti alır) ve "Import CSV" (en fazla 8 sütun × 20 satır, onayla).
- Yazdırma stili: yalnızca geçerli modül, beyaz arka planda yazdırılır.

### 11.10.2026 — 11 Ekim 2026
- 11.10.2026 tarihli rutin kontrol: 1280 ve 360 px'te axe ihlalsiz, konsol hatası yok; kod değişikliği yok.

## Lisans

MIT — LICENSE dosyasına bakın.

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf. Yazarın isteği üzerine Claude (Anthropic) ile oluşturulmuştur.

## Özet

Trusa fără frontiere ("Sınırsız araç takımı"), Rumence arayüzlü, tek dosyalık, 16 küçük çevrimdışı aracın bir araya geldiği bir araç takımıdır: regex test aracı (zaman aşımlı Worker), JSON, diff, özet/kodlama, dosya denetleyici, CSPRNG parola ve parola cümlesi üreteci, alt ağ hesaplayıcısı, birim dönüştürücü, Markdown defteri, mini hesap tablosu, zihin haritası, Kanban, defter, parça kasası ve bir RSS/Atom dosya okuyucusu. Ağ isteği yok (CSP `connect-src 'none'`), telemetri yok; veriler `localStorage` içinde şifrelenmeden kalır, JSON dışa/içe aktarımı vardır. Lisans: MIT (LICENSE dosyasına bakın).
