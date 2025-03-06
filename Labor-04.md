## A Navigation Stack

A Navigation Stack vagy korábban Navigation View a UIKit-es Navigation Controller SwiftUI-os megfelelői, melynek célja egy stack-szerű navigáció megvalósítása.

### Navigation View
A `NavigationView`, mely az iOS 16-ig volt használatban, a következőképpen működött: A `NavigationView`-n belül kellett deifinálni azokat az elemeket - a `NavigationLink`-eket, ami tartalmazták azokat a `View`-kat ahová tovább lehetett navigálni.
A `NavigationLink` hasonlóan működik, mint a `Button`: Külön closure definiálja a viselkedést - ebben az esetben a külön megjelenő `View`-t - és magának a UI elemben a  megjelenítését. Ez utóbbit a `label` címkéhez tartozó closure-ben lehet definiálni.

```swift
struct MyNavView: View {
    var body: some View {
        NavigationView {
            VStack{
                Image(systemName: "globe")
                NavigationLink {
                    MyDetailView()
                } label: {
                    Text("Link text")
                }
            }
        }
    }
}
```

> Ha nem akarunk külön nézetet definiálni a `NavigationLink`-hez, akkor egy egyszerű `String`-gel is inicailizálhatjuk: `NavigationLink("Link Text")`

A nézet, ahová elnavigálunk:
```swift
struct MyDetailView: View {
    var body: some View {
        Text("Detail nézet")
        NavigationLink("SubDetail")
        {
            MyDetailView()
        }
    }
}
```

A `NavigationLink`-en belül bármilyen `View`-t átadhatunk. A fenti példában ez egyszerű `Text`. Arra viszont, fel kell készülni, hogy az átadott nézet teljes képernőn fog megjelenni, ahogy az az alábbi képen is látható.

<img src="labor_04/img/Image0.png" alt="01" style="width:20%; height:auto;">
<img src="labor_04/img/Image1.png" alt="02" style="width:20%; height:auto;">

### Navigation Stack

Az iOS 17-tel megjelent a `NavigationStack`, ami leváltotta a `NavigationView`-t. 

```swift
struct MyNavView: View {
    var body: some View {
        NavigationStack {
            VStack{
                Image(systemName: "globe")
                NavigationLink {
                    MyDetailView()
                } label: {
                    Text("Link text")
                }
            }
        }
    }
}
```

A módosítás azonban nem állt meg egy egyszerű átnevezésnél. A `NavigationStack`-kel bevezetésre került a `.navigationDestination` modifier, valamint a `path` paraméter, melyekkel már sokkal összetettebb navigációt lehet megvalósítani.

```swift
struct MyNavView: View {
    var body: some View {
        NavigationStack {
            VStack{
                Image(systemName: "globe")
                NavigationLink("Link Text",value:"destionation")
            }
            .navigationDestination(for: String.self){dest in
                MyDetailView()
            }
        }
    }
}
```

Az előnye ennek a kialakításnak, hogy több `NavigationLink`-et képes egységesen, egy helyen kezelni ez a fajta megoldás. Ilyenkor, a `value` paraméter típusa fogja azonsítani a modifier-t.

```swift
struct MyNavView: View {
    var sysImageNames = ["sun.min","cloud.rain","cloud","cloud.sun","wind"]
    
    var body: some View {
        NavigationStack {
            VStack{
                List(sysImageNames, id: \.self){imageName in
                    NavigationLink(value:imageName){
                        Image(systemName: imageName)
                    }
                }
            }
            .navigationDestination(for: String.self){imgName in
                MyDetailView(imageName: imgName)
            }
        }
    }
}
```
A `MyDetailView` ennek megfelelően a következőképpen alakul

```swift
struct MyDetailView: View {
    
    var imageName: String?
    
    var body: some View {
        if imageName != nil {
            Image(systemName: imageName!)
        }
        Text("Detail nézet")
    }
}
```

KÉP IDE

