# `iOS` alapú szoftverfejlesztés - Labor `8`

## A labor témája

A laboron kipróbáljuk, hogy működik az `async` végrehajtás, és mit tud a `SwiftData`. Ehhez le fogunk tölteni random felhasználói adatokat, amik közül a nekünk tetszőket meg is jelenítjük.

> Hozzunk létre új projektet az iOS App sablont felhasználva SwiftUI felhasználói felületettel de __storage nélkül__! A projekt neve legyen `RandomUser`

<img width="601" height="431" alt="Képernyőfotó 2026-04-23 - 11 21 33" src="https://github.com/user-attachments/assets/d6ea655d-e21f-4d8c-b18c-e51f70b5fc8d" />

### randomuser.me

Ahelyett, hogy saját adatokat hoznánk létre, töltsünk le random adatokat az alábbi oldalról: https://randomuser.me/api/

> Ehhez először is hozzunk létre egy új osztályt `RandomUserViewModel` névvel, ami View Modelként is funkcionálni fog. 

```swift
final class RandomUserViewModel{

}
```

> Adjunk hozzá egy `async` metódust `fetchRandomUsers` névvel, ami letölt pár felhasználót.

```swift
func fetchRandomUser() async throws {

}
```

> Először állítsuk össze az `url`-t.

```swift
let url = URL(string: "https://randomuser.me/api/?exc=location,login,registered,nat,cell,id&results=5")!
```

> Ahhoz, hogy ki tudjuk használni az `async` megoldást hívjuk meg az adatletöltést az alábbi módon 
```swift
try await URLSession.shared.data(from: url)
```

> Mivel az `async` hívás visszatér és nem egy `closure`-t vár, így ehhez fel kell venni egy változót, amibe a választ tesszük. Ez ebben az esetben egy `touple` lesz, aminek a második részére (a `result`-ra) nem lesz szükségünk.

```swift
let (data, _) = try await URLSession.shared.data(from: url)
```

> A nyers `data` így nem sok hasznunkra van, így készítsük el hozzá a megfelelő `struct`-okat, amibe majd deserializálni lehet az adatokat. 

```swift
struct RandomName: Codable
{
    let first: String
    let last: String
    let title: String
}

struct DateOfBirth: Codable{
    let date: String
    let age: Int
}

struct Picture: Codable{
    let large: String
    let medium: String
    let thumbnail: String
}

struct RandomUser: Codable{
    
    let gender: String
    let email: String
    let phone: String
    
    let name: RandomName
    let picture: Picture
    let dob: DateOfBirth
    
    
}

struct Info: Codable{
    let seed: String
    let results: Int
    let page: Int
    let version: String
}

struct RandomResponse: Codable{
    let results: [RandomUser]
    let info: Info
}
```

Ha zavar minket, hogy ez a `RandomUserViewModel.swift` fájlban van a `CMD+X`-el kivehetjük onnan és a `sidebar`-on kattintva `CMD+C`-vel új fájlként beilleszthetjük. 

> Most, hogy már van mit kisorosítani, tegyük is meg. 

```swift
let randomUsers = try JSONDecoder().decode(RandomResponse.self, from: data).results
```

> Ezután vegyünk fel egy tömböt, ami tárolja a letöltött usereket `var users: [RandomUser] = []`

> Majd adjuk hozzá a letöltött usereket a tömbhöz.

```swift
for randomUser in randomUsers {
    self.users.append(randomUser)
}
```

> Végül lássuk el az osztályunkat az `@Observable` modifierrel, hogy el lehessen érni.

### RandomUsersListView

> Hozzunk létre egy új SwiftUI View-t  `RandomUserListView` névvel.

> Hozzunk benne létre egy `RandomUserViewModel` property-t.

```swift
var randomUserVM = RandomUserViewModel()
```

> Módosítsuk a `body`-t, hogy listában jelenjenek meg felhasználók.

```swift 
List {
    ForEach(randomUserVM.users) { user in
        Text(name)
    }
}
```

Hibát kapunk, mert a ForEach-nek kell egy `id`, ami alapján a sorrendezés történik. 

> Állítsuk be `id`-nek az `email` property-t a megfelelő paraméterlista hívásával

> Ezután ágyazzuk be egy `NavigationStack`-be a listánkat és adjunk hozzá egy ToolbarItem-et, amiben ha megnyomunk egy gombot, akkor letölti a felhasználókat.

```swift
NavigationStack{
    List {
        ...
    }        
     .toolbar {
        ToolbarItem (placement: .topBarTrailing) {
            Button(action: fetchUsers) {
                Label("Fetch Users", systemImage: "arrow.clockwise")
            }
        }
    }
    .navigationTitle("Random Users")
    .navigationBarTitleDisplayMode(.inline)
    .toolbarBackground(.yellow, for: .navigationBar)
    .toolbarBackground(.visible, for: .navigationBar)
}
```

