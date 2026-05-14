# 11. Labor - MapKit


Ezen a laboron egy térképes alkalmazást fogunk elkészíteni. 

## Előkészületek

- Készíts iOS alkalmazást, SwiftUI és CoreData használatával!

Place struktúra és LocationEntity
---------------------------------

Készítsük ez a túra alkalmazásunkban tárolni kívánt elemeket, amik helyek lesznek, legyen ez egy struct, Place névvel. Egy helynek legyen id-ja (UUID), lehessen title property-je (String?), és mindenképp tartalmazza a hely koorinátáit (CLLocationCoordinate2D objektum). A struktúránk továbbá feleljen meg az Identifiable protokollnak!

Az elkészült struct-ot könnyen tudjuk majd használni az alkalmazásban, viszont CoreData-ba menteni nem tudjuk, hiszen CLLocationCoordinate2D property-t nem tudunk benne tárolni. Erre egy megoldás, ha felveszünk külön egy LocationEntity entitást, amit a CoreData tárol. Minden mentésnél/betöltésnél elvégezzük majd a kettő közötti mappelést.

Természetes kérdés, hogy hogyan mentsük el a Place struktúránk koordinátáit, ha a CLLocationCoordinate2D nem játszik. Szerencsére a CLLocationCoordinate2D nem más, mint egy struktúra latitude és longitude változókkal:

    public struct CLLocationCoordinate2D {
        public init()
        public init(latitude: CLLocationDegrees, longitude: CLLocationDegrees)
        public var latitude: CLLocationDegrees
        public var longitude: CLLocationDegrees
    }

Ahol a CLLocationDegrees igazából csak egy typealias a Double típusra:

    public typealias CLLocationDegrees = Double

Tehát a CoreData entitásunkba elég felvennünk két Double property-t, ami a koordinátáknak felelnek meg, és onnantól egyszerűen tudunk mappelni!

### Core Data entitás

Hozz létre egy LocationEntity entitást: id (UUID), title (String?), latitude (Double), longitude (Double) mezőkkel. Válaszd a Manual/None opciót az osztály generáláshoz (Codegen), ezzel nagyobb szabadságot adva magunknak később, és generáld le az NSManagedObject osztályt (Menu baron: Editor -> Create NSManagedObject subclass).

Ellenőrzésképp nyomjunk egy Command+B-t és nézzük, lefordul-e a kód. Ha nem, lehet az újonnan manuálisan létrehozott managed osztályunk összeveszik a korábban automatikusan generálttal. Ilyenkor nyomjunk egy Command+Shift+K-t, és úgy buildeljünk, ami által egy tiszta friss build keletkezik.

## PersistenceController

Az automatikusan létrejött PersistenceController kezeli az NSPersistentContainer-t és biztosítja a viewContext-et, amin keresztül fogjuk a CoreData objektumokat lekérdezni/menteni. Írjunk most egy olyan repository osztályt, ami a PersistenceController-rel fog kommunikálni!

### Repository protokoll

A repository célja, hogy mint egy absztrakció, elrejti a perzisztencia részleteit a ViewModel elől. Először írjunk egy protocol-t, hogy mi az, amit egy repository-tól elvárnánk.

    protocol PlaceRepository {
        func fetchAll() throws -> [Place]
        func add(_ place: Place) throws
        func delete(id: UUID) throws
    }

### CoreDataPlaceRepository

A Place ↔ LocationEntity mappinget és a mentéseket a CoreDataPlaceRepository osztályunk végzi, Core Data típusok csak itt jelennek meg. Az alábbi kódrészletbeli osztály megvalósítja a protocolt, de hiányos! Egészítsd ki, hogy megfelelően működjön!

    import CoreData
    import CoreLocation
    
    class CoreDataPlaceRepository: <<TODO>> {
        private let context: NSManagedObjectContext
    
        init(context: NSManagedObjectContext = PersistenceController.shared.context) {
            self.context = context
        }
    
        func fetchAll() throws -> [Place] {
            let request: NSFetchRequest<LocationEntity> = LocationEntity.fetchRequest()
            let entities = <<TODO>>
            return entities.compactMap { e in
                guard let id = e.id else { return nil }
                return Place(<<TODO>>)
                )
            }
        }
    
        func add(_ place: Place) throws {
            <<TODO>>
        }
    
        func delete(id: UUID) throws {
            let req: NSFetchRequest<LocationEntity> = LocationEntity.fetchRequest()
            req.predicate = NSPredicate(format: "id == %@", id as CVarArg)
            if let obj = try context.fetch(req).first {
                <<TODO obj kitörlése és save>>
            }
        }
    }

ViewModel
---------

