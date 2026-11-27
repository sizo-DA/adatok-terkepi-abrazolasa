# ADATOK TÉRKÉPI ÁBRÁZOLÁSA

## Projektleírás
A projekt egy anonimizált résztvevői mintán mutatja be, hogyan lehet településneveket kinyerni, földrajzi koordinátákkal kiegészíteni, településenként összesíteni, majd interaktív buboréktérképen megjeleníteni az adatokat.

A feldolgozás kizárólag anonimizált mintafájlt használ. Az eredeti személyes lakcímadatok nem részei a repositorynak.

## Célkitűzés
A teljes adatfeldolgozási folyamat reprodukálható bemutatása Python, pandas és Folium használatával.

## Feldolgozási folyamat
1. Településnevek kinyerése az anonimizált lakcímmezőből.
2. Adattisztítás és ellenőrzés.
3. Koordináták hozzárendelése a települési referencia-adatbázisból.
4. Településenkénti létszámok összesítése.
5. Interaktív buboréktérkép készítése.
6. Eredmények publikálása.

## Repository-struktúra
```text
adatok-terkepi-abrazolasa/
├── data/
│   ├── raw/              # Anonimizált bemeneti adat
│   ├── reference/        # A mintában szereplő települések koordinátái
│   └── processed/        # A notebookok által előállított táblák
├── notebooks/            # A teljes elemzési folyamat
├── docs/                 # Adatszótár és módszertan
├── README.md
├── requirements.txt
└── .gitignore
```

## Notebookok
| Sorszám | Notebook | Tartalom |
|---|---|---|
| 01 | `01_data_extraction.ipynb` | Településnevek kinyerése |
| 02 | `02_data_cleaning.ipynb` | Adattisztítás és ellenőrzés |
| 03 | `03_data_integration.ipynb` | Koordináták hozzárendelése |
| 04 | `04_exploratory_analysis.ipynb` | Feltáró elemzés és összesítés |
| 05 | `05_geospatial_visualization.ipynb` | Interaktív buboréktérkép |

## Adatállományok
- A `data/raw/` mappában található anonimizált nevezői minta 32 rekordot tartalmaz.
- A `data/reference/telepulesek_koordinatai.csv` a mintában előforduló 24 egyedi település koordinátáit tartalmazza. Ez a reprodukálhatóság érdekében összeállított, célzott referencia-kivonat.
- A `data/processed/` mappában lévő táblákat a notebookok futtatás közben hozzák létre; ezeket nem szükséges előre feltölteni.

## Fő eredmény
Az interaktív buboréktérkép az 05-ös Jupyter notebookban jelenik meg. A notebook nem készít külön HTML-fájlt. A buborékok mérete a településenkénti résztvevői létszámot szemlélteti.

## Futtatás
Python 3.10 vagy újabb környezet ajánlott.

```bash
pip install -r requirements.txt
```

A notebookokat a repository gyökeréből indított JupyterLab/Jupyter Notebook környezetben, sorrendben célszerű futtatni. Az 05-ös notebook az interaktív térképet közvetlenül a notebook kimenetében jeleníti meg; külön HTML-export nem készül.

## Adatvédelem
A `data/raw/` könyvtár kizárólag az anonimizált nevezői mintát tartalmazza. A fiktív utca- és házszámadatok nem valódi címek, geokódolásra nem használhatók. A térkép csak települési szintű, összesített adatokat mutat.

## Korlátok
A referencia-koordináták települési szintű koordináták, nem egyedi címek helyei. Az eredmény a bemeneti mintában szereplő rekordok megoszlását mutatja, nem tekinthető reprezentatív országos statisztikának.