> Végül írjuk meg a `fetchUsers` metódust. 

```swift   
 private func fetchUsers() {
    randomUserVM.fetchRandomUser()
}
```
Ez így nem jó mert `async` metódust az `await` kulcsszóval lehet csak meghívni. Ráadásul ez még exception-t is dobhat, így a `try` kulcsszó is kell elé.

Viszont azzal, hogy az `await` kulcsszót használtuk az egész metódust `async`-ká kellene tennünk a fordító szerint, amit nem akarunk. Ezért ágyazzuk a hívást egy `Task{...}` blokkba

### SwiftUI - SwiftData <a id="swiftui-coredata"></a>

Hozzunk létre egy új `class`-t `User` néven. 

```swift
class User{
    var name: String
}
```

> Ehhez kell egy inicializáló is, azt implementáljuk

> Végül, hogy `SwiftData` entitás lehessen lássuk el egy `@Model` attributummal

```swift
@Model
class User{
    ...
}
```

> Hogy a fordító is jól érezze magát, importoljuk a `SwiftData` és a `Foundation` framework-öket.

Ezzel kész is az entity-nk.

> Menjünk át a `RandomUsersApp.swift`-be

> Itt hozzunk létre egy `ModelContainer` objektumot, ami majd kezeli a perzisztens tárolást. 

```swift
var sharedModelContainer = try! ModelContainer(for:User.self)
```

> Majd adjuk át a WindowGroup-nak 

```swift
WindowGroup {
    ContentView()
}
.modelContainer(sharedModelContainer)
```

> Menjünk át a `ContentView.swift`-be

> Először is hozzuk létre az alábbi változót, hogy elérhessük a ModelContainer-ünket.

```swift
@Environment(\.modelContext) private var modelContext
```

>Majd hozzuk létre a tárolt usereket elérő "lekérdezést".

```swift
@Query private var users: [User]
```

> Hozzunk létre egy változót hogy tárolni lehessen a `sheet` megjelenítésének állapotát

```swift
@State var showRandomUsers = false
```

> Cseréljük ki a `body` tartalmát az alábbira:

```swift
NavigationStack {
    List {
        ForEach(users) { user in
            NavigationLink {
                Text(user.name)
            } label: {
                Text(user.name)
            }
        }
        .toolbar {
            ToolbarItem(placement: .navigationBarTrailing) {
                Button(action: addItem) {
                    Label("Fetch Users", systemImage: "plus")
                }
            }
        }
    }.sheet(isPresented: $showRandomUsers) {
        RandomUserListView()
    }
```

Már csak az van hátra, hogy a letöltött random user-eket elmentsük. 

> Ehhez hozzunk létre egy `UserManager` __singleton__ osztályt, ami tárol egy referenciát a ModelContext-ünkre.

```swift
class UserManager{
    var modelContainer: ModelContainer?
    
    static let shared: UserManager = {
        let instance = UserManager()
        return instance
    }()

    private init() {}
}
```

> Hozzunk létre egy metódust, ami képes létrehozni egy user-t a beadott név alapján.

```swift
@MainActor
func storeUser(userName: String){
    let user = User(name: userName)
    modelContainer?.mainContext.insert(user)
}
```

> Most már csak meg kell hívni ezt a metódust. Első nekifutásra ezt tegyük meg a letöltéskor kiegészítve a `fetchRandomUser` metódust.

```swift
for randomUser in randomUsers {
    self.users.append(randomUser)
    UserManager.shared.storeUser(userName: randomUser.name)
}
```

> Végül állítsuk be a UserManager-nek a `modelContainer` property-jét.

Ehhez menjük át ismét a `RandomUsersApp.swift` fájlba és vegyük fel az alábbi property-t hogy elérhessük a Scene állapotát.

```swift
@Environment(\.scenePhase) var scenePhase
```

> Majd adjunk hozzá egy eseménykezelőt, hogy le tudjuk kezelni azt az eseményt, amikor aktív állapotba válik a Scene

```swift
WindowGroup {
    ContentView()
}
.modelContainer(sharedModelContainer)
.onChange(of: scenePhase) { oldState, newState in
    if newState == .active {
        UserManager.shared.modelContainer = sharedModelContainer
    }
}
```

Ha futtatjuk az alkalmazást, a letöltött nevek el is mentődnek.

### További önálló feladatok

- Eddig csak a neveket jelenítjük meg és adjuk át. Vegyünk fel több mezőt a User-be, amit a RandomUser-ből átvehetünk.

- Jelenítsük meg a képeket! Vagy töltsük le, vagy használjuk az `AsyncImage` elemet!