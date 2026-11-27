# Adatszótár

## Bemeneti állomány: `data/raw/magyar_kor_nevezok_anonimizalt.xlsx`

| Mező | Jelentés |
|---|---|
| `Sorszám` | A mintarekord sorszáma |
| `Irányítószám` | A település irányítószáma, ha rendelkezésre áll |
| `Település` | A település külön oszlopban tárolt neve |
| `Anonimizált utca` | Fiktív utcanév; nem valódi cím |
| `Házszám (minta)` | Fiktív mintaházszám |
| `Anonimizált lakcím` | A cím anonimizált, feldolgozási célú szöveges alakja |

## Referencia-állomány: `data/reference/telepulesek_koordinatai.csv`

A fájl a bemeneti mintában szereplő 24 egyedi település koordinátáit tartalmazza.

| Mező | Jelentés |
|---|---|
| `Település` | Településnév, az összekapcsolás kulcsa |
| `Latitude` | Települési referencia-szélesség |
| `Longitude` | Települési referencia-hosszúság |

## Feldolgozott mezők

| Mező | Jelentés |
|---|---|
| `Település_kivont` | Az anonimizált lakcím szövegéből kinyert településnév |
| `Latitude` | Települési referencia-szélesség |
| `Longitude` | Települési referencia-hosszúság |
| `Résztvevők száma` | Az adott településhez tartozó résztvevői rekordok száma |
