# iOS Laboratórium 2

## Vezetett rész: Egyszerű SwiftUI ToDo Alkalmazás <a id="todoApp"></a>
Ebben a feladatban egy TODO alkalmazást fogunk felépíteni. Az alkalmazás képes lesz új feladatokat felvenni, a meglévőket elvégzettnek jelölni és törölni őket.

<img width="514" height="976" alt="image" src="https://github.com/user-attachments/assets/e5ad194a-3ddd-431c-ae6d-51320b22a30c" />


> Nyisd meg az Xcode-ot és a _File > New > Project..._ menüben válaszd az _iOS > App_ sablont. Nevezd el a projektet MyTodo-nak, és győződj meg róla, hogy az Interface opció SwiftUI-ra van állítva. A language ilyenkor automatikusan Swift lesz, Objective-C nyelv ezzel a keretrendszerrel már nem elérhető. A Testing System és Storage opciók legyenek None-ra állítva! 

<img width="717" height="494" alt="Képernyőfotó 2026-02-19 - 12 52 50" src="https://github.com/user-attachments/assets/5b5b955b-b967-41d2-8f04-cffc6005c42b" />


> Hozzuk létre a projektet olyan helyre, ahol meg is fogjuk találni később!

### Létrejött projektstruktúra

Vizsgáljuk meg a létrejött projektstruktúrát! Alapesetben a következő elemek jöttek létre: 

- MyTodo project

Itt tudunk projektszintű beállításokat elvégezni, például megadni, milyen eszközökön fusson az app vagy mi legyen a minimum OS követelmény. Itt tudunk továbbá code signing és build beállításokat elérni, és az Info tabon keresztül itt érhető el az Info.plist file, amibe a félév során néha bele kell majd nyúlnunk.

- MyTodo mappa

Projekt mappa, összefogja a forráskódot

- Assets.xcassests

Itt tudunk asseteket (képek, szimbólumok, színek...) tárolni.

- ContentView.swift

Swift fájl, egy kezdetleges SwiftUI nézettel. Ezt a filet megnyitva előbukkan a Canvas is, amin élőben látható a nézet kinézete, és minden módosításnál automatikusan frissül. (Ha nem jelenne meg, nyomjunk Command+Alt+Enter-t!)

- MyTodoApp.swift

Itt található az alkalmazás belépőpontja (**@main** compiler attribútum)



### A Model <a id="model"></a>

Most, hogy áttekintettük a projekt szerkezetét, kezdjünk el a TODO alkalmazáson dolgozni!

Első körben a teendők tárolásához készítünk egy egységes struktúrát.

> Hozzunk létre egy új, üres Swift fájlt a projektben (File > New > File... > Swift File). Nevezzük el `TodoItem.swift`-nek.

>Ebben az új fájlban definiáljunk egy struct-ot TodoItem néven, ami megvalósítja az Identifiable protokollt. 

Az Xcode ekkor jelezni fhibát fog jelezni, mely szerint jelen formában az üres struct nem felel meg a protokollnak. A megoldáshoz fel kell vennünk egy `id` nevű property-t.

> Adj hozzá egy konstans property-t, ami legyen `UUID` típusú.
`let id = UUID()`.
Ez minden teendőnek ad egy egyedi azonosítót, ami később a lista kezelésekor hasznos lesz.

Ekkor megszűnik a hiba, amit úgy is ellenőrizhetünk, hogy nyomunk egy Command+B parancsot, és látjuk, hogy sikeresen lefordul.

> Ha az Xcode problémázna, importáljuk be a `Foundation` frameworköt.

Ezután vegyük fel a szükésges propertyket:

> Adjunk hozzá két tulajdonságot: 
> - Egy `title`  nevű `String` típusú változót a teendő szövegének és egy `isCompleted` nevű `Bool` típusú változót, ami számon tartja, hogy elvégeztük-e már a feladatot. 

> Minden új teendő befejezetlenként induljon.

### A ContentView <a id="contentView"></a>

Most térjünk át a `ContentView.swift` fájlra, ahol a felhasználói felületet építjük fel. A `ContentView` struct-on belül hozzunk létre két állapotváltozót a `@State` __property wrapper__ segítségével:

