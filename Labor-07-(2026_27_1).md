# iOS Labor 6 - Swift Package Manager & Alamofire

A mai laboralkalom újdonsága a Swift Package Manager (Swift PM) használata lesz, aminek segítségével használni fogjuk az Alamofire csomagot. Ez a csomag a hálózatkezelést teszi egyszerűbbé. 

## Kezdőprojekt letöltése

Kezdjük a kiinduló projekt letöltésével és megnyitásával:

[MyTodo_kiindulo.zip](https://github.com/user-attachments/files/26255016/MyTodo_kiindulo.zip)

Onnan folytatjuk, ahonnan abbahagytuk, egy-két kivétellel:

- A todo sorok ismét ki lettek szervezve külön nézetbe, `TodoRowView` néven. A todo neve alatt pedig már megjelenik a határideje is (igaz, még nem szépen).
- Apróbb kódbeli módosítások történtek a `TodoDetailView`-ban. A sheet illetve a toolbar tartalmát kiszerveztük computed propertykbe. Nézzük meg ezeket! Gyakran egyes UI elemek naggyá nőnek, de nem annyira, hogy külön nézetbe tegyük őket. Erre egy megoldás, ha kiszervezzük őket computed propertykbe, ezzel kissé javítva az olvashatóságot. A toolbar elemek kiszervezésénél a comp. prop.-t továbbá meg kellett jelölnünk a `@ToolbarContentBuilder` annotációval is, figyeljük meg!

## 1. Dátum szép megjelenítése - Property Wrapper

Használjuk ki a property wrapperek által nyújtott előnyöket, hogy dátumokat könnyen meg tudjunk formázni nekünk tetszően! Hozzunk létre egy új property wrappert egy `FormattedDate` nevű fileba!

```
@propertyWrapper struct FormattedDate: Hashable {
	
}
```

Ahogy már előadáson szerepelt, a property wrappert struct-ként és class-ként is létrehozhatjuk, a `@propertyWrapper` attribútummal. Ezen kívül egy `wrappedValue` property-t kell még adnunk neki (hogy milyen értéket csomagol be), illetve egy inicializálót. Adjuk ezeket hozzá:

```
private var value: Date

var wrappedValue: Date {
    get { value }
    set { value = newValue }
}

init(wrappedValue: Date = Date()) {
    self.value = wrappedValue
}
```

Most már egy valid property wrappert hoztunk létre, de jelenleg nem csinál semmi extrát, egyszerűen becsomagol egy `Date` objektumot. Csináljuk meg, hogy egyszerűen meg lehessen formázni ezeket az objektumokat! A lépések:

- Adjunk a PW-hez egy `DateFormatter` property-t: `private let formatter: DateFormatter`
- Adjunk neki értéket az initben, állítsuk be a formázási opciókat:

```
let formatter = DateFormatter()
formatter.dateStyle = .short
formatter.timeStyle = .short
self.formatter = formatter
```
- Végül oldjuk meg, hogy meg is formázza a becsomagolt dátumot! Ezt a property wrapperek `projectedValue` property-jén keresztük fogjuk megoldani, amit a jól ismert `$` szintaxissal érhetünk el. Vegyük fel a projektált értéket:

```
var projectedValue: String {
    formatter.string(from: value)
}
```

Ezzel kész vagyunk a PW-vel, aminek tehát `wrappedValue`-ja adja vissza a becsomagolt dátumot, `projectedValue`-ja pedig a megformázottat. Nézzük most hogyan kell használnunk! A `TodoItem` struct `dueDate` property-jére alkalmazzuk a property wrappert:

`@FormattedDate var dueDate: Date = Date()`

Ezután, a becsomagolt objektumot egyszerűen a `dueDate`-en keresztül érjük el, míg ha a formázott Stringet szeretnénk, így tudjuk elérni: `$dueDate`. Ismerős szintaxis, `Binding`-ot is így kapunk.

Haználjuk ki a PW erejét, és a lista soraiban (`TodoRowView`) a szépen megformázott dátumot írjuk ki:

`Text(task.$dueDate)`

Ellenőrizzük, hogy valóban a megformázott dátum jelenik-e meg!


## Önálló feladatok: 2. Swift Package Manager: Alamofire 

Következő feladatként az Alamofire csomagot fogjuk használni networkingre. Ehhez először hozzá kell adnunk a csomagot a projekthez. Ezt legkényelmesebben a Swift Package Managerrel tudjuk megtenni. Kövessük a lépéseket:

- A menüsoron `File` -> `Add Package Dependencies...`

<img width="367" height="138" alt="Képernyőfotó 2026-03-25 - 16 56 11" src="https://github.com/user-attachments/assets/f9fb6012-ba00-4e11-ae08-b8152b9d7410" />

- A keresőbe írjuk be a csomag git URL-jét: `https://github.com/Alamofire/Alamofire.git`

<img width="1107" height="607" alt="Képernyőfotó 2026-03-25 - 16 57 06" src="https://github.com/user-attachments/assets/d36fee98-5e8c-40b8-842a-e3bdad24c8dc" />

- Add Package
- A `Chose Package Products` menüben csak az Alamofire-t adjuk hozzá targethez, az AlamofireDynamic-ot ne!

<img width="645" height="270" alt="Képernyőfotó 2026-03-25 - 17 04 59" src="https://github.com/user-attachments/assets/2ccc859c-62b1-4320-82cb-f3a67234234c" />

Ezzel elvileg meg is vagyunk, hozzáadtuk a projekthez. Látható a fileoknál:

<img width="295" height="93" alt="Képernyőfotó 2026-03-25 - 16 59 39" src="https://github.com/user-attachments/assets/46f9ecf7-9548-4c92-9ecc-22470b46a138" />

Illetve a projektbeállításoknál:

<img width="1218" height="314" alt="Képernyőfotó 2026-03-25 - 17 05 32" src="https://github.com/user-attachments/assets/d6c1fe12-b483-41ce-b76e-19692a1a8d60" />

## 3. Ünnepnapokon senki se dolgozzon!

Kérjük le az idei piros betűs ünnepeket, és ha a user aznapra tenne todo-t, jelezzük neki! Szerencsénkre van egy publikus API, ami api kulcs nélkül elérhető ezen az URL-en:

`https://date.nager.at/api/v3/PublicHolidays/2026/HU`

Ha megnézzük a választ böngészőben, egy tömböt kapunk, ilyen elemekkel:

```
{
	"date":"2027-01-01",
	"localName":"Újév",
	"name":"New Year's Day",
	"countryCode":"HU",
	"fixed":false,
	"global":true,
	"counties":null,
	"launchYear":null,
	"types":["Public"]
}
```

Ilyen elemeket szeretnénk tehát majd fogadni, készítsünk hozzá adatstruktúrát a Model rétegben, a file neve legyen `PublicHoliday`:

```
nonisolated struct PublicHoliday {
    var date: Date
    var localizedName: String
    var name: String
    var isGlobal: Bool
}
```

Feltűnhet, hogy:

1. Nem vettünk fel minden mezőt. Szerencsére nem is kell! Elég azokat felvenni, amik majd minket érdekelnek.
2. Nem ugyanazokon a neveken vettük fel a property-ket, mint JSON-ban szerepelnek. Ezt majd a `CodingKeys`-zel megoldjuk mindjárt!

Ahhoz, hogy ilyen típusba lehessen alakítani JSON formátumból, a `Decodable` protocollt kell megvalósítanunk, tegyük is meg!

Ahhoz pedig, hogy megadjuk, az egyes propertyket milyen néven keresse a JSON-ben, adjuk hozzá a `CodingKeys`-t a struct-hoz:

```
private enum CodingKeys: String, CodingKey {
    case date
    case localizedName = "localName"
    case name
    case isGlobal = "global"
}
```

Ebben az enumban lehet megadni, milyen néven keresse az adott mezőket a JSON-ban.

- Amennyiben nem veszünk fel ilyen `CodingKeys`-t, minden property-t olyan néven keres a JSONben, mint a property neve.
- Amennyiben felvesszük az enumban a property nevét, de nem adunk meg neki raw value-t, szintén ugyanilyen néven keresi a JSON mezőt.
- Amennyiben van `CodingKeys`, de abban nem minden property szerepel `case`-ként, a kimaradó property-ket nem próbálja meg dekódolni.

Sajnos még nem végeztünk, mivel a dátumot String-ként kapjuk, mi pedig dátumként szeretnénk használni az alkalmazásban. Ha a String megfelelő lenne nekünk, készen is volnánk a `PublicHoliday` struct-tal, így viszont bele kell nyúlnunk a dekódolásba. Vegyük fel a következő `init(from:)` függvényt:

```
init(from decoder: any Decoder) throws {
    let container = try decoder.container(keyedBy: CodingKeys.self)
    
    self.localizedName = try container.decode(String.self, forKey: .localizedName)
    self.name = try container.decode(String.self, forKey: .name)
    self.isGlobal = try container.decode(Bool.self, forKey: .isGlobal)
    
    let dateFormatter = DateFormatter()
    dateFormatter.dateFormat = "yyyy-MM-dd"
    let dateString = try container.decode(String.self, forKey: .date)
    if let date = dateFormatter.date(from: dateString) {
        self.date = date
    } else {
        throw DecodingError.dataCorruptedError(forKey: .date, in: container, debugDescription: "Invalid date format")
    }
}
```

A kód egészen a `dateFormatter` létrehozásáig ugyanaz, mint ami alapból is történne, kiolvassa a containerből a mezőket és inicializálja a propertyket. A dátumnál viszont ezt a folyamatot még meg kell toldanunk egy `DateFormatter`-rel, ami a String-ből Date-et csinál. Nézzük át a kódot, hogy mindent értünk-e!

### Service

Hozzunk létre egy új mappát `Service` néven, ide fognak kerülni a hálózatkezelés végző osztályok! Eztuán hozzunk is létre itt egy osztályt `PublicHolidayService` néven!

Vegyük fel a következő property-t és függvényt, ami bemutatja az Alamofire lekérdezést:

```
private var baseURL = "https://date.nager.at/api/v3/PublicHolidays/"
    
func getPublicHolidays(for year: Int, in countryCode: String) async -> [PublicHoliday] {
    let url = "\(baseURL)\(year)/\(countryCode)"
    let response = await AF.request(url, interceptor: .retryPolicy)
                           .serializingDecodable([PublicHoliday].self)
                           .response
    return response.value ?? []
}
```

Vegyünk fel továbbá egy függvényt, ami majdnem ugyanezt a sima, beépített `URLSession`-nel teszi meg:

```
private func getPublicHolidaysURLSession(for year: Int, in countryCode: String) async throws -> [PublicHoliday] {
    if let url = URL(string: "\(baseURL)\(year)/\(countryCode)") {
        let request = URLRequest(url: url)
        let (data, _) = try await URLSession.shared.data(for: request)
        let publicHolidays = try JSONDecoder().decode([PublicHoliday].self, from: data)
        return publicHolidays
    }
    return []
}
```

Hasonlítsuk össze a kettőt! Az Alamofire-t azért szokták szeretni, mert tömörebb, egyszerűbb vele megvalósítani bizonyos dolgokat (pl. cache). Jelen kis példában nincs nagy különbség, de vegyük észre, hogy pl. az Alamofire-rel mennyire egyszerűen adhatunk meg retry logikát, melyek hosszabb és nyűgösebb lenne `URLSession`-nel megvalósítani.

### Singleton instance

Vegyünk fel a `PublicHolidayService`-be egy singleton példánt, majd az inicializálót tegyük priváttá!

`private init() {}`

`static var shared = PublicHolidayService()`

### Ünnepnapok lekérése a TodoViewModel-ben

- Tárold el a singleton `PublicHolidayService` példányt a `TodoViewModel`-ben.
- Írj a view modelben függvényt, ami lekéri az ünnepeket, tárold a listát helyben a view modelben.
- Hívd meg a lekérdezést amikor a `TodoView` megjelenik. Ehhez nyugodtan használd a `.task {}` modifier-t, ami a megadott closure-t fogja meghívni mielőtt a nézet, amin elhelyezet, megjelenne. 
- Printeld ki a letöltött ünnepnapokat, ellenőrizd, hogy minden rendben van-e a lekéréssel.

### Due date és prioritás megadása új todo létrehozásakor

Jelenleg új todo felvételekor csak a címét adjuk meg. Adj hozzá további `DatePicker` és `Picker` UI elemeket a felülethez, hogy a dátumot és a prioritást is azonnal meg lehessen adni:

<img width="319" height="140" alt="Képernyőfotó 2026-03-25 - 21 07 42" src="https://github.com/user-attachments/assets/77e65cd6-65d8-4aa0-ae7e-6fb9cd244bdf" />

Segítség:

- Adatok tárolására ugyanúgy vegyél fel változókat mint a `TextField`-nél tettük.
- Mind a `Picker`, mind a `DatePicker` már előkerült laboron. Ha elfelejtettük volna a szintaxist, keressük meg a projektben!
- Ahhoz, hogy ne csak a nap, hanem az óra és perc is megjelenjen a `DatePicker`-ben, egy nagyon picit kreatívnak kell lenni. Ha nem jössz rá, kérd a labvez segítségét!
- Új teendő létrehozásánál a view model `addNewTask` metódusát kicsit fel kell frissítened, hogy a prioritást és dátumot is meg lehessen adni neki, beállítsa.

### Figyelmeztetés munkaszüneti napra

A `TodoViewModel` `addNewTask` metódusában nézd meg a beállított dátumot, hogy nem-e ünnepnap. Amennyiben az, az új teendő komment mezőjében jelezd, hogy melyik (elég csak egyet, ha netalán több is egy napra esne)! Tipp: ahhoz, hogy megnézd, két dátum egy napra esik-e, használhatod a következő függvényt:

`Calendar.current.isDate(dateA, equalTo: dateB, toGranularity: .day)`

## Szorgalmi feladat

A szorgalmi feladat az időjárás lekérése egy teljesen ingyenes API-ból, ahova API kulcs sem kell. [Használd ezt az API-t](https://open-meteo.com/en/docs?hourly=&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_sum,precipitation_probability_max&timezone=Europe%2FBerlin&forecast_days=16#api_response)

A link megnyitása után a kiválasztott opciók alatt automatikusan generálódik minta Swift kód (az API Response szekcióban) amit fel tudsz használni a megoldásodban. A gyors dekódoláshoz szükséges az `OpenMeteoSdk` Swift package is, amelyet az alábbi URL-lel tudsz a projekthez adni (ahogy azt a labor elején az Alamofire-rel is tettük): 

`https://github.com/open-meteo/sdk.git`

A feladat lépései szinte megegyeznek az ünnepnapok feladattal. A model részét a weboldal megadja a példakódban a kiválasztott opciók alapján. Neked Service osztályt kell létrehoznod, összekötnöd a view modellel, és lekérni az adatokat (szintén a generált mintakód alapján). Elég, ha kiírod a konzolra a letöltött adatokat. 