Térjünk most át a ViewModel rétegre! Készítsünk egy PlaceViewModel-t, ami megvalósítja a kommunikációt a model rétegbeli repository, és a View rétegbeli majdani nézetek között. A ViewModel a repository-t injektált függőségként kapja, és a load/add/delete műveleteket biztosítja. A következő kódrészlet szintén tartalmaz TODO elemeket, egészítsük ki ezeket! Ne felejtsük el, hogy szeretnénk, hogy a majdani nézeteink frissüljenek, ha a `places` tömb módosul!

    import Foundation
    import CoreLocation
    
    <<TODO>>
    class PlaceViewModel {
        var places: [Place] = []
        private let repository: <<TODO>>
    
        init(repository: <<TODO>>) {
            self.repository = repository
            load()
        }
    
        func load() {
            do { places = <<TODO>> }
            catch { print("Load error: \(error)") }
        }
    
        func add(at coordinate: CLLocationCoordinate2D, title: String? = nil) {
            let place = Place(<<TODO>>)
            do {
                <<TODO: menteni és újra lekérni, hogy a places frissüljön>>
            } catch {
                print("Add error: \(error)")
            }
        }
    
        func delete(id: UUID) {
            do {
                <<TODO: delete és frissítés>>
            } catch {
                print("Delete error: \(error)")
            }
        }
    }

## Térkép nézet Marker-ekkel


A Model és ViewModel rétegek után foglalkozzunk azzal, hogy az eddig elkészülteket mutassuk a felhasználó felé. A feladat egy térkép nézet mutatása, amin minden érintésre elmentődik a megérintett koordináta. Ehhez a MapKit keretrendszert és annak részeit használjuk. A MapReader konvertálja az érintés képernyő-koordinátáját földrajzi koordinátává, majd a ViewModel add(at:) metódusa menti és frissíti a marker-eket. Egészítsd ki a hiányzó kódrészleteket!

    import SwiftUI
    import MapKit
    
    struct MapScreen: View {
        <<TODO>> var viewModel: PlaceViewModel
        <<TODO>> private var camera = MapCameraPosition.region(
            MKCoordinateRegion(
                center: CLLocationCoordinate2D(latitude: 47.4979, longitude: 19.0402),
                span: MKCoordinateSpan(latitudeDelta: 0.05, longitudeDelta: 0.05)
            )
        )
    
        var body: some View {
            MapReader { proxy in
                Map(position: $camera) { // Markerek elhelyezése az eddig tárolt helyekhez
                    ForEach(<<TODO>>) { <<TODO>> in
                        Marker(<<TODO>>)
                    }
                }
                .onTapGesture(coordinateSpace: .local) { point in
                    let coord = proxy.convert(point, from: .local)
                    <<TODO: új hely mentése>>
                }
            }
        }
    }

Ahhoz, hogy a Preview működjön, alakítsuk át, hogy a megfelelő "preview" containert kapja:

    #Preview {
        MapScreen(viewModel: PlaceViewModel(repository: CoreDataPlaceRepository(context: PersistenceController.preview.container.viewContext)))
    }

### App belépési pont és függőség injektálás

Menjünk az alkalmazásunk belépési pontjához, és az elkészített nézetünket kössük be! Ehhez hozzuk itt létre a ViewModel és a hozzá szükséges repository osztályokat is! A nézetünk csak a ViewModel-től függ, így látható a rétegek közötti szeparáció. (Amennyiben az Xcode hozzáadott automatikus kódot a kezdőprojekthez, ami EnvironmentObject-ként átadja a nézetnek a context-et, nyugodtan kitörölhetjük.)

    import SwiftUI
    
    @main
    struct PlacesApp: App {
        let viewModel = PlaceViewModel(repository: CoreDataPlaceRepository(context: PersistenceController.shared.container.viewContext))
    
        var body: some Scene {
            WindowGroup {
                MapScreen(viewModel: <<TODO>>)
            }
        }
    }

### Listázás és törlés

A térkép nézet mellé készítsünk egy lista nézetet is, ami kilistázza a mentett helyeket, és lehet őket törölni is! Egészítsd ki ennek a nézetnek a kódját!

    struct PlaceListView: View {
        <<TODO>> var viewModel: <<TODO>>
        var body: some View {
            List {
                <<TODO>>
                .onDelete { idx in
                    idx.map { viewModel.places[$0].id }.forEach { viewModel.delete(id: $0) }
                }
            }
        }
    }

### Lista nézet megjelenítése

Módosítsd az alkalmazást, hogy Tab-okkal lehessen váltogatni a térkép és listanézet között! Nevezd el a tabokat, adj nekik megfelelő ikont is!

## Tesztelés


Az eddig elkészült részeket a következő módon "teszteljük":

*   Adjunk hozzá helyeket a térképen.
*   Ellenőrizzük, hogy a lista nézeten is megjelennek a helyek.
*   Tudunk törölni a listából?
*   A kitörölt helyek eltűnnek a térképről?
*   Az alkalmazás kilövése, majd újbóli megnyitás után, megmaradnak a mentett helyeink?

Amennyiben a fentiek rendesen működnek, valószínűleg nagy hibát nem vétettünk. 