Az első tárolja majd a teendőink listáját, előre feltöltve pár elemmel: 


```swift
@State private var tasks: [TodoItem] = [
	TodoItem(title: "SwiftUI gyakorlás"),
	TodoItem(title: "Vegyél tejet", isCompleted: true),
	TodoItem(title: "Vidd le a szemetet")
]
```

A második állapotváltozó a felhasználói beviteli mező szövegét fogja tárolni:

```swift
@State private var newTodoTitle: String = ""
```

Vegyük észre, hogy ezek az állapotváltozók privátok, hiszen a @State a jelen nézet életciklusával köti össze a változót, így azt nem kívülről nem célszerű bármire használni.

---

Térjünk rá a kinézetre, amit a `body` computed property ír le! Nézzük meg a propertyt:

`var body: some View {...}`

Mit jelent az, hogy a body property típusa `some View`? Azt, hogy a property típusa egy View protokollnak megfelelő konkrét típus lesz. Az, hogy konkrétan melyik View-t megvalósító típus, fordítási időben dől el. Érdemes itt összehasonlítani, hogyan lehet valamilyen protokollnak megfelelő típusú változót definiálni Swift-ben:

- `var a: Protocol` deprekált, ne használjuk. Helyette:
- `var a: any Protocol`: `a` bármilyen típusú lehet, nem tudjuk fordítási időben, melyik lesz.
- `var a: some Protocol`: `a` egy konkrét típusú lesz, és ezt a típust már fordítási időben tudni fogjuk.

A kettő közötti különbséget az alábbi példa jól szemlélteti:

```
protocol Proto { }
class A: Proto {}
class B: Proto {}

var b: Bool = false

// OK:
var compProp: any Proto {
	return b ? A() : B()
}

// NEM OK:
var compProp: some Proto {
	return b ? A() : B()
}
```

A SwiftUI-nak fordítási időben szüksége van a konkrét típusra, így a `body` property-t `some View`-ként kell definiálni. Ennek következménye, hogy pl. az alábbi kód helytelen, hiszen fordítási időben nem tud eldőlni, milyen konkrét típussal fog visszatérni:

```
func makeView(flag: Bool) -> some View {
	if flag {
		Text("Hello")
	} else {
		Image(systemName: "star")
	}
}
```

---

Következő lépésként készítsük el a UI-t.

> Cseréld le a body teljes tartalmát egy `VStack`-re. Ez a konténer fogja függőlegesen elrendezni a fejlécet, a listát és a a beviteli mezőt. A `VStack`-en belül hozz létre egy `List`-et. A `List`-en belül használj egy `ForEach` ciklust, ami végigmegy a `tasks` tömbödön:

```swift
VStack {
	List {
   		ForEach($tasks) { $task in
        ...
   		}
   	}
}
```

Nézzük meg a kódot: az egyes UI elemek egymásba vannak ágyazva, a komponens neve után kapcsos zárójelek között adhatjuk meg a "befoglalt" komponenseket. De miért is korrekt Swift szintaktika ez? Nézzük meg pl. a VStack inicializálóját (Alt+klikk az osztályon!). A default értékkel rendelkező paramétereket elhagyva:

`VStack(@ViewBuilder content: () -> View)`

Látható, hogy utolsó paramétere egy closure-t vár (a @ViewBuilder-től egyelőre tekintsünk el), és a trailing closure syntax miatt ezt átadhatjuk kapcsos zárójelek között:

```
VStack {
	EmptyView()
}
```

De aki igazán sz@dista, megadhatja természetesen így is:

`VStack(content: {return EmptyView()})`

Most nézzük meg a ForEach szintaktikáját! A `tasks` állapotváltozó előtt lévő \$-jel bindingot képez a tömbre. Nézzük meg a típusokat:

- tasks: [TodoItem]
- $tasks: Binding<[TodoItem]>
- $task: Binding<TodoItem>

Haladjunk tovább:

>A `ForEach` minden `task` eleméhez hozz létre egy `HStack`-et, hogy a _pipa_ és a _szöveg_ egymás mellett jelenjen meg

