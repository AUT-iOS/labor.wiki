# iOS Laboratórium 3

Ezen a laboron a SwiftUI adatkötési módszereivel ismerkedünk meg.

## Kiinduló projekt
Az előző labort fogjuk továbbfejleszteni, így első lépésként töltsük le a múltheti laboron elkészült projektet:

[MyTodo_Kiindulo.zip](https://github.com/user-attachments/files/25719778/MyTodo_Kiindulo.zip)


## Projektstruktúra átalakítása

Az eddig elkészített alkalmazás működik, de a logika javarésze a `ContentView.swift`-ben van, holott nem feltétlen lenne ott a helye. SwiftUI alkalmazások architektúrájának MVVM (Model, View, ViewModel) architektúrát szoktak javasolni, melyben a

- Model réteg tartalmazza az adatokat és az üzleti logikát
- A View csak a megjelítésért felel
- Míg a ViewModel összeköti a View-t és a Model-t, a kettő között hidat képezve. 

A model réteg a mostani alkalmazásban jól elkülönül a TodoItem file-ban, de a View tartalmaz olyan logikát, melynek nem ott lenne helye, pl. sorok törlése. Eszerint a mostani laboron akövetkező átalakítások szükségesek:

- Hozzunk létre a három rétegnek megfelelő három mappát.
- Pakoljuk át a meglévő fájlokat a megfelelő helyre
- Hozzuk létre a ViewModel réteget, és kössük össze a Model-t a View-val az MVVM architektúra szerint!

### Mappák létrehozása

> Új mappát a fájlokon történő jobb klikk után tudunk létrehozni. 

> Mozgassuk a Priority `enum`-ot új fájlba! Ehhez jelöljük ki a hozzá tartozó kódot, majd jobb klikk -> Refactor -> Extract selection to file.


## ViewModel

Álljunk neki szétszedni a `ContentView`-t, és létrehozni egy ViewModel réteget!

> Először a `body`-n belül töröljük ki azt a feltételt, hogy ha üres a lista, akkor `EmptyView` jelenik meg. 

Ha ez elrontaná az intentálását a kódnak, hasznos shortcut a `Control+I`, amely a kijelölt kódsorokat megfelelően beindentálja.

> Nevezzük át a `ContentView` nézetünket `TodoView`-ra! (Jobb klikk -> Refactor -> Rename, majd kiválasztjuk, mely előfordulásait akarjuk átnevezni)

> Hozzunk létre a ViewModel mappán belül egy `TodoViewModel.swift` file-t, azon belül pedig egy azonos nevű osztályt!

### Nézzük meg, miket kéne ide áthozni:

- `@State private var tasks: [TodoItem]`

Jelenleg ez állapotváltozóként van felvéve, de gondoljunk arra, hogy mi lesz, ha egyszer majd perzisztensen szeretnénk ezt tárolni, vagy ha más nézetekben is hozzá szeretnénk majd férni? Ennek nem a nézetben van a helye, hiszen az csak a megjelenítésért felel. Ezt tehát majd vigyük át!

- `@State private var newTodoTitle: String` 

Ez a `TextField` szövegét tárolja, tehát csak a nézetre vonatkozik, hozzá tartozó állapotváltozó. Ehhez tehát nem kell nyúlni. 

- `addNewTask()` és `deleteTasks(offsets:)` Ezek a függvények az adatokat módosítják, így semmi keresnivalójuk a nézetben!

 
### Vigyük át a megfelelő elemeket

Célszerű a két file editort egymás mellé tenni! Ezt a `Control+Command+T` parancssal, vagy pedig a jobb felső sarokban lévő `+` jellel lehet megtenni.

> 1. Vigyük át a `tasks` tömböt!

Ekkor hibát kapunk, hogy nem ismeri a fordító a `@State` attribútumot. Erre egy megoldás a SwiftUI importálása, de erre semmi szükség! Nézzük meg a `@State` dokumentációját:

`A property wrapper type that can read and write a value managed by SwiftUI.`

Mivel már nem a SwiftUI fogja kezelni a tömböt, hanem egy property az osztályunkban, nem kell többé a `@State` attribútum. Távolítsuk el!

> Vigyük át az `addNewTask()` és `deleteTasks(offsets:)` függvényeket.
> 
> A `newTodoTitle`-val kapcsolatos logikát töröljük, hisz az a változó nem itt lakik. Helyette kapja meg az új címet paraméterként.
> 
> Oldjuk meg a `remove(atOffsets:)` problémát! Mivel a függvény a SwiftUI-ban van definiálva, és nem szép azt beimportálni, használjuk a `remove(at:)` azon változatát, ami a Foundation-ben benne van:

```
func deleteTasks(offsets: IndexSet) {
	for idx in offsets {
		tasks.remove(at: idx)
	}
}
```

### Javítsuk meg a TodoView-t

Térjünk át a TodoView-ra!

> Adjunk neki `viewModel` néven új `@State` property-t, majd írjuk át, hogy az átvitt logikához már a `viewModel` megfelelő elemeit használja! Ne feledkezzünk meg a `newTodoTitle.isEmpty` ellenőrzésről sem!

Ekkor a kódnak már fordulnia kell. Ellenőrizzük a működést! Indítsuk el szimulátorban, vagy a Preview panelon nézzük meg, hogy megfelelően működik-e az app!

Ha mindent jól csináltunk, azt fogjuk látni, hogy nem! Tegyük a következőket:

- Kommenteljük ki ideiglenesen a `newTodoTitle = ""` sort.
- Próbáljunk hozzáadni új elemeket. Látszólag nem fog működni, viszont ha a hozzáadás után módosítjuk a `TextField` szövegét, hirtelen megjelennek az új sorok.

Ez azért van, mert amikor megváltozik a `newTodoTitle`, akkor a UI frissül, hiszen `@State` állapotváltozó. De miért nem frissül a UI, ha a szintén `@State` `viewModel` változónk task-jai megváltoznak? Azért, mert külső objektumokat el kell látni a `@Observable` annotációval, melynek hatására a SwiftUI értsítést kap, ha bármely tagváltozója megváltozik! (Erről bővebben előadáson volt szó)

> Tegyük a ViewModel osztályunk elé az annotációt! Vegyük ki a kommentet amit ideiglenesen tettünk be! Ellenőrizzük, most már megfelelően működik-e!

## Önálló feladatok

### Listaelem nézet kiszervezése

A SwiftUI fileok elég nagyra nőhetnek, ha mindent egybe pakolunk be, így célszerű a kisebb, esetleg önmagukban is felhasználható részeket kiszervezni önálló nézetekbe. Most ezt fogjuk tenni a TODO lista soraival!

> Hozzunk létre egy új SwiftUI filet `TodoRowView` néven, és vigyük át a lista sor nézetet!

Ekkor természetesen sok minden el fog törni, javítsuk meg ezeket szépen sorban. Nézzük az újonnan létrehozott `TodoRowView`-t. Az egyes soroknak meg kell kapniuk a `TodoItem`-eket, sőt, azokat módosítaniuk is kell. Ilyenkor a nézetnek `@Binding`-ként kell definiálnia a property-t:

> `@Binding var task: TodoItem`

Ezután már csak a Preview-t kell helyrehozni, hogy ez a nézet teljes legyen.

> Ehhez adjunk be neki egy konstans Binding-ot, ez elég ahhoz, hogy a kinézetet ellenőrizzük:

```
#Preview {
    TodoRowView(task: Binding.constant(TodoItem(title: "Example todo")))
}
```

Fontos kérdés: Ha egyszer egy @Binding-ot adunk át a nézetnek, miért kell mégis a Picker-en belül "újra" Bindingot csinálni a `$task.priority`-val? Azért, mert `@Binding var task: TodoItem` önmagában nem binding, a `@Binding` csak egy property wrapper: a `$task`-kal elérjük a property wrapper projektált értékét, ami viszont már egy `Binding<TodoItem>`!

Ezzel a nézettel meg is vagyunk, a szülő nézetben csak létre kell hozni a sorokat:

> `TodoRowView(task: $task)`


### Button

A `TodoView`-ban a hozzáadás gomb jó lenne, ha tartalmazna egy `+` ikont is. Az ikon + szöveg párosra pedig van SwiftUI nézet: `Label`. Cseréld le a gomb inicializálót a következőre:

```
init(
    action: @escaping @MainActor () -> Void,
    @ViewBuilder label: () -> Label
)
```

És adj meg neki egy `Label`-t, ami egy plusz jelet és a "Hozzáad" szöveget tartalmazza!


### ContentUnavailableView

Amennyiben nincsen egyetlen todo sem felvéve, üresség tátong a lista helyén. Rakjunk be logikát: amennyiben nincsen egyetlen felvett todo sem, akkor a lista helyett jelenjen meg egy `ContentUnavailableView`. [Dokumentáció](https://developer.apple.com/documentation/swiftui/contentunavailableview) 


### NavigationStack

> Csomagold be az egész `TodoView`-t egy `NavigationStack`-be az alkalmazás belépési pontjánál! 
> 
> ```
> NavigationStack {
>	TodoView()
> }
> ```

A jövőben ezt fogjuk használni oldalak közötti váltogatásokra, most csak az esztétikai előnyei miatt használjuk! 

> A todo lista feletti title-t szedjük ki, és helyette a VStack-re rakjuk rá a `.navigationTitle` modifiert! Az eredményért futtassuk szimulátorban az alkalmazást!


### Liquid Glass toolbar

A listákra lehet továbbá toolbar-okat helyezni, ahova egyéb, a listához kapcsolódó UI elemeket lehet helyezni. Alakítsuk át a `TextField`-ből és `Button`-ból álló `HStack`-et, hogy implementálja a modern Liquid Glass design-t, és toolbar-ban kapjon helyet. A megvalósítás lépései:

- A VStack-en `.toolbar` modifier.
- Bele egy `ToolbarItemGroup`.
- Bele mehet a `TextField` és a `Button`.
- A `Button` stílusa legyen `.buttonStyle(.glassProminent)`

Ezzel a jelenlegi "mini" alkalmazásunk adaptálta a Liquid Glass designt. Annyi szépséghiba van még, hogy a `TextField`-ben a szöveg bal oldalán nincs elég hely, zavaróan közel van a szövegdoboz végéhez. 

> Adjunk a `TextField`-hez 8 egységnyi paddingot, csak a `leading` oldalára! Emlékeztetőül az inicializáló (alt+klikkel is előjön):
> 
> ```
> func padding(
>    _ edges: Edge.Set = .all,
>    _ length: CGFloat? = nil
> ) -> some View
> ```

### Edit button

Tegyünk jobb felülre a toolbarba egy `EditButton`-t! Nézzük meg, működik-e a szerkesztés!