Ez már egész használható, de még nem férünk hozzá a navigációs stack-hez. Nem tudjuk, hogy milyen mélyen vagyunk a stack-ben és arra sem vagyunk képesek, hogy az egyszerű navigáción kívül lépkedjünk az egyes nézetek között. Erre ad megoldást a `path`, amit a `NavigationStack`-nek tudunk átadni.

A `path` gyakorlatilag bármilyen elemeket tartalmazó tömb lehet, feltéve, ha a benne tárolt elemek megvalósítják a  `Hashable` protcol-t. 
A Stack-en lévő nézetek, így már le tudják kérdezni a path-t. Feltéve, ha átadjuk nekik valahogy.
Erre az legegyszerűbb mód, ha egy `Binding` paraméterként átadjuk.

```swift
struct MyNavView: View {
    var sysImageNames = ["sun.min","cloud.rain","cloud","cloud.sun","wind"]
    
    @State var path: [String] = []
    
    var body: some View {
        NavigationStack(path: $path) {
            VStack{
                List(sysImageNames, id: \.self){imageName in
                    NavigationLink(value:imageName){
                        Image(systemName: imageName)
                    }
                }
            }
            .navigationDestination(for: String.self){imgName in
                MyDetailView(path:$path, imageName: imgName)
            }
        }
    }
}
```

Ha a navigation stack-re tevődő nézetbe (a példában MyDetailView) is teszünk egy `NavigationLink`-et, akkor már mélyebbre is tudunk menni a navigation stack-en és a `path` property-n keresztül el tudjuk érni a navigation stack-et és módosítani is tudjuk, ha kell.
Ahogy az a gomb meg is teszi, ha megjelenik.

```swift
struct MyDetailView: View {
    
    @Binding var path: [String]
    var imageNames = ["sun.min","cloud.rain","cloud","cloud.sun","wind"]
    var imageName: String?
    
    var body: some View {
        VStack{
            if imageName != nil {
                Image(systemName: imageName!)
            }
            Text("Detail nézet")

            if path.count > 3 {
                Button {
                    path = .init()
                } label: {
                    Text("Clear")
                }
            }
            Divider()

            Text("\(path.count), \(path.description)")
            HStack{
                ForEach(path, id: \.self) {imgName in
                    Image(systemName: imgName)
                }
            }
            List(imageNames, id:\.self){imageName in
                NavigationLink(imageName, value:imageName)
            }
        }
    }
}
```

Ugyanakkor, ha szeretnénk másfajta objektumokat is a navigation stack-re tenni, nem csak String-eket, akkor problémába ütközünk. Az alábbi kód nem fog rendesen működni.

```swift
struct MyNavView: View {
    var sysImageNames = ["sun.min","cloud.rain","cloud","cloud.sun","wind"]
    var colors: [Color]  = [.red,.blue,.green,.yellow,.orange]
    
    @State var path: [String] = []
    
    var body: some View {
        NavigationStack(path: $path) {
            VStack{
                List(sysImageNames, id: \.self){imageName in
                    NavigationLink(value:imageName){
                        Image(systemName: imageName)
                    }
                }
                List(colors, id: \.self){color in
                    NavigationLink(color.description, value:color)
                }
            }
            .navigationDestination(for: String.self){imgName in
                MyDetailView(path:$path, imageName: imgName)
            }
            .navigationDestination(for: Color.self){color in
                color
            }
        }
    }
}
```

Ennek megoldására az átadandó `path` típusát meg kell változtatni `NavigationPath`-re.

```swift
struct MyNavView: View {
    var sysImageNames = ["sun.min","cloud.rain","cloud","cloud.sun","wind"]
    var colors: [Color]  = [.red,.blue,.green,.yellow,.orange]
    
    @State var path = NavigationPath()
    
    var body: some View {
        NavigationStack(path: $path) {
            VStack{
                List(sysImageNames, id: \.self){imageName in
                    NavigationLink(value:imageName){
                        Image(systemName: imageName)
                    }
                }
                List(colors, id: \.self){color in
                    NavigationLink(color.description, value:color)
                }
            }
            .navigationDestination(for: String.self){imgName in
                MyDetailView(path:$path, imageName: imgName)
            }
            .navigationDestination(for: Color.self){color in
                color
            }
        }
    }
}
```

