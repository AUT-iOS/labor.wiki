# `iOS` alapú szoftverfejlesztés - Labor `11`

## A labor témája

* [ImagedNotes](#imagednotes)
  * [SwiftUI - CoreData](#swiftui-coredata)
  * [NewItemView](#newItemView)
  * [UIKit - ImagePicker](#imagePciker)
* [További vezetett feladatok](#tovabbi)
  * [ManagedObject manuális létrehozás](#managedobject-manual)
  * [Képek mentése és betöltése](#filemanager)
* [Önálló feladatok](#onallo-feladatok)

## ImagedNotes <a id="imagednotes"></a>

Ismét a CoreData-val fogunk dolgozni egy olyan SwiftUI projekt keretében, ami UIKit-es ViewControllert is fog használni. 

### SwiftUI - CoreData <a id="swiftui-coredata"></a>

> Hozzunk létre új projektet az iOS App sablont felhasználva SwiftUI felhasználói felületettel és CoreData használatával! A projekt neve legyen `ImagedNote`

<img src="labor_08/img/01_create_project.png" alt="01" style="width: 50%;"/>

> Próbáljuk ki az alkalmazást a szimulátorban! Lehetőleg hagyjunk meg pár bejegyzést a későbbi teszteléshez.

> És most nézzük végig, hogy milyen fájlok generálódtak!

1. `ImagedNote.xcdatamodel`

   Ugyanolyan "adatbázisséma", mint korábban. Annyi "extra" van vele, hogy már szerepel benne egy `Item` Entity, ami egy `timestamp` nevű `Date` típusú mezőt tartalmaz.

2. `Persistence.swift`

   Egy `NSPersistentContainer` típusú `container`-t tarlamazó `struct`, ami fel van készítve, hogy _Preview_ esetén a memóriából dolgozzon. Erre szolgál a `preview` változó, illetve az `init`-ben az `inMemory` paraméter.

3. `ImagedNoteApp.swift`

   Szokásos App(Delegate). Annyi különbséggel, hogy van benne egy `persistenceController` példány, amit megkap a `ContentView` mint `environment`-et. Mivel a `persistenceController` `struct` így egy kulccsal (`\.managedObjectContext`) hivatkozunk rá, hogy máshonnan is el lehessen érni ugyanezt a típust.

4. `ContentView`
  
   A `property`-k résznél van egy `@Environment` `wrapped property`, ami a `managedObjectContext`-ünkre hivatkozik `viewContext` néven.
   
   Ezalatt van egy `@FetchRequest` `wrapped property`, ami azért felelős, hogy előállítsa az alatta lévő `items` `property`nél használt `FetchedResults`-ot.

   A `body`-ban egy `List`-be ágyazott `ForEach`-et találunk, ami egy `NavigationLink`-en keresztül megjeleníti a kiválasztott elem tartalmát. 
   Az `.onDelete` modifier meghívja a `deleteItems` metódust, ami törli a megfelelő elemeket az `items`-ből. 

   Emellett a `.toolbar` modifierben van egy `ToolBar`-unk, amiben az `Edit` és az _Új elem létrehozása_ gombok találhatóak. Utóbbi az `addItem` metódust hívja meg, ha rákattintanak. 

### NewItemView <a id="newItemView"></a>

Bővítsük ki az alkalmazást, hogy az új elem létrehozásánál egy külön nézet nyíljon meg.

> Hozzunk létre egy új `SwiftUI View`-t `NewItemView` néven.

> Hozzunk létre egy `@Environment` `wrapped property`-t a `managedViewContext` eléréshez.

```swift
@Environment(\.managedObjectContext) private var viewContext
```

> Másoljuk át az `addItem()` metódust a `ContentView`-ból! A `ContentView`-ban már nem lesz szükség rá.

```swift
private func addItem() {
    withAnimation {
        let newItem = Item(context: viewContext)
        newItem.timestamp = Date()

        do {
            try viewContext.save()
        } catch {
            let nsError = error as NSError
            fatalError("Unresolved error \(nsError), \(nsError.userInfo)")
        }
    }
}
```

> A `body`-ban hozzunk létre egy gombot, ami meghívja az `addItem()`-et.

```swift
var body: some View {
    Button {
        self.addItem()
    } label: {
        Text("Add Item")
    }
}
```

> A `ContentView`-ban egészítsük ki a `TabBarItem`-et, hogy az új nézetünket jelenítse meg. Cseréljük le a `Button`-t egy `NavigationLink`-re.

```swift
ToolbarItem {
    NavigationLink(
        destination: NewItemView(),
        label: {
            Label("Add", systemImage: "plus")
        })
}
```

Remek, de hol a kép?

### UIKit - ImagePicker <a id="imagePciker"></a>

UIKit-ben nagyon egyszerűen el lehet érni a készülék fotóalbumát, amire egy beépített `SystemViewController`-t, a `UIImagePickerController`-t biztosít az iOS.

Ezt fogjuk most `SwiftUI`-ból használni.

> Első lépésként hozzunk létre egy új `Swift` fájt `ImagePicker` néven!

> Az `import Foundation`-t cseréljük ki `import SwiftUI`-ra!

> Hozzunk létre egy új `struct`-ot `ImagePicker` néven, ami megvalósítja a `UIViewControllerRepresentable`-t.

```swift
import SwiftUI

struct ImagePicker: UIViewControllerRepresentable {

}
```

> Hogy ne kapjunk hibaüzeneteket az Xcode-tól, valósítsuk meg az alábbi két metódust:

`func makeUIViewController(context: Self.Context) -> Self.UIViewControllerType`
Ez akkor hívódik meg, amikor létrejön a `View`-nk

`func updateUIViewController(_ uiViewController: Self.UIViewControllerType, context: Self.Context)`
Ez pedig akkor amikor,változik valami "érdekes" az alkalmazásban. Mivel csak képet akarunk kiválasztani, ennek a metódusnak meghagyjuk az üres törzset.

A konkrét megvalósításunk kicsit speciálisabb, mint az, amit a `protocol` előír:
```swift
func makeUIViewController(context: UIViewControllerRepresentableContext<ImagePicker>) -> UIImagePickerController {
        let picker = UIImagePickerController()
        return picker
    }
    
    func updateUIViewController(_ uiViewController: UIImagePickerController, context: UIViewControllerRepresentableContext<ImagePicker>) {
        
    }
```

Ha csak meg szeretnénk jeleníteni a `ViewController`-t már készen is lennénk, de mivel mi szeretnénk hozzáférni a kiválasztott képhez, még van egy kis dolgunk:

> Hozzunk létre a `struct`-on belül egy _nested_ `class`-t `Coordinator` névvel. Az osztályunk származzon le az NSObject-ból továbbá implementálja a `UINavigationControllerDelegate` és a `UIImagePickerControllerDelegate` `protocol`okat. Továbbá tartalmaz egy `ImagePicker` típusú `parent` nevű `property`-t, amit egy `init` segítségével be is lehet állítani.

```swift
class Coordinator: NSObject, UINavigationControllerDelegate, UIImagePickerControllerDelegate {
    let parent: ImagePicker
    
    init(_ parent: ImagePicker){
        self.parent = parent
    }
}
```

A `Coordinator` az az objektum, ami `UIKit`-es `ViewController`-ünkkel "tárgyal". Például ő valósítja meg a delegate-eket.

> Hogy ne kapjunk hibaüzenetet, egészítsük ki magát az `ImagePicker`-t is: Írjuk meg a `makeCoordinator()` metódust.

```swift
func makeCoordinator() -> Coordinator {
    Coordinator(self)
}
```

> Most, hogy van `Coordinator`-unk állítsuk be a `UIImagePickerController` `delegate`-jének a `makeUIViewController` metódusban:

```swift
let picker = UIImagePickerController()
picker.delegate = context.coordinator
return picker
```

Mielőtt rátérnénk a megfelelő delegate metódus implementálására, adjunk hozzá két property-t az `ImagePicker`-hez.

```swift
@Environment(\.presentationMode) var presentationMode
@Binding var image: UIImage?
```

Az első ahhoz kell, hogy majd el tudjuk tűntetni a `UIImagePickerController`-t
A második pedig a visszakapott képet fogja tárolni.

> Valsóítsuk meg a `Coordinator`-ban azt delegate metódust, ami akkor hívódik meg, amikor a felhasználó kiválasztottegy képet:

```swift
func imagePickerController(_ picker: UIImagePickerController, didFinishPickingMediaWithInfo info: [UIImagePickerController.InfoKey : Any]) {
    //kiolvassuk a képet
    if let uiImage = info[.originalImage] as? UIImage {
        parent.image = uiImage
    }
    //Eltűntetjük a nézetet
    parent.presentationMode.wrappedValue.dismiss()
}
```

> Térjünk vissza a `NewItemView`-ba

> Hozzunk létre egy `UIImage` típusú `optional @State property`-t, ami majd a visszaadott képet fogja tárolni.

```swift
@State private var inputImage: UIImage?
```

> A már meglévő `Button`-önket ágyazzuk be egy `VStack`-be.

> Helyezzünk el egy `NavigationLink`-et, _"Pick an Image"_ szöveggel, ami megjeleníti az újonnan létrehozott `ImagePicker`-ünket.

```swift
VStack {
    NavigationLink(destination: ImagePicker(image: self.$inputImage)) {
        Text("Pick an Image")
    }
    Button {
        self.addItem()
    } label: {
        Text("Add Item")
    }
}
```

Vágül jelenítsük meg az képet a `NavigationLink` helyén, amennyiben van értelme (nem `nil`)

```swift
if  inputImage != nil {
    Image(uiImage: inputImage!)
        .resizable()
        .frame(width: 200, height: 200, alignment: .center)
} else {
    NavigationLink(destination: ImagePicker(image: self.$inputImage)) {
        Text("Pick an Image")
    }
}
```

## További vezetett feladatok <a id="tovabbi"></a>

Most, hogy már van képünk, el is kellene menteni.

> Menjünk át a .xcdatamodeld-re és adjunk hozzá az `Item` entity-hez egy új `String` típusú attributumot, `imageName` névvel.


<img src="labor_08/img/02_imageName_datamodel.png" alt="01" style="width: 50%;"/>

Mivel nem szeretnénk az adatbázisban tárolni a képeinket, érdemesebb lenne kiegészíteni a generált ManagedObject leszármazottat, hogy fájlba mentse és betöltse a képeinket.

### ManagedObject manuális létrehozás <a id="managedobject-manual"></a>

Módosítsuk az adatmodelben lévő `Item` entity-t, hogy manuálisan generálódjon le a mögöttes kódja.

> Az adatmodelt megnyitva, jelöljük ki az `Item` entitást és az *Attribute Inspector*ban állítsuk át a *Codegen*-t *Manual/None*-ra!

<img src="labor_08/img/03_codegen_manual_.png" alt="01" style="width: 30%;"/>

> Ezután generáljuk le a leszármazottat! A felső menüsorból válasszuk ki az *Editor > Create NSManagedObject subclass...* menüpontot és egy `Next->Next->Create`-tel hozzuk létre a leszármazottakat.

Ha jól csináltuk két fájl fog megjelenni a projektben: `Item+CoreDataClass.swift` és `Item+CoreDataProperties.swift`

### Képek mentése és betöltése <a id="filemanager"></a>

> Nyissuk meg a `Item+CoreDataProperties.swift` fájlt majd adjuk hozzá a következő `computed property`-t:

```swift
 public var image : UIImage? {
 
 }
 ```

 > Ne felejtsük el hozzáadni az `import UIKit`-et a fájlhoz!

Az image lekérdezés során ki kell olvasnunk az `imageName`-ben tárolt fájlnevet a *Documents* könyvtárból

```swift
get{
    if let imageName = imageName {
        if let fileURL = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first?.appendingPathComponent(imageName) {
            do {
                let imageData = try Data(contentsOf: fileURL)
                return UIImage(data: imageData)
            } catch {
                print("Error loading image : \(error)")
            }
        }
    }
    return nil
}
```

Mielőtt a `set` ágat is beállítanánk adjunk hozzá egy metódust, ami kitörli a képet. Például ha esetleg törölnénk az `Item`-et...

```swift
public func deleteStoredImage()
{
    if let imageName = imageName {
        if let path = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first?.appendingPathComponent(imageName){
            //hogy lássuk, mit törölünk ki (szimulátorhoz)
            print("deleting:\(path)")
            try? FileManager.default.removeItem(at: path)
        }
    }
}
```

Végül adjuk meg a `set` ágát is az `image`-nek:

```swift
set{
    if let image = newValue {
        let newName = "\(UUID().uuidString).png"
        if let pngData = image.pngData(),
            let path = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first?.appendingPathComponent(newName) {
            try? pngData.write(to: path)
            if self.imageName != nil {
                deleteStoredImage()
            }
            self.imageName = newName
        }
    }
}
```

Most, hogy megvan a mentés és betöltés, jelenítsük is meg a képeket, illetve kezeljük le a hozzáadás és törlést.

> A `NewItemView`-ban egészítsük ki az `addItem` metódust, hogy a kiválasztott képet is elmentsük!

```swift
let newItem = Item(context: viewContext)
newItem.timestamp = Date()
newItem.image = self.inputImage
```

> Ha szeretnénk, hogy a hozzáadás után visszatérjünk a `ContentView`-ba, akkor adjuk hozzá a `NewItemView`-hoz a következő `@Environment` property-t:

```swift
@Environment(\.dismiss) var dismiss
```

Majd hívjuk meg az `addItem` végén:

```swift
    ...
        fatalError("Unresolved error \(nsError), \(nsError.userInfo)")
    }
    dismiss()
}
```

> Menjünk át a `ContentView`-ba és egészítsük ki a `ForEach`-t egy képpel, ami egy placeholdert  fog mutatni, ha nincs még kép az adatbázisban, vagy a képet.


> Ágyazzuk be a `NavigationLink` `label` Closure-jében lévő `Text`-et egy `HStack`-be majd adjunk hozzá egy-egy 30x30 képpont méretű képet. Az egyik akkor jelenjen meg, ha az `item` `imageName`-je `nil` és a `camera.metering.unknown` képet jelenítse meg, a másik meg a magát a képet:

```swift
HStack {
    if item.imageName != nil {
        Image(uiImage: item.image!)
            .resizable()
            .frame(width: 30, height: 30, alignment: .center)
    }
    else{
        Image(systemName: "camera.metering.unknown")
    }
    Text(item.timestamp!, formatter: itemFormatter)
}
```

> Végül egészítsük ki a `deleteItems` metódust. Azon belül is a szűrt tömbön végigiteráló `forEach`-et:

```swift
offsets.map { items[$0] }.forEach{
    $0.deleteStoredImage()
    viewContext.delete($0)
}
```

## Önálló feladatok <a id="onallo-feladatok"></a>

> Kategorizáljuk az egyes `Item`-eket. Vezessünk be egy új `Category` `Entity`-t, ami `Item`-eket tartalmaz.

> Bővítsük ki az alkalmazást egy CategoryListView-val, ahol az egyes kategriákat tudjuk listázni. Ha kiválasztunk egy kategóriát, akkor navigáljon át az alkalmazás az adott `Category`-hoz tartozó `Item`-ek listájához.
