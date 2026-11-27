# Módszertan

## 1. Településnév kinyerése
A településnév kinyerése reguláris kifejezéssel történik az anonimizált cím elejéről: a négyjegyű irányítószám utáni, első vesszőig tartó rész a településnév.

## 2. Adattisztítás
A szöveges mezők elejéről és végéről eltávolítjuk a szóközöket. A kinyert településnevet összevetjük a bemeneti táblában külön tárolt településnévvel. A résztvevői rekordokat nem deduplikáljuk automatikusan.

## 3. Adatintegráció
A településneveket kisbetűsített, szóközöktől megtisztított illesztési kulccsal kapcsoljuk a referencia-adatbázishoz. A kapcsolás bal oldali illesztés (`left join`), hogy minden résztvevői rekord megmaradjon. A repository a mintában előforduló 24 település koordinátáit tartalmazó referencia-kivonatot tárolja.

## 4. Összesítés
A résztvevői rekordokat településenként csoportosítjuk, és megszámoljuk a rekordokat.

## 5. Térképi megjelenítés
A CartoDB Positron alaptérképen a Folium `CircleMarker` objektumai települési referencia-koordinátákra kerülnek. A buborék sugara a településenkénti létszámmal arányosan változik. A térkép közvetlenül az 05-ös Jupyter notebook kimenetében jelenik meg; külön HTML-fájl nem készül.

## Adatvédelmi szempont
A projekt kizárólag anonimizált mintafájlt használ, és csak települési szintű összesített értékeket jelenít meg. A fiktív utca- és házszámmezők nem használhatók geokódolásra.