A `NavigationStack`-en és a `TabView`-n lévő nézetek fölött, illetve alatt navigációt segítő nézetek jelennek meg, amiknek a láthatóságát a  `.toolbar` modifier-rel lehet állítani.
```swift 
.toolbar(.hidden, for: .navigationBar)
```
A `NavigationStack` esetén minden nézethez lehet egy címet definiálni a `.navigationTitle` modifier-rel.
Ennek a méretét a `.navigationBarTitleDisplayMode` modifier-rel lehet állítani.
Amennyiben a modifier-t egy olyan View-ra alkalmazzuk, ami egy NavigationStack-en jelenik meg, úgy a title automatikusan megjelenik.
```swift
.navigationTitle("Detail")
.navigationBarTitleDisplayMode(.inline)
```
A toolbar-ok hátterét is be lehet állítani. 
Erre a `.toolbarBackground` modifier használandó
```swift
.toolbarBackgroundVisibility(.visible, for: .navigationBar)
```

## A TabView

Ha szeretnénk több nézetetet tab-osan megjeleníteni elég egy `TabView`-ba ágyazni őket.

```swift
struct MyTabsView: View {
    var body: some View {
        TabView{
            Color.red
            Color.yellow
            Color.green
        }
    }
}
```

Ugyanakkor ilyenkor még nem jelenik meg az alsó tab nézet.
Ehhez iOS 17-ig `.tabItem` modifier-eket kell használni.

```swift
struct MyTabsView: View {
    var body: some View {
        TabView{
            Color.red
                .tabItem{
                    Label("red",systemImage: "circle")
                }
            Color.yellow
                .tabItem{
                    Label("yellow",systemImage: "rectangle")
                }
            Color.green
                .tabItem{
                    Label("green",systemImage: "triangle")
                }
        }
    }
}
```

iOS 18-tól már `Tab`-okba ágyazva kell megjeleníteni az egyes nézeteket.

```swift
struct MyTabsView: View {
    var body: some View {
        TabView{
            Tab("red",systemImage: "circle"){
                Color.red
            }
            Tab("yellow",systemImage: "rectangle")
            {
                Color.yellow
            }
            Tab("green",systemImage: "triangle")
            {
                Color.green
            }
        }
    }
}
```

Ha szeretnénk tudni, hogy melyik elem van kiválasztva, állítsuk be a `selection` property-t a `TabView` létrehozásakor.

```swift
struct MyTabsView: View {
    @State var selection = 0
    var body: some View {
        TabView(selection:$selection){
            Tab("red",systemImage: "circle",value: 0){
                Color.red
            }
            Tab("yellow",systemImage: "rectangle", value: 1)
            {
                Color.yellow
            }
            Tab("green",systemImage: "triangle",value: 2)
            {
                Color.green
            }
        }
        .onChange(of: selection){
            print(selection)
        }
    }
}
```

## 4. Labor feladat
A feladat egy SwiftUI alkalmazás készítése, amely Tab bart használ, két listaelemeket tartalmazó tabból és egy részletes nézetből áll. Az adatok között adatkötést kell alkalmazni.

<img src="labor_04/img/HF_1.png" alt="HF_01" style="width:20%; height:auto;">
<img src="labor_04/img/HF_2.png" alt="HF_02" style="width:20%; height:auto;">

Támpontok:

- Használj NavigationStack-et a navigációhoz.
- Készíts egy List komponenst, amely az adatokból egy-egy NavigationLink-et hoz létre.
- A listaelemek kattinthatók legyenek, és nyissák meg a részletes nézetet.