# iOS laboratórium 4

Ezen a laboron az alkalmazáson belüli navigációval foglalkozunk.

## Kiinduló projekt

Kezdésnek töltsük le az alábbi linkről a kiinduló projektet, mely az előző labor végi állapotot tükrözi. 

[MyTodo_kiindulo.zip](https://github.com/user-attachments/files/25929638/MyTodo_kiindulo.zip)


## Részletes nézet kialakítása

> A `TodoItem` struktúránkba vegyünk fel egy `description` String property-t, amiben majd bármilyen szöveges megjegyzést lehet tárolni. 

> Hozzunk létre új nézetet `TodoDetailView` néven.

> A nézethez tartozzon egy `task` property, ami legyen `@Binding`, hiszen majd módosítani szeretnénk. 
> 
> Egészítsük ki a `Preview`-t, hogy működjön. Pl: 

```
#Preview {
    NavigationStack {
        TodoDetailView(task: Binding.constant(TodoItem(title: "Example todo", isCompleted: true)))
    }
}
```

Hozzuk létre a következő UI-t:

<img width="238" height="449" alt="Képernyőfotó 2026-03-10 - 17 12 58" src="https://github.com/user-attachments/assets/d7f74793-aae2-422b-bf01-51516e31da8d" />

Ehhez a következőket kell hozzáadnunk:

- Egy `List`, benne három `Section`. A `Section` taglalja a listánkat, azt szekciókra bonthatjuk egy adott header-rel, akárcsak az iOS beállítások appjában.

	Az első `Section`:
	
	```
	Section(header: Text("Feladat címe")) {
   		TextField("Todo címe", text: $task.title)
   	}
	```

	A Prioritásos `Section`:
	
	```
	Section(header: Text("Prioritás")) {
	    Picker("Prioritás", selection: $task.priority) {
	        ForEach(Priority.allCases) { prio in
	            Text(prio.rawValue)
	        }
	    }
	}
	```
	
	Végül a harmadik, Megjegyzések `Section`, ahol használjunk `TextEditor`-t többsoros szövegszerkesztéshez! Használata nagyon hasonló a `TextField`-hez, ugyanúgy egy `text` paramétert vár, ami egy `Binding<String>`, lásd dokumentáció:
	
	```
	init(text: Binding<String>)
	```
	
	> Írjuk meg a harmadik `Section` kódját is! Tegyünk rá egy `.frame(minHeight: 100)` modifiert, hogy magasabb legyen, így jelezve a felhasználónak, hogy ide többsoros szöveget írhat be.

- A `List`-re kerülni fog két `ToolbarItem` is. Az elsővel a feladatot lehet megjelölni elvégzettként / nem elvégzettként, míg a másodikkal majd törölni lehet az adott feladatot. 

	Első körben aggassuk rá a listára a `toolbar` modifiert, majd abban először az első gombot adjuk hozzá:
	
	```
	ToolbarItem(placement: .topBarTrailing) {
        Button {
            task.isCompleted.toggle()
        } label: {
            Label {
                Text(task.isCompleted ? "Teljesítés visszavonása" : "Teljesítés")
            } icon: {
                Image(systemName: task.isCompleted ? "checkmark.circle.fill" : "checkmark.circle.dotted")
            }

        }.tint(.green)
    }
	```
	
	Majd a második, törlésért felelőset:
	
	```
	ToolbarItem(placement: .topBarTrailing) {
        Button(role: .destructive) {
        	// TODO: perform deletion
        } label: {
            Label {
                Text("Törlés")
            } icon: {
                Image(systemName: "trash")
            }.labelStyle(.titleAndIcon)
        }.tint(.red)
    }
	```
	
Ezzel el is készült a nézet, nézzük meg az újdonságokat, amikkel eddig még nem találkoztunk:

- `Section`: ezt már kiveséztük
- `TextEditor`: ezt is...
- `Button(role: .destructive)`: Ez a gomb viselkedését nem változtatja meg, azt jelezzük vele, hogy a gomb valamilyen destruktív (pl. törlés) műveletet indít. Ez alapján néha a SwiftUI ügyeskedik vele, pl. máshogy formázza vagy csoportosítja a többi destruktív gombbal. Jelen esetben nem igazán van látható hatása, de ennek ellenére érdemes jelezni. 


## Törlés a részletes nézetből

Jelenleg a részletes nézetünk törlés gombja nem csinál semmit, foglalkozzunk most ezzel. Jelenleg a nézetnek egyetlen `@Binding var task: TodoItem` property-je van, ezen keresztül viszont nem tudjuk törölni önmagát. Mivel jelenleg nem használunk perzisztens adattárolást, és minden teendőnk a `TodoViewModel`-ben van, ezért ahhoz kéne hozzáférni, hogy onnan törölni tudjunk. Ez nem a legszebb megoldás, de majd javítjuk, mikor perzisztensen tároljuk majd az adatokat.

A feladat tehát elérni a `TodoViewModel`-t a `TodoDetailView` nézetből. De hogyan kéne felvenni ezt a property-t? Kézenfekvő lenne `@State`-ként felvenni, hiszen a `TodoView`-ban is így vettük fel, de ez helytelen volna, hiszen az ott létrehozott objektum nem ehhez a nézethez tartozik, nem ő birtokolja. Átadhatnánk ugyanúgy `@Binding`-ként, azonban olyan esetekre, mikor egy `@Observable` class-t szeretnénk gyerek nézetnek átadni úgy, hogy az átadott objektum property-jeit is tudja módosítani, külön property wrapper van: `@Bindable`. Vegyük tehát fel így!


`@Bindable var viewModel: TodoViewModel`

Következő lépésként kell nekünk egy metódus a view modelen belül, ami egy adott teendőt kivesz a listából. Írjuk most ezt meg:

```
func removeTask(_ task: TodoItem) {
	tasks.removeAll { $0.id == task.id }
}
```

Majd ezt a metódust hívjuk meg a törlés gombnál.

## Részletes nézet bekötése

Jelenleg a `TodoView`-ban a teendők így szerepelnek:

```
List {
    ForEach($viewModel.tasks) { $task in
        TodoRowView(task: $task)
    }.onDelete(perform: viewModel.deleteTasks)
}
```

Ehelyett szerepeljen az adott sorban egy `Label` a teendő címével és egy ikonnal attól függően, hogy elvégzett-e. A sort megérintve pedig navigáljon el az alkalmazás a részletes nézetre. Ezt a viselkedést a `NavigationLink` segítségével érhetjük el, aminek definíciója:

```
struct NavigationLink<Label, Destination> where Label : View, Destination : View
```

Az inicializálója:

```
init(
    @ViewBuilder destination: () -> Destination,
    @ViewBuilder label: () -> Label
)
```

Láthatjuk, hogy egy destination nevű closure-t vár, amelyben a cél nézetet adhatjuk meg, illetve a label paramétere szabályozza a megjelenését a listában. Hozzuk létre a `NavigationLinket` a `ForEach`-en belül:

```
NavigationLink {
    TodoDetailView(task: $task, viewModel: viewModel)
} label: {
    Label {
        Text(task.title)
    } icon: {
        Button(action: {
            task.isCompleted.toggle()
        }, label: {
            Image(systemName: task.isCompleted ? "checkmark.circle.fill" : "checkmark.circle.dotted")
        }).buttonStyle(.borderless)
    }
}
```

> Töröljük a projektből a `TodoRowView`-t, már nincs rá szükségünk.

Ellenőrizzük most a működést. Ha mindent jól csináltunk, minden helyesen működik, egy dolgot leszámítva: ha a részletes nézeten töröljük az adott teendőt, érdemes lenne visszanavigálni a szülő nézetbe. Ezt a következőképp tudjuk megtenni:

> Vegyünk fel egy új Environment variable-t a részletes nézetünkbe:

`@Environment(\.dismiss) private var dismiss`

Nézzük, mit is vettünk fel pontosan:

- `@Environment` property wrapper: a nézet környezeti változóiból tud kiolvasni elemeket.
- `\.dismiss`: key path a `dismiss` nevű környezeti változóhoz, ami egy függvény. Amennyiben `NavigationStack`-et használunk, ezt meghívva tudunk visszalépni egyet a szülő nézetbe, vagy ha modális megjelenítést választunk (alulról felcsúszik a nézet), akkor is ezzel tudunk visszalépni.


> Hívjuk meg a dismiss-t a törlés gomb megnyomása után, miután az adott teendőt kitöröltük a tömbből!


## Önálló feladatok

### Prioritások megjelenítése a lista soraiban

Valósítsd meg az alábbi kinézetet:

<img width="288" height="168" alt="Képernyőfotó 2026-03-12 - 8 30 34" src="https://github.com/user-attachments/assets/772205d3-848c-4beb-b613-8ed98e4dfcc3" />


Tippek:

- Jelenleg a sorok egy Label-t tartalmaznak `title` illetve `icon` paraméterekkel. A `title` jelenleg egyetlen `Text` a teendő címével, de lehetne ide tenni bármi mást is...
- Használd a következő SFSymbol-okat a felkiáltójelekhez: `exclamationmark`, `exclamationmark.2`, `exclamationmark.3`
- Érdemes a `switch` nyelvi elemet használni, hogy a prioritás értékétől függően add meg a szimbólumot.

### Navigálás egy másik módszerrel...

Alt+klikkeljünk a `TodoView`-n belüli `NavigationLink`-re. Láthatjuk, hogy jelenleg a következő inicializálót használjuk: 

```
init(
    @ViewBuilder destination: () -> Destination,
    @ViewBuilder label: () -> Label
)
```

azaz megadjuk a célállomást, és hogy hogyan nézzen ki a "link" oda. Ezt a viselkedést azonban máshogy is megvalósíthatjuk, nevezetesen `path`-alapú navigációval. Nézzük, hogyan:

> Első lépésként hozzunk létre egy `NavigationPath` objektumot: `@State private var path = NavigationPath()`

> Majd vigyük a `NavigationStack`-et az alkalmazás belépőpontjától a `TodoView`-ba. Töröljük a belépőpontból, és a `TodoView` body-n belüli `VStack`-et csomagoljuk be így:

```
NavigationStack(path: $path) {
	VStack { ... }
}
```

> Következő lépésként a `NavigationLink` inicializálóját le fogjuk cserélni erre, ami egy `value`-t vár és egy `label`-t:

```
nonisolated
init<P>(
    value: P?,
    @ViewBuilder label: () -> Label
) where P : Decodable, P : Encodable, P : Hashable
```

Mivel a `label` már most is meg van adva neki, egy pontos, sebészi precizitással elvégzett első paraméter cserével hamar ki tudjuk cserélni. A `value` legyen a `task.id`, a vége így kéne kinézzen:

```
NavigationLink(value: task.id) {
	Label { ...
```

Ezután már csak ezt a monstrumot kell ráaggatni a `List`-re:


```
.navigationDestination(for: UUID.self) { id in
    if let $task = // TODO: kikeresni a megadott taskot az id alapján {
        TodoDetailView(task: $task, viewModel: viewModel)
    } else {
        ContentUnavailableView {
            Label("Nem ismert todo!", systemImage: "exclamationmark.magnifyingglass")
        } description: {
            Text("Nem találjuk a kiválasztott todo-t!")
        }
    }
}
```

Nézzük mi a fenét csináltunk:

- A `NavigationStack` eddig egy `root` paramétert kapott, a gyökér nézetet. Most egy `path` paramétert is kap, amin keresztül további nétekeket tudunk bele pakolgatni
- A `NavigationLink` inicializálóját kicseréltük arra a variánsra, mely nem a célállomást kapja meg, hanem egy `value`-t fog a `path`-ra helyezni. 
- Végül a `.navigationDestination` modifier figyeli, ha módosul a `path`, és amennyiben oda egy `UUID` objektum kerül, megkeresi az `id` alapján a hozzá tartozó `TodoItem`-et, és ha létezik, akkor elnavigál a részletes nézetre. 

Láthatjuk, hogy jelen esetben ez a megoldás sokkal körülményesebb, mint az előző, viszont vegyük észre a potenciált benne: a `path`-ra különféle objektumokat pakolgathatunk, akár többet is, és az appon belül eszerint fel tudunk építeni egy deep linket valamilyen al-alnézetre, illetve programmatikusan is tudjuk szerkeszteni, míg az előző megoldásunkhoz mindenképpen kellett az, hogy a felhasználó megérintse az adott sort. 

Ellenőrizzük a működést!

### EditButton

Levezető feladatként állítsuk be, hogy az `EditButton` csak akkor legyen látható, ha nem üres a listánk.