> A `HStack`-en belül az első elem egy `Image` legyen. Az `Image(systemName:)` inicializálót használd. 

> Egy feltétellel addjuk meg a kép nevét: ha a `task.isCompleted` igaz, akkor a kép neve legyen __"checkmark.circle.fill"__, egyébként pedig __"circle"__.

```swift
Image(systemName: task.isCompleted ? "checkmark.circle.fill" : "circle")
```

> Ha szeretnénk, hogy más színű is legyen a pipa, akkor adjuk hozzá az `Image`-hez egy `.foregroundStyle` modifier-t, amiben a szín a `task.isCompleted`-től függően `.green`, vagy `primary`.

A foregroundStyle a korábbi foregroundColor-t váltja, és például színátmenetet is meg lehet adni neki. [Dokumentáció](https://developer.apple.com/documentation/swiftui/view/foregroundstyle(_:))


> A kép után helyezz el egy `Text` nézetet, ami megjeleníti a `task.title`-t. Használd a `Text(_:)` inicializálót, amely egy Stringet vár.
> 
> Alkalmazz a `Text`-re egy `.strikethrough()` modifiert. 
> 
> - Az első paramétere legyen a `task.isCompleted`, ami alapján eldönti, hogy áthúzza-e a szöveget.
> - A második paramétere legyen a `color: .secondary` Color, az áthúzás színe.

>A `VStack` tetejére tegyél egy `Text`-et __"Teendőim"__ felirattal.

>Állítsuk be a szöveg méretét a `.font` modifierrel `.largeTitle`-ra.

### A Beviteli Felület Hozzáadása <a id="input"></a>
A felhasználónak szüksége van egy helyre, ahol új teendőket gépelhet be.

> A `VStack`-en belül, a `List` alá, illessz be egy új `HStack`-et.

> Ennek a `HStack`-nek az első eleme egy `TextField` legyen (`TextField(titleKey: LocalizedStringKey, text: Binding<String>)`). Az első paramétere legyen a `placeholder` szöveg (pl. __"Új teendő..."__), a második, text paramétere pedig _binding_ a `newTodoTitle` propertyhez. Ezt a `$` jel használatával teheted meg: `$newTodoTitle`.

> A `TextField` után, még mindig a `HStack`-en belül, adj hozzá egy `Button`-t (`Button(titleKey: LocalizedStringKey, action: () -> Void)`). A gomb címkéje legyen a __"Hozzáad"__ szöveg. A gomb akciója egyelőre legyen egy üres {} blokk. (Tipp: ha kiválasztottad a megfelelő inicializálót, a placeholder buborékokra kattintva, majd Enter-t nyomva "kitölti") 

```swift
Button("Hozzáad") {
    
}
```

> A `Button`-hoz adjunk hozzá egy `.buttonStyle` modifiert, amiben a `.bordered` stílust állítjuk be.

> Az esztétika kedvéért adj egy `.padding()` modifiert is a `HStack`-hez is.

A `padding` fejléce a következő (Alt+klikkel ellenőrizhető):

```
func padding(
    _ edges: Edge.Set = .all,
    _ length: CGFloat? = nil
) -> some View
```

Viszont nem kell megadnunk ezeket a paramétereket, a dokumentációból: 
"You can omit either or both of the parameters. If you omit the length, SwiftUI uses a default amount of padding. If you omit the edges, SwiftUI applies the padding to all edges."

### Az Új Teendő Hozzáadásának Logikája <a id="newTodoLogic"></a>

Most töltsük fel élettel a _"Hozzáad" gombot_.

> A `ContentView` struct-on __belül__, de a `body`-n __kívül__, hozz létre egy új, `private` metódust `addNewTask()` névvel. Ez fogja az új teendők felvételét intézni. 

> Ezen a függvényen belül elsőként ellenőrizzük, hogy a newTodoTitle nem üres-e (`.isEmpty` property)! Ha nem üres, hozzunk létre egy új `TodoItem` példányt a `newTodoTitle` értékével.

> Ezt az új példányt add hozzá a `tasks` tömbhöz az `.append()` metódussal.

> Végül állítsd vissza a `newTodoTitle` értékét egy üres stringre (__""__), hogy a beviteli mező kiürüljön.

> Most menj vissza a _"Hozzáad" gombodhoz_ a `body`-ban, és az eddig üres akció blokkjába hívd meg az `addNewTask()` metódust.

### Befejezett/Befejezetlen Teendők <a id="todoStateChange"></a>

Tegyük lehetővé, hogy a felhasználó egy koppintással elvégzettnek jelölhessen egy teendőt.
A `ForEach` ciklust módosítanod kell, hogy az elemeket bindinggal kezelje. 

> Keressük meg a `HStack`-et a `ForEach`-en belül, ami egy teendőt jelenít meg. Adjunk hozzá egy `.onTapGesture` modifiert.

Nézzük meg az onTapGesture() függvény fejlécét (Alt+klikk):

```
func onTapGesture(
    count: Int = 1,
    perform action: @escaping () -> Void
) -> some View
```

Látható, hogy két paramétert vár. A `count` azt adja meg, hány tap-nál triggereljen, az action paramétere pedig a futtatnadó closure. Továbbá láthatjuk, hogy visszatér `some View` típussal. Miért? Hogy tovább lehessen a nézet módosítókat chain-elni, pl:

```
}.onTapGesture {
	...                      
}.foregroundStyle(.blue)
```

> Az `.onTapGesture` akciójának blokkjában hívjuk meg a `task.isCompleted.toggle()` metódust. 

Ez automatikusan átváltja a logikai értéket az ellenkezőjére. A @State-nek köszönhetően a felület azonnal frissülni fog. Csekkoljuk le!

### A Törlés Funkció <a id="delete"></a>
Végül adjuk hozzá a klasszikus _"swipe to delete"_ funkciót.

>A `ForEach` ciklushoz adjunk hozzá egy `.onDelete` modifiert!

Ez a modifier egy függvényt / closure-t vár paraméterként. Hozzunk létre egyet! Az `addNewTask` metódushoz hasonlóan, hozzunk létre egy új, private metódust `deleteTask` névvel, ami egy `offsets` nevű `IndexSet` típusú paramétert vár, hiszen az `onDelete` is ilyen paraméterű függvényt vár (ellenőrizzük Alt+klikkel!). 

De mi az az `IndexSet`? Alt+klikk rajta, és megtudjuk! A paraméter megmondja, melyik sorokat / sort akarja a felhasználó törölni.

> A `deleteTask` függvény törzsében mindössze ennyit kell tehát írni: 

```swift
tasks.remove(atOffsets: offsets)
```

> Végül add meg ezt a metódust a módosítónak: `.onDelete(perform: deleteTask)`.


### Ellenőrzés

Ellenőrizzük az alkalmazást! Futtassuk szimulátoron (Play gomb a fejlécen). Nézzük meg, hogy minden funkció működik-e! Tudunk hozzáadni új teendőt? 

Tippek:

- A Command+K paranccsal lehet megjeleníteni / eltűntetni a szoftveres billentyűzetet. Ha a számító billentyűzeten kezdtek el írni, a szoftveres automatikusan el fog tűnni. Amikor feljön a billentyűzet, nem takarja ki a UI elemeket? Miért?
- Használjuk a Command+Nyilak parancsokat a szimulátor elforgatásához! Fekve is jól néz ki az alkalmazás?

### Önálló feladatok

Lehessen állítani a teendők fontosságát! Dokumentáció [itt](https://developer.apple.com/documentation/swiftui/picker). A megvalósítás lépései:

- Készíts egy enum-ot a fontosság lehetséges értékeivel! Az enum-nak legyen String associated value-ja, legyen CaseIterable (hogy értékein mint egy tömbön, végig lehessen iterálni), és legyen identifiable, amihez egy id kell majd: `var id: Self { self }`.
- A TODO-kat reprezentáló struktúrához adj hozzá egy priority változót!
- A cellákba rakj Picker-t! Tipp: a `.labelsHidden()` modifier-rel jobban fog kinézni!