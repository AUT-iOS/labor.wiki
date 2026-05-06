# `iOS` alapú szoftverfejlesztés - Labor `10`

A labor során egy egyszerű számológép alkalmazást készítünk el a UIKit keretrendszer segítségével, melyen keresztül megismerkedünk az `iOS`-es felhasználói felület készítésének alapjaival ebben a keretrendszerben.

## iCalculator

Hozzunk lére egy új `iOS App`ot, `iCalculator` névvel!

- Az app neve legyen `iCalculator`.
- Interface: `Storyboard`
- Language: `Swift`
- Testing System: `None`
- Storage: `None`

 
A `Target` beállítások alatt módosítsuk a `Devices` beállítást `iPhone`-ra, a többit vegyük ki:

<img width="961" height="276" alt="Képernyőfotó 2026-05-06 - 20 05 58" src="https://github.com/user-attachments/assets/1e92f6e2-232a-45ef-955d-513f0e098c42" />

*Egy `Storyboard` összefoglalja az alkalmazás felhasználói felületének több "jelenetét". Minden jelenethez tartozik egy nézet (`View`) hierarchia és egy `View Controller` (`UIViewController` osztály leszármazott), ami az adott nézet hierarchiát menedzseli (fogadja a nézetek eseményeit és konfigurálja a nézeteket).*

*Lényegében a `View Controller`hez tartozó egyedi osztály forráskódjában tudjuk "hozzátenni a logikát" az `Interface Builder`ben megtervezett nézet hierarchiához.*

*Egy alkalmazásban több `Storyboard` is lehet, a projekt beállítások között lehet megadni melyik legyen az, melyet megjelenít a program indításkor.*


Első lépésként válasszuk ki a `Main.storyboard`ot, majd a `File Inspector`ban (jobb oldali panel, 1. fül) kapcsoljuk ki a `Use Trait Variations` beállítást!

<img width="262" height="143" alt="Képernyőfotó 2026-05-06 - 20 10 40" src="https://github.com/user-attachments/assets/c12a155c-0d7c-43c5-89d6-377d825c3018" />

*Egy `Trait` leír egy környezeti tulajdonságot, mint például, hogy támogatott-e a `Force Touch` vagy sem. A `Trait Collection` egy `Dictionary`, ami az alkalmazás aktuális környezeti tulajdonságait `Trait`ek és a hozzájuk tartozó értékek formájában tárolja.*

*A `Layout Traits`ben találhatjuk meg többek között a `Size Classes` `Trait`et, ami lehetővé teszi, hogy különféle képernyőméretekre (készülék kategóriákra) és tájolásokra (álló/fekvő) egyetlen nagy közös UI tervet készítsünk (egy `Storyboard`ot).*

*Ez a `Trait Variations` felel meg az `Adaptive Layout`nak, amivel később fogunk megismerkedni. Ha kikapcsoljuk, akkor a `Storyboard` azt feltételezi, hogy a felületet csak egyetlen "eszköz típusra" definiáljuk (pl. `iPhone`-ra).*


## Alap nézetek használata

Hozzunk létre a `Main.storyboard`ban, a `ViewController`en belül lévő `View`-ban **2 db** `TextField`et, **2 db** `Label`t és **1 db** `Button`t. Ezeket az elemeket `Object Library`ből érhetjük el, amit kétféleképp tudunk előhozni:

- `Command + Shift + L` paranccsal
- Kis plusz gombbal alul:

<img width="234" height="33" alt="Képernyőfotó 2026-05-06 - 20 17 06" src="https://github.com/user-attachments/assets/763f5684-297d-4eb7-8a68-78a43a058949" />

Keressünk rá a megjelenő libraryben az elemekre, majd egérrel húzzuk őket bele a nézetünkbe! Rendezzük el őket, egyelőre csak egérrel, hogy nagyjából így nézzenek ki: 

<img width="483" height="551" alt="Képernyőfotó 2026-05-06 - 20 19 14" src="https://github.com/user-attachments/assets/7d496bbd-5957-4e80-a928-91b0d553a9db" />

Nagyjából nálunk most annyi az elrendezés egyelőre, hogy a `TextField`-ek és a `Label`-ek széleit kihúzzuk addig, ameddig a kis segéd vonal meg nem jelenik, a gombot pedig középre helyezzük. Ezután tegyük meg a következő apró módosításokat:

- A kettő közül a felső label-nek legyen a szövege: `+`. Ezt kétféleképp is megtehetjük. Vagy kétszer belekattintunk, és átírjuk, vagy az Attributes Inspector-ban (jobb panel, 5. fül) a Text property-t átírjuk.

<img width="261" height="203" alt="Képernyőfotó 2026-05-06 - 20 23 31" src="https://github.com/user-attachments/assets/18e1d14b-f68d-4785-8e16-283f9eca92aa" />


- A gombnak hasonlóképp adjuk az `Eredmény kiszámítása` címet!
- Az alsó label-nek adjunk `?` címet, és a háttérszínét állítsuk a szürke valahanyadik árnyalatává, szintén az Attributes Inspector fülön:

<img width="260" height="214" alt="Képernyőfotó 2026-05-06 - 20 25 49" src="https://github.com/user-attachments/assets/8322fab7-7a5e-4271-a572-31fc682e6190" />

A végeredménynek valahogy így kéne kinéznie:

<img width="631" height="598" alt="Képernyőfotó 2026-05-06 - 20 32 03" src="https://github.com/user-attachments/assets/076bd6ea-f082-4f89-88d5-20835e016737" />


*A nézetek elrendezéséhez most még abszolút koordinátákat használunk, ami miatt elforgatott, vagy eltérő méretű kijelzőn a felület "helytelenül" fog megjelenni (nem középen lesz amit középre rakunk).  Ezt a problémát oldja meg az `Auto Layout`, melyről később fogunk beszélni.*

Lehetőség van rá, hogy értelmes neveket adjunk az egyes UI elemeknek. Észrevehettük, hogy pl. a `+`-jeles labelt az Xcode automatikusan elnevezte a nézethierarchiában `+`-nak, de ennál jobb nevet is ki tudunk neki találni. Az átnevezéshez válasszunk ki egy elemet a nézethierarchiából, majd az `Enter` megnyomása után, vagy ismételt kattintás után átnevezhetjük. Nevezzük el őket így (a nevek árulkodnak, melyiknek kell melyik nevet adnunk):

<img width="252" height="121" alt="Képernyőfotó 2026-05-06 - 20 32 51" src="https://github.com/user-attachments/assets/e94feb8c-72a6-42a3-8761-c4d9ded81dbb" />

Futtassuk az alkalmazást szimulátorban! Próbáljuk ki, minden UI elem megjelenik-e, majd pedig forgassuk el a szimulátort a `Command + nyilak` billentyűparanccsal! Láthatjuk, nem úgy néz ki, mint szeretnénk, teljesen szétcsúszik a UI. Megjegyzés: lehet, hogy már portré módban sem úgy néz ki. Ez akkor történhet, ha a Storyboard-ban már eszközön tervezed a UI-t, mint amin szimulátoron futtatod. Ellenőrizd, hogy a Storyboard alsó sávjában ugyanaz a készülék van-e kijelölve, mint szimulátorban! Ha nem, semmi gond, mindjárt megoldjuk, hogy minden eszközön jól nézzen ki!

## AutoLayout

UIKit alkalmazásokban a különböző képernyőméretekre történő fejlesztés alapeszköze az AutoLayout. Röviden:

- Ha nem használjuk (mint ezen a laboron eddig), a UI elemek abszolút koordinátákat kapnak.
- Ha használjuk, minden elemet azzal célszerű elrendezni, ahogy ezt tenni is fogjuk.
- A rendszer alapjául a `constraint`-ek szolgálnak. Ezek lineáris egyenlőtlenségek, amelyeket megoldva a keretrendszer elrendezi a UI elemeket. 
- Constraint pl: a `+` gomb legyen horizontálisan a képernyő közepén, vertikálisan pedig a két text field között, 16-16 egység távolságra. 
- A constrainteknek fontos property-jei:
	- Constant: az értéke a constraint-nek, pl. 16 egység.
	- Priority: Ha a lin. egyenlőtlenség rendszer nem megoldható, az alacsonyabb prioritású constraintek lesznek előbb eldobva.
	- Multiplier: ezzel szorozza meg a `Constant` értékét, hogy a méreteket meghatározza.

### Első constraint

