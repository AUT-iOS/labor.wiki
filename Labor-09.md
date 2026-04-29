# iOS Labor 9 - Core Data, UserDefaults

A mai labor alkalmon perzisztens adattárolást viszünk a TODO alkalmazásunkba. Az apróbb értékeket UserDefaults-ban fogjuk eltárolni, míg a nagyobb objektumok (a TODO-k) tárolásához Core Data-t fogunk használni. A kedzőprojekt:

[MyTodo_kiindulo.zip](https://github.com/user-attachments/files/27218954/MyTodo_kiindulo.zip)

## Core Data stack

Hozzunk létre egy struktúrát `PersistenceController` néven, amelyen keresztül tudjuk majd a Core Data-t használni. Ezt az Xcode automatikusan létrehozza nekünk új projekt esetén, ha a `Storage` opció Core Data-ra van állítva, de mivel mi nem így hoztuk létre a projektet a félév elején, most nekünk kell hozzáadni:

```
import Foundation
import CoreData

struct PersistenceController {
	
}
```

Adjunk neki egy `shared` instance-t, amit singleton objektumként fogunk majd elérni az alkalmazáson belül:

`static let shared = PersistenceController()`

Továbbá adjunk neki egy `NSPersistentContainer` változót, amit az `init`-ben példányosítunk:

```
let container: NSPersistentContainer

init(inMemory: Bool = false) {
    container = NSPersistentContainer(name: "Model") // Core Data container
    if inMemory {
    	// For debugging
      	container.persistentStoreDescriptions.first!.url = URL(fileURLWithPath: "/dev/null")
    }
    container.loadPersistentStores(completionHandler: { (storeDescription, error) in
        if let error = error as NSError? {
            fatalError("Unresolved error \(error), \(error.userInfo)")
        }
    })
    container.viewContext.automaticallyMergesChangesFromParent = true
}
```

Nézzük mit adtunk hozzá:

- Shared instance: azért, hogy ugyanazt a Core Data container-t érjük el majd az egész alkalmazáson belül.
- `container`: ezen az objektumon keresztül tudunk perzisztens tárolást megvalósítani. Ez tölti be az **adatmodellt** (amit később fogunk létrehozni), manageli a **persistent store-t (magát az adatbázist)**, és a **viewContext-et**, amin keresztül tudunk majd műveleteket végezni.
- `inMemory`: teszteléshez illetve Preview-hoz jó, kizárólag memóriába ment, nem háttértárra. 
- `container.loadPersistentStores`: betölti az adatbázist. Az esetleges hibákat a megadott `completionHandler` closure-ben lehet lekezelni.
- `container.viewContext.automaticallyMergesChangesFromParent`: ez azt adja meg, hogy ha több contextet is létrehozunk, és egy másik context módosít valamit (pl. egy háttérszál végez egy műveletet, és saját context-en keresztül elmenti az eredményt), akkor a `viewContext` automatikusan szinkronba kerül, nem kell manuálisan frissíteni. Erre a funkcióra nem lesz szükségünk, de maradjon `true`, ahogy a sablonban is szokott lenni. 

Ezzel a "boilerplate" kóddal meg is vagyunk, tudjuk innentől használni a struktúrát adatok perzisztens mentésére és betöltésére. 

## PersistenceController a nézethierarchiában

Az imént létrehozott PersistenceController `shared` instanciáján keresztül fogjuk az adatok kezelését megvalósítani. Azért, hogy ezt majd elérjük a nézetekből, `EnvironmentObject`-ként fogjuk beinjektálni az alkalmazás belépési pontjánál. Referráljuk be az instanciát a `MyTodoApp.swift`-ben:

`let persistenceController = PersistenceController.shared`

Majd importáljuk a `CoreData`-t, és a `TodoView`-ra tegyük az alábbi modifiert:

`.environment(\.managedObjectContext, persistenceController.container.viewContext)`

Ez a modifier beinjektálja a `viewContext` property-jét a perzisztens controllernek, mint a `managedObjectContext` nevű környezeti változót, a TodoView-ba és annak gyerek nézeteibe. 

Most, hogy beinjektáltuk, adódik a kérdés, hogyan érjük el a nézeteinkben. Ehhez a `@Environment` property wrapper lesz segítségünkre. Navigáljunk a `TodoView`-ba, és vegyük fel a rá mutató property-t:

`@Environment(\.managedObjectContext) private var viewContext`

Figyeljük meg, hogy a key path alapján fogjuk megtalálni!


## Core Data model

Eddig elkészítettük a struktúrát amin keresztül az adatokat kezelni fogjuk, és be is injektáltuk a `shared` instanciát a nézet hierarchiába, viszont még nem mondtuk meg, milyen adatokat szeretnénk kezelni. Ezt egy adatmodell definiálásával tudjuk megtenni. Hozzunk létre új adatmodell file-t **Model.xcdatamodeld** néven (New file -> Data Model), és készítsük el a (mostani struktúránkkal azonos nevű) `TodoItem` entitást! 

<img width="914" height="241" alt="Képernyőfotó 2026-04-29 - 20 36 11" src="https://github.com/user-attachments/assets/517a7e9f-53c4-4578-8b76-cb5749c881c0" />


Ha ezzel megvagyunk, nyomjunk egy `Command+Shift+K` billentyűparancsot, majd buildeljük le a projektet. Az automatikus kódgenerálás ilyenkor megtörténik, létrejön a managed TodoItem osztály. Az eddig használt `TodoItem` struktúrát törölhetjük, mostantól nem fogjuk használni. 

Van azonban még egy dolog, amit érdemes megtenni. A most felvett attribútumok közül egyik sem opcionális, viszont a Core Data nem igazán támogatja az optional típusokat. Pontosabban a property-k lehetnek optional-ok és nem optional-ok, de azok a gyakorlatban legtöbbször optional-ként jönnek létre, és runtime error-t kapunk ha mégis `nil` lesz valaha is az értéke, ami hát... nem a legjobb, és semmiképp sem olyan, ahogy a swift kezeli az opcionális típusokat. A következőkkel viszont ki lehet küszöbölni a hibázás lehetőségét [forrás](https://tanaschita.com/20221114-how-to-handle-non-optional-core-data-values-in-swift/):

- Tegyük a `TodoItem` entitásunk `Codegen` beállítását `Manual / None`-ra.
- CMD + Shift + K
- Editor -> Create NSManagedObject Subclass...
- Hozzuk létre a kódot a `TodoItem`-hez.

Ekkor két file jelenik meg: 
- TodoItem+CoreDataClass.swift
- TodoItem+CoreDataProperties.swift

A `TodoItem+CoreDataProperties.swift` fájlban minden optional-t írjunk át nem optionalra! Ezután a `TodoItem+CoreDataClass.swift` fileba helyezzük el az osztályba ezeket:

```
@available(*, unavailable)
public init() {
    fatalError()
}

@available(*, unavailable)
public init(context: NSManagedObjectContext) {
    fatalError()
}

public override init(entity: NSEntityDescription, insertInto context: NSManagedObjectContext?) {
    super.init(entity: entity, insertInto: context)
}

public init(context: NSManagedObjectContext,
            id: UUID,
            title: String,
            createdAt: Date,
            priorityKey: String,
            descriptionDetails: String = "",
            isCompleted: Bool = false,
            dueDate: Date = Date()) {
    let entity = NSEntityDescription.entity(forEntityName: "TodoItem", in: context)!
    super.init(entity: entity, insertInto: context)
    self.createdAt = createdAt
    self.title = title
    self.priorityKey = priorityKey
    self.dueDate = dueDate
    self.isCompleted = isCompleted
    self.id = id
    self.descriptionDetails = descriptionDetails
}
```

Ezzel gyakorlatilag letiltottuk az alapértelmezett initek használatát, és helyette az általunk létrehozottal fogjunk kényelmesen új objektumokat létrehozni.

Ezután sok hibát fogunk kapni, ezeket majd javítjuk...

## Todo-k lekérése a `TodoView`-ban

Kezdjük el a nézeteink átírását, hogy a Core Databan tárolt adatokkal dolgozzanak. Most talán több labort teljesítő emberben felbukkant (teljesen jogosan) a red flag, hogy miért kell a nézetekhez nyúlnunk ha az adatokat akarjuk kicserélni, de ez sajnos (jelenleg) a default SwiftUI + Core Data integráció, az adatok lekérdezését végző `@FetchRequest` objektumok a nézetekben szerepelnek. 

Kezdjük a `TodoView`-val, tároljuk itt az összes `TodoItem`-et, a `creationDate` szerint növekvő sorrendben (legkorábbi legelöl):

```
@FetchRequest(
    sortDescriptors: [NSSortDescriptor(keyPath: \TodoItem.createdAt, ascending: true)],
    animation: .default)
private var items: FetchedResults<TodoItem>
```

Ezt tehát egy `@FetchRequest` property wrapperrel ellátott `FetchedResults<TodoItem>` típusú propertyben tudjuk eltárolni. Figyeljük meg, hogy a property wrappernek adhatunk meg property-ket:
- A `sortDescriptors` egy `[NSSortDescriptor]` típusú tömböt vár, amiben a sorrendezés szempontjai szerepelnek. Mi most egyetlen szempontot adunk meg, a `TodoItem` példányok `createdAt` property-jét rangsorolja, növekvő sorrendben.
- `animation`: milyen animációt használjon az adatok megváltozásakor.
- Ezen a kettőn kívül van még egy property amit állíthatunk, ellenőrizzük is le, pl. Alt+Klikkel az `animation`-ön . Ez a ` predicate: NSPredicate?`, amivel még foglalkozni fogunk később, és a szűrést teszi lehetővé.

Importáljuk a CoreData-t, majd adjunk hozzá a nézethez két segéd függvényt, amik adatokat fognak felvenni és törölni:

```
private func addItem() {
    let priorityKey = switch newTodoPriority {
    case .low: "low"
    case .medium: "medium"
    case .high: "high"
    }
    withAnimation {
        let newTodo = TodoItem(context: viewContext,
                               id: UUID(),
                               title: newTodoTitle,
                               createdAt: Date(),
                               priorityKey: priorityKey,
                               descriptionDetails: "",
                               isCompleted: false,
                               dueDate: newTodoDueDate)
        
        do {
            try viewContext.save()
        } catch {
            let nsError = error as NSError
            fatalError("Unresolved error \(nsError), \(nsError.userInfo)")
        }
    }
}

private func deleteItems(offsets: IndexSet) {
    withAnimation {
        offsets.map { items[$0] }.forEach(viewContext.delete)
        do {
            try viewContext.save()
        } catch {
            let nsError = error as NSError
            fatalError("Unresolved error \(nsError), \(nsError.userInfo)")
        }
    }
}
```

Előbbi a nemrég trükkösen létrehozott inicializálónkat használja, figyeljük meg! Olvassuk át a két függvényt, győződjünk meg róla, hogy értjük mit csinálnak. 

### Folytassuk

- Mindenhol, ahol a viewModel-ben tárolt task-ot akarjuk elérni, cseréljük le az `items`-re. Az üresség figyelését (`if items.isEmpty`) pedig töröljük ki, ha nincsenek teendők, akkor is jelenjen meg a lista.

A navigációnál:

```
ForEach(items) { item in
    NavigationLink(value: item.id) {
        TodoRowView(task: item)
    }
}.onDelete(perform: deleteItems)
```

Új todo létrehozásakor:

```
if !newTodoTitle.isEmpty {
    addItem()
    newTodoTitle = ""
}
```

Detail nézetre navigáláskor:

```
if let task = items.first(where: { $0.id == id }) {
    TodoDetailView(task: task)
}
```

És a **toolbar**-nál is. Ekkor ezzel a nézettel végeztünk!

## TodoDetailView

Mind a `task`-ot, mind a `viewModel`-t törölhetjük, helyette a taskot így kapjuk meg:

`@ObservedObject var task: TodoItem`

Írjuk át a `description` property-t `descriptionDetails`-re:

`TextEditor(text: $task.descriptionDetails).frame(minHeight: 100)`

Azt a ToolbarItem-et, ami a törlésért felelős, töröljük ki, illetve a preview-t is kommenteljük ki.

Még a pickert kell egy kicsit átírni, most nem a legszebb megoldásunk lesz:

```
Picker("Prioritás", selection: $task.priorityKey) {
    ForEach(priorities, id: \.self) { priority in
        Text(priority)
            .tag(priority)
    }
}
```

És vegyünk fel egy `let priorities = ["low", "medium", "high"]` tömböt a nézetben.

Ezzel elvileg megvagyunk a részletes nézettel.

## TodoRowView

`@Binding` helyett ismét használjuk a `@ObservedObject` property wrappert:

`@ObservedObject var task: TodoItem`

A Preview-t kommenteljük ki. 

A Picker-t itt is át kell írni: 

```
switch task.priorityKey {
case "high":
    Image(systemName: "exclamationmark.3")
case "medium":
    Image(systemName: "exclamationmark.2")
case "low":
    Image(systemName: "exclamationmark")
default:
    EmptyView()
}
```

## Mentés a háttérbe kerüléskor

Jelenleg csak új todo hozzáadásánál és törlésénél mentődik a `viewContext`. Oldjuk meg, hogy az alkalmazás háttérbe kerülésénél is mentődjön. Ehhez vegyük fel a `@Environment(\.scenePhase) private var scenePhase` környezeti változót a `TodoView`-ba, és a következő modifiert rakjuk valamelyik nézetre benne:

```
.onChange(of: scenePhase) { _, newPhase in
    if newPhase != .active {
        do {
            try viewContext.save()
        } catch {
            print(error.localizedDescription)
        }
    }
}
```

## AppStorage használata

SwiftUI-ban az apró key-value párok tárolására használhatjuk a `@AppStorage`-et, ami egy wrapper a `UserDefaults` fölött. Töröljük a `SettingsViewModel` file-t, és a benne tárolt értékeket tároljuk `@AppStorage` segítségével közvetlen a nézetben. Ehhez kis segítség [itt](https://www.hackingwithswift.com/quick-start/swiftui/what-is-the-appstorage-property-wrapper).

