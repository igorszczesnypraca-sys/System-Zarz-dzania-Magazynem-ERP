# 📦 Art Dach ERP

🇵🇱 Polski · [🇬🇧 English version below](#-english-version)

**System zarządzania magazynem** (WMS) dla firmy z materiałami dachowymi, działający w przeglądarce. Działa **w całości w przeglądarce**, bez serwera: dane zapisuje w `localStorage`.

![Stany magazynowe](docs/stany.png)

### Funkcje

- **Ekran logowania** (konto demo jest podane na stronie)
- Tabela **stanów magazynowych** z sortowaniem i **filtrowaniem na żywo w każdej kolumnie**
- Produkty ze zdjęciem, SKU, ilością, lokalizacją, dostawcą i osobą, która je rozłożyła
- **Dodawanie / edycja / archiwizacja / usuwanie** produktów
- **Raporty**: tworzenie nowych raportów dostaw i przeglądanie archiwum
- **Smart Asystent** 🪄, który analizuje stany magazynowe i wskazuje, czym trzeba się zająć
- **Tryb ciemny**
- Dane zostają po zamknięciu przeglądarki (`localStorage`)

| Logowanie | Raporty |
|---|---|
| ![Logowanie](docs/login.png) | ![Raporty](docs/raporty.png) |

### Technologie

`HTML5` · `CSS3` · `JavaScript (vanilla)` · `Web Storage API`

### Jak uruchomić

Nie trzeba niczego instalować: wystarczy otworzyć `index.html` w przeglądarce.
Login demo: **dklos** / **ArtDach2026**

---

## 🇬🇧 English version

A browser-based **warehouse management system** (WMS) for a roofing materials company. It runs **entirely in the browser**, with no server: data is kept in `localStorage`. Screenshots are in the Polish section above.

### Features

- **Login screen** (demo account shown on the page)
- **Stock levels** table with sorting and **live filtering on every column**
- Products with photo, SKU, quantity, location, supplier and the person who stored them
- **Add / edit / archive / delete** products
- **Reports**: create new delivery reports and browse the archive
- **Smart Assistant** 🪄 that analyses stock levels and points out what needs attention
- **Dark mode**
- Data stays saved after closing the browser (`localStorage`)

### Tech stack

`HTML5` · `CSS3` · `JavaScript (vanilla)` · `Web Storage API`

### How to run

No installation needed: open `index.html` in a browser.
Demo login: **dklos** / **ArtDach2026**