Vegyük fel az első constraintünket! Ne aggódjunk, ha ezután sok sárga és piros figyelmeztetés jelenik meg, miután felvettünk minden constraintet, ezek el fognak tűnni. Ha nem, kérjük a laborvezető segítségét. Az első constraintünk:

**"A felső text field legyen horizontálisan középre helyezve, a képernyő tetejétől pedig 32 egységnyire!"**

Ehhez: 

- Jelöljük ki a szóban forgó text field-et.
- Tartsuk lenyomva a Control-t, és húzzunk a text field-ből a képernyő közepe fele, de figyeljünk rá, hogy ne másik általunk felvett UI elembe húzzunk.

<img width="335" height="325" alt="Képernyőfotó 2026-05-06 - 20 52 56" src="https://github.com/user-attachments/assets/d7ede968-12b9-4433-ad26-793e387eeebb" />


- Válasszuk a `Center Horizontally in Container` opciót.

<img width="305" height="275" alt="Képernyőfotó 2026-05-06 - 20 54 20" src="https://github.com/user-attachments/assets/886dc90f-ff95-4875-aac3-5af66b9e702f" />

Ezzel létrejött a constraint. Keressük meg:
- Vagy kattintsunk rá a canvas-on, ez nehéz lehet mert elég vékony vonal...
- Vagy a nézethierarchiában a Constraints alatt jelöljük ki:

<img width="325" height="163" alt="Képernyőfotó 2026-05-06 - 20 55 46" src="https://github.com/user-attachments/assets/565513bd-c1df-415c-a389-b577d0fec0d9" />


Az Attributes Inspectorban nézzük meg a tulajdonságait. Ha nem ezek lennének beállítva, módosítsuk őket:

<img width="258" height="270" alt="Képernyőfotó 2026-05-06 - 20 57 03" src="https://github.com/user-attachments/assets/065e8a2e-21af-40b3-91eb-12a547cb0072" />


### Második constraint

Állítsuk ugyanennek a text field-nek a bal szélét a képernyő bal oldalához, a jobb szélét pedig a képernyő jobb oldalához. Mivel nem minden nyelv balról jobbra irányban olvas és ír, ezért nem bal és jobb oldalról, hanem `leading` és `trailing` oldalról beszélhetünk. 

- Ahogy az előbb, a Control-t lenyomva húzzunk a text fieldből, most kicsit balra:

<img width="269" height="64" alt="Képernyőfotó 2026-05-06 - 21 01 45" src="https://github.com/user-attachments/assets/e7d9e1e0-8238-4a70-8de5-40f30af647a1" />


- Majd válasszuk a `Leading Space to Container`-t:

<img width="277" height="263" alt="Képernyőfotó 2026-05-06 - 21 01 50" src="https://github.com/user-attachments/assets/f42e2881-69fd-4756-b51c-e6e08c3b7d8e" />


- Ahogy az előbb, keressük meg a constraintet, és állítsuk be a constant-ot 16-ra:

<img width="261" height="261" alt="Képernyőfotó 2026-05-06 - 21 03 43" src="https://github.com/user-attachments/assets/a278d9a9-ae5c-409e-afae-d94020e072e1" />


- Tegyük meg ugyanezt a trailing oldallal is! Ott is 16 távolság legyen a képernyő szélétől. 


### Harmadik constraint

Igazítsuk a felső text field-et a képernyő tetejére. Ahogy eddig, Control-t lenyomva húzzunk felfelé, majd válasszuk a `Top Space to Safe Area`-t! Keressük meg a constraintet, legyen a constant 32!

Ekkor a felső text field-nek már mindene megvan az elrendezéshez:

- x, y koordinátája (balról 16, fentről 32 távolság)
- szélesség, magasság (szélesség a bal és jobb oldali constraint miatt lesz adott, magassága a Text Field-nek alapból van, nem muszáj megadni)

Van egy kis sárga nyilacska a nézethierarchiában. Kattintsunk rá:

<img width="392" height="61" alt="Képernyőfotó 2026-05-06 - 21 09 31" src="https://github.com/user-attachments/assets/c567ba26-e876-49a7-8673-cdbf885594a3" />


