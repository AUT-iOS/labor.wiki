# Labor 10 – SwiftData

## Célkitűzés
Készíts egy SwiftUI + SwiftData alapú iOS alkalmazást, amely lehetővé teszi egyszerű adatok rögzítését, megjelenítését, törlését és szűrését.

## Lépések

### 1. SwiftData Model definiálása
- Hozd létre az adatmodellt, pl. `Item` néven.
- Az `Item` modell tartalmazza az alábbi mezőket:
  - `id: UUID`
  - `title: String`
  - `createdAt: Date`
- Használd a megfelelő annotációt az osztály elé!

### 2. UI kialakítása
- Készíts egy egyszerű felületet. Tartalmazzon egy TextField-et új elemek felvételéhez, illetve egy listát a tárolt elemek megjelenítéséhez. 
- Minden sorban jelenjen meg a cím és a dátum.
- Legyen lehetőség sor törlésére swipe to delete segítségével (`.onDelete`).

### 3. SwiftData integrálása
- Használd a `@Query`-t a mentett elemek lekérdezéséhez.
- Használd a `@Environment(\.modelContext)`-t a context eléréséhez, elemek hozzáadásához.
- Ne felejtsd el a `modelContainer`-t átadni a nézetnek.

### 4. Adatok szűrése
- Tedd lehetővé a nézeten belüli szűrést:
  - Adj egy újabb TextField-et a nézethez, amiben keresni lehet
  - Szűrj rá a listában a keresett kifejezésre. Mivel a `Query` alapból nem támogat dinamikus predicate-eket :(, ezt legegyszerűbben úgy tudod megtenni, ha a lista részét a nézetednek kiemeled egy új nézetbe, ami az init-ben megkapja a keresett kifejezést, és eszerint állítja be a `Query` prediate-et. Pl:

ContentView:

```Swift
...
ListView(filterText: searchText)
...
```

ListView:

```Swift
...
@Query private var items : [Item]
  
init(filterText: String) {
    if filterText != "" {
        _items = Query(filter: #Predicate<Item> { item in
            item.title.localizedStandardContains(filterText)
        })
    }
}
...
``` 

Érdeklődők részletesebb leírást találnak [itt](https://www.hackingwithswift.com/books/ios-swiftui/dynamically-sorting-and-filtering-query-with-swiftui).

## Beküldendő
- A teljes Xcode projekt `.zip`-elve