Itt vannak a warningok és error-ok. Amennyiben látunk `Misplaced Views` warningot, kattinsunk a mellette lévő sárga háromszögre, és válasszuk az `Update Frames` opciót, majd nyomjunk a `Fix Misplacement`-re. Ezzel az elrendezett text field a tényleges helyére "cuppan" (eddig ott volt, ahova egérrel igazgattuk korábban). Ezt később is bármikor megtehetjük, ha egy egérrel elrendezett UI elemet szeretnénk a constraintek szerint elrendezni a canvasen.

## További constraint-ek

Vegyük fel önállóan (kis segítségekkel) a további constrainteket. Ha elakadunk, kérjük a labor vezető segítségét! Tipp: Egy adott UI elemet kiválasztva, a `Size Inspectorban` láthatjuk milyen constrainteket vettünk fel rá:

<img width="260" height="685" alt="Képernyőfotó 2026-05-06 - 21 22 33" src="https://github.com/user-attachments/assets/427b39b9-2155-4cb3-910b-f5ebbeb81621" />


Rendezzük el a `+` jelet tartalmazó labelt. Legyen 16-16 egységnyire a képernyő széleitől, illetve 16 egységnyire a felette és alatta lévő text field-ektől. Előbbit más tudjuk, hogy kell megcsinálni, utóbbihoz a Control-t lenyomva a text field-be húzzunk bele, és a `Vertical Spacing`-et válasszuk!

<img width="276" height="282" alt="Képernyőfotó 2026-05-06 - 21 14 31" src="https://github.com/user-attachments/assets/f3691f55-f4a2-4217-94f1-95c36c3a998b" />


A 2. Text Field-et is helyezzük el hasonlóan, 16 egységre balról, jobbról, és a `+` labeltől!

Az `Eredmény kiszámítása` gombot helyezzük középre (ahogy az első text fieldnél is láttuk), és 16 egységre a 2. text field alá!

Végül az eredmény label-t jobbról, balról és fentről 16 egységre rögzítsük!

Futtassuk az appot, forgassuk el a képernyőt! Most már mindenhogy jól kell kinéznie az appnak!


## UI összekötése kóddal

Alapból létrehozott az Xcode nekünk egy `ViewController` nevű osztályt, ami össze van kötve azzal a View Controllerrel, aminek a UI-át szerkesztettük. Keressük ezt meg ezt az osztályt. Nyissunk egy új editort Xcode-ban (Control + Command + T), egyik felén legyen az osztályunk, másik felén a Storyboard:

<img width="1512" height="700" alt="Képernyőfotó 2026-05-06 - 21 29 04" src="https://github.com/user-attachments/assets/7147b4d0-aa4e-4ffb-8bf4-3d5f0a9eeebf" />


Kössük össze a felvett UI elemeket a kóddal: hozzunk létre egy `IBOutlet`et `ViewController`ben az egyik `Text Field`hez! Ehhez jelöljük ki a felnti text fieldet, majd Control-t lenyomva húzzunk az osztályba (de ne a benne lévő metódusba):

<img width="1512" height="700" alt="Képernyőfotó 2026-05-06 - 21 38 31" src="https://github.com/user-attachments/assets/9871a91e-296c-42b7-af69-fc6872a30ebe" />



Majd adjuk neki az `inputTextFieldA` nevet és kössük be:

<img width="789" height="180" alt="Képernyőfotó 2026-05-06 - 21 38 47" src="https://github.com/user-attachments/assets/f8e85e6b-bdc4-4295-9db4-4fd40ca6ce56" />

### `Outlet`ek és akció metódusok

**Mi az `Outlet`?**
*Property, amin keresztül hivatkozhatunk egy, a grafikus szerkesztőben (`Interface Builder`) létrehozott, felületi elemre.*

**Miért van itt `weak` property?**
*Mert az `Outlet`ekhez tartozó nézeteket a szülő nézeteik vagy a gyökérnézet esetén a `View Controller` birtokolja. Ha egy nézet kidobja a gyerekeit, akkor azt várjuk, hogy azok törlődjenek (szabaduljon fel az általuk foglalt memóriaterület), és ha `strong` referencia lenne rájuk az `Outlet`ek miatt, akkor ez nem történne meg.*


> Módosítsuk kódból, a `viewDidLoad` metódusból a `Text Field` értékét!

```swift
override func viewDidLoad() {
  super.viewDidLoad()
  
  inputTextFieldA.text = "13"
}
```

Figyeljük meg, hogy milyen szépen mutatja a kódban és a UI editorban, hogy melyik Outlethez melyik UI elem tartozik. Mind a sorok elején lévő kis jellel, mint a `Connection inspectorban` (jobb panel, utolsó fül). 

Hozzunk létre `Outletek`et a további nézetekhez is!

<img width="537" height="62" alt="Képernyőfotó 2026-05-06 - 21 45 16" src="https://github.com/user-attachments/assets/769c8d87-9dc1-4e5b-bd3f-d7ddcb7662a4" />


Adjunk hozzá egy **akciót (Action)** is a gomb (`calculateButton`) `Touch Up Inside` akciójához (`calculateButtonTouchUpInside` néven):

<img width="307" height="194" alt="Képernyőfotó 2026-05-06 - 21 46 58" src="https://github.com/user-attachments/assets/1a91c7fb-75f8-450c-8d39-96d3e19cf2a0" />


Valósítsuk meg a gomb lenyomásakor meghívódó metódust:

```swift
let numberFormatter = NumberFormatter()

if let textA = inputTextFieldA.text,
   let textB = inputTextFieldB.text,
   let a = numberFormatter.number(from: textA)?.doubleValue,
   let b = numberFormatter.number(from: textB)?.doubleValue {
    resultLabel.text = "\(a + b)"
}
```

*A többsoros `if` valójában négy `optional binding` egymás után végrehajtva. `textA`, `textB`, `a` és `b` is mind új változók, melyek csak az `if`-hez tartozó blokkon belül láthatók. Az ilyen, vesszővel elválasztott, több tagú `if`-eknél az egyes feltételek sorban értékelődnek ki és ha valamelyik feltétel nem sikerül, a többit már nem ellenőrzi a fordító ("`short-circuit` kiértékelés”).*

Próbáljuk ki a félkész számológépet!

Állítsuk át a `Storyboard`ban, a `Text Field`ek `Keyboard` attribútumát `Decimal Pad`ra (Attributes Inspector -> Keyboard Type). Ezzel elérjük, hogy egy csak számokat tartalmazó billentyűzet jelenjen meg!

<img width="261" height="291" alt="Képernyőfotó 2026-05-06 - 21 50 31" src="https://github.com/user-attachments/assets/8c27f870-6ed3-4f21-8438-90f1f9edc479" />

> Ezek után adjuk a `calculateButtonTouchUpInside` akció metódusunkhoz a következő két utasítás, melyek hatására el fog tűnni a billentyűzet a képernyőről (amennyiben éppen aktív/látható)!

```swift
inputTextFieldA.resignFirstResponder()
inputTextFieldB.resignFirstResponder()
```

*A `first responder` az az objektum (esetünkben nézet), mely éppen "fókuszban van" és először fogadja a felhasználótól érkező billentyű eseményeket. Ha egy `Text Field` nézet lesz a `first responder`, akkor automatikusan megjelenik a billentyűzet. Ha "lemondunk" a `first responder` státuszról a `resignFirstResponder()` metódus meghívásával, akkor eltűnik a billentyűzet is.
Ha nem tudjuk pontosan hogy épp ki a `first responder`, akkor elegánsabb megoldás a `view.endEditing(true)` hívás, mely végiglépked a nézet gyereknézetein és mindegyiknél lemond a `first responder` státuszról.*

> Írjuk át a kódot, hogy egyszerre mondjuk le az összes `Text Field` `first responder` státuszáról!

```swift
view.endEditing(true)
```

Szeretnénk, hogy eltűnjön a már beírt szöveg a `Text Field` kiválasztásakor! Kapcsoljuk be a `Clear when editing begins` opciót az `Attributes Inspector`ban. Itt adhatjuk meg azt is, hogy a törlés (`Clear`) gomb mikor jelenjen meg.


## Debugolás alapok
*Debug breakpointok* a kódsorok elé klikkelve hozhatók létre, illetve itt kapcsolhatók ki/be. 

<img width="684" height="139" alt="Képernyőfotó 2026-05-06 - 21 58 06" src="https://github.com/user-attachments/assets/cfb99910-f87f-422f-8def-19023e75c248" />


Próbáljuk ki a *breakpointot*. Futtassuk az alkalmazást és léptessük, hogy lássuk ahogy példányosodnak és értéket kapnak az objektumok. 


Kapcsoljuk ki a hozzáadott *breakpointot* és vezessünk be egy hibát a kódba, adjuk hozzá a `UITextField`et saját magához (nyilván ez helytelen művelet).

```swift
override func viewDidLoad() {
	super.viewDidLoad()
	
	inputTextFieldA.addSubview(inputTextFieldA)
	inputTextFieldA.text = "13"
}
```

Indítsuk el az alkalmazást és figyeljük meg milyen, amikor egy `Exception` keletkezik.

Keressük meg a konzolt is és ezen belül görgessünk oda, ahol az exception leírása olvasható (ez mindig a stack trace előtt található, a konzol log vége felé):

`*** Terminating app due to uncaught exception 'NSInvalidArgumentException', reason: 'Can't add self as subview'
*** First throw call stack:`


# További feladatok

## Több számológép művelet támogatása

- Töröljük ki a `+` jelet megjelenítő `UILabel`t a Storyboard-ból, és a helyére húzzunk be egy `Segmented Control`t (`UISegmentedControl`)!
- Adjuk hozzá a megfelelő constraint-eket: leading, trailing, felső és alsó!
- Módosítsuk a `Segmented Control`t, hogy **`3`** szegmensből álljon (`Attributes Inspector`ban a *`Segments`* attribútum), majd írjuk át ezek szövegét (dupla klikk a szerkesztőben, vagy `Attributes Inspector`ban az adott `Segment` `Title` property-jének módosításával) a szorzás, osztás és összeadás müveletknek megfelelő jelekre!

<img width="266" height="137" alt="Képernyőfotó 2026-05-06 - 22 05 44" src="https://github.com/user-attachments/assets/179e7387-c8e5-4ea2-8c91-29caaf2f3449" />


Az `Assistant Editor` nézetre váltva, kössük be a `Segmented Control` `Value Changed` eseményét egy új `operationSelectorValueChanged:` nevű **action** metódusra a `ViewController` osztályban (ahogy a gombbal is tettük korábban)!

Vegyünk fel egy új `enum`-ot a `ViewController` osztályon belül, mely az éppen kiválasztott számológép műveletet jelöli!

```swift
enum OperationType {
  case add
  case multiply
  case divide
}
```

Továbbá vegyünk fel egy privát tagváltozót az osztály implementációs blokkjába!

```swift
private var operationType = OperationType.add
```

Érdemes a `Segmented Control` kezdeti értékét is megadni (bár esetünkben ez pont helyesen `0`-ra van inicializálva, de nem árt rászokni, hogy mindig inicializáljunk). Ehhez fel kell vennünk egy `Outlet`et a `Segmented Control`hoz (pl. `operationSelector`), majd a `View Controller` `viewDidLoad` metódusában az `Outlet` `selectedSegmentIndex` property-jét `0`-ra állítani.

```swift
operationSelector.selectedSegmentIndex = 0
```

Majd implementáljuk az `onOperationSelectorValueChanged` metódus belsejét:

```swift
switch operationSelector.selectedSegmentIndex {
	case 0:
		operationType = .add
	case 1:
		operationType = .multiply
	case 2:
		operationType = .divide
	default:
		return
}
```

Ezek után már csak annyi dolgunk van, hogy a kiszámítást elindító gomb megnyomásakor meghívódó akció metódusban `operationType` tartalmának megfelelő műveletet végezzünk (itt is érdemes switch case szerkezetet használni).

Ellenőrizzük, hogy a számológép működik!


# Szorgalmi feladatok

## Korábbi számítások (*`History` nézet*)

Adjunk hozzá egy `Text View`-t a nézetünk aljához, majd hozzunk létre hozzá egy `IBOutlet`et a `View Controller` interfészében (pl. `historyView` névvel)! A `Text View` csak olvasható legyen.


*A `Text View` legfőbb különbségei `UILabel`hez képest, hogy szerkeszthető és a kilógó szöveg görgethető.*

Módosítsuk az eredményeket kiszámító kódot oly módon, hogy az aktuális számításról bekerüljön egy sor a `Text View`-ba, pl. `13.00 + 13.00 = 26.00`!

<img width="350" height="350" alt="Képernyőfotó 2026-05-06 - 22 14 29" src="https://github.com/user-attachments/assets/48e9fe74-6086-4a23-8cdc-b99fedc8f313" />
