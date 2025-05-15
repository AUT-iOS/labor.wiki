# `iOS` alapú szoftverfejlesztés - Labor `11`

## A labor témája

* [iFitness](#ifitness)
    * [Projekt létrehozása, áttekintése](#projekt)
    * [iOS app UI](#ios-ui)
    * [watchOS app UI](#watch-ui)
    * [WatchConnectivity framework](#watchConn)
* [További feladatok](#tovabbi)
    * [ContentViewModel](#contentViewModel)
    * [iOS ContentView](#contentView)
    * [Watch kód](#watchos)
* [Szorgalmi feladat: Edzéstípus](#szorgalmi-feladat)

A laboron egy fitness appot fogunk létrehozni, amely telefonon mutatja az órán mért pulzusadatokat (ezek mock-kolt adatok lesznek). A labor célja a watchOS-re történő fejlesztéssel és az Apple Combine nevű reaktív keretrendszerrel történő alapszintű megismerkedés. A végső appok így fognak kinézni:
<img width="509" alt="iosapp" src="https://user-images.githubusercontent.com/42976408/205032403-dd651840-a9b3-4826-ac89-023ac57b5885.png">
<img width="378" alt="watchapp" src="https://user-images.githubusercontent.com/42976408/205032435-ebdb1497-beb2-4abb-88f5-472d35df10e3.png">


## Projekt létrehozása, áttekintése <a id="projekt"></a>
> Hozzunk létre egy új watchOS App projektet iFitness néven. Az apphoz tartozzon egy iOS companion app is! (Sidenote: Xcode 13 esetén iOS App with Watch App-et válasszuk, SwiftUI-t, és a watchOS kódot az extension targetbe írjuk!)
<img width="732" alt="create-project" src="https://user-images.githubusercontent.com/42976408/205032485-0f2221df-1b12-4c4d-a5b5-0224a7e3dce5.png">


Két target jön létre a projektbeállításoknál, és két mappa a projekt struktúrában:

 - iFitness
 - iFitness Watch App

 Előbbi az iOS kódot tartalmazza, utóbbi a watchOS kódot. A UI-t mindkét appnál SwiftUI segítségével fogjuk megcsinálni.
 

## iOS app UI <a id="ios-ui"></a>
> A ContentView-ból távolítsuk el az alapértelmezetten létrejött VStack-et, és rakjunk bele egy Text-et:

```swift
Text("iFitness").font(.largeTitle)
```

> Az app neve mellé szeretnénk tenni a kapcsolat állapotát az órával, ehhez ágyazzuk be az imént létrehozott text-et HStack-be, és adjunk hozzá egy kiinduló állapotot leíró label-t:

```swift
Label("Not activated", systemImage: "x.circle.fill").foregroundColor(.red)
```

> Hogy a két elem között legyen hely, adjunk egy Spacer-t közéjük.

> Ágyazzuk most be az eddigi UI elemeinket egy VStack-be, hogy a pulzusadatokat tartalmazó elemet alájuk tudjuk adni! A VStack spacing paramétere legyen 16!

> Ha ezzel megvagyunk, adjuk hozzá a pulzus nézetet:

```swift
ZStack {
	RoundedRectangle(cornerRadius: 16.0)
		.foregroundColor(.gray.opacity(0.2))
		.frame(height: 100)
	HStack {	
		Image(systemName: "heart.slash.fill")
			.font(.system(size: 72))
			.foregroundColor(.red)
		Spacer()
		Text("--- BPM").font(.system(size: 36))
	}.padding()
}
```

Jelenleg a VStack nem tölti ki az egész képernyőt, holott mi azt szeretnénk. Erre gyors megoldás, ha az egészet betesszük egy GeometryReader-be:

```swift
GeometryReader { geo in
...
}
```

Ezután már csak egy padding-ot kell rakni a VStack-re, hogy úgy nézzen ki, mint ahogy az elején elképzeltük!



## watchOS app UI <a id="watch-ui"></a>
Ezesetben az óra UI nagyon egyszerű.
> Cseréljük le a VStack-ben lévő kódot az alábbira:

```swift
Image(systemName: "heart.fill")
                .font(.system(size: 72))
                .imageScale(.large)
                .foregroundColor(.accentColor)
Text("Measurement ongoing")
```

## WatchConnectivity framework<a id="watchConn"></a>
Az Apple Watch és iPhone közti kommunikációhoz szükséges API-ok a WatchConnectivity framework-ben vannak. Implementáljuk most az iOS oldalát a kommunikációnak!

> Első lépésként készítsünk egy enum-ot, amiben az óra és telefon kapcsolatának lehetséges állapotai vannak.

```swift
enum WatchConnectionStatus {
    case activated
    case inactive(Error?)
    case notActivated(Error?)
}
```

Ezután írjuk meg a kommunikációt!

> Hozzunk létre egy új Swift file-t, WatchCommunicator.swift néven! Figyeljünk rá, hogy ne a watchOS-es mappába hozzuk létre, vagy ha mégis így tettünk, vigyük át az iOS fileok mellé, és a target-et is állítsuk át:
> ![](img/target.png)

> Hozzuk létre az osztályt, és adjunk neki egy statikus singleton instance-t!

```swift
class WatchCommunicator {
    static let signletonInstance = WatchCommunicator()
}
```

Az osztállyal való kommunikálásra most a Combine framework-öt használjuk! Az Apple saját szavait használva:

„The Combine framework provides a declarative approach for how your app processes events. Rather than potentially implementing multiple delegate callbacks or completion handler closures, you can create a single processing chain for a given event source. Each part of the chain is a Combine operator that performs a distinct action on the elements received from the previous step.”

Első lépésként vegyünk fel 3 Subject-et, pontosabban a PassthroughSubject-et. Ezek olyan objektumok, melyekre rá lehet iratkozni, és manuálisan is lehet küldeni nekik adatot, amit aztán a feliratkozók megkapnak. Vegyünk fel továbbá két AnyPublisher-t! Ezek olyan objektumok, amikre csak feliratkozni lehet, manuálisan adatot küldeni nem.
> Vegyünk fel 3 subject-et és két AnyPublisher-t:

```swift
private let connectionSubject = PassthroughSubject<WatchConnectionStatus, Never>()
private let receiveMessageSubject = PassthroughSubject<[String:Any], Never>()
    
// Outputs
let connectionPublisher: AnyPublisher<WatchConnectionStatus, Never>
let messagePublisher: AnyPublisher<[String:Any], Never>
    
// Inputs
let sendMessageSubject = PassthroughSubject<String, Never>()
```
> és egy Set-et, amiben a feliratkozásokat tároljuk:

```private var bag = Set<AnyCancellable>()```

> Hogy az error-ok eltűnjenek, csak importálni kell a szükséges framework-öket:

```swift
import WatchConnectivity
import Combine
```

> Az osztályunk származzon le az NSObject osztályból, és valósítsa meg a WCSessionDelegate protokollt!

> Adjunk init-et az osztálynak:

```swift
private override init() {
	connectionPublisher = connectionSubject.eraseToAnyPublisher()
	messagePublisher = receiveMessageSubject.eraseToAnyPublisher()
	super.init()
	if WCSession.isSupported() {
		let session = WCSession.default
		session.delegate = self
		session.activate()
	}
	sendMessageSubject.sink { [weak self] msg in
		// TODO: elküldeni az üzenetet
	}.store(in: &bag)
}
```

Valósítsuk meg azokat a függvényeket, amelyek a WCSessionDelegate-hez kellenek:

```swift
func session(_ session: WCSession, activationDidCompleteWith activationState: WCSessionActivationState, error: Error?) {
	switch activationState {
	case .activated:
		connectionSubject.send(.activated)
	case .inactive:
		connectionSubject.send(.inactive(error))
	case .notActivated:
		connectionSubject.send(.notActivated(error))
	@unknown default:
		return
	}
}

func sessionDidBecomeInactive(_ session: WCSession) {}

func sessionDidDeactivate(_ session: WCSession) {}
```


A ``session(_:, activationDidCompleteWith:, error:)`` függvényben a ```connectionSubject```-re elküldjük a friss állapotát a telefon-óra kapcsolatnak. Ezt a ``.send()``-el tudjuk megtenni.

A protokoll ``session(_:, didReceiveMessage:)`` függvénye fut le üzenet érkezése esetén. Ekkor az üzenetet továbbítsuk az összes ``receiveMessageSubject``-re hallgatózó feliratkozónak! 

> Valósítsuk meg az üzenet fogadást!
 
```swift
func session(_ session: WCSession, didReceiveMessage message: [String : Any]) {
        receiveMessageSubject.send(message)
}
```


Végül implementáljuk az üzenetek küldését. Az üzenet String-eket Dictionnary-ben fogjuk küldeni, a ```message``` key alatt. Minden elküldendő üzenet a ```sendMessageSubject```-en keresztül fog érkezni hozzánk, amire at ```init```-ben hallgatózunk. 

> Másoljuk be az üzenet küldő függvényt:
 
```swift
private func sendMessage(with stringValue: String) {
	if WCSession.default.isReachable {
		let msg = ["message": stringValue]
		WCSession.default.sendMessage(msg, replyHandler: nil)
	}
}
```


> Utolsó lépésként pedig hívjuk meg a függvényt ahol a TODO-nk van!




# További feladatok <a id="tovabbi"></a>
## ContentViewModel<a id="contentViewModel"></a>
Most, hogy már van a kommunikációt kezelő osztályunk, kössük össze az iOS UI-al! Ehhez készítsünk egy view model-t, ContentViewModel néven, ami legyen ObservableObject!

> A Combine importálása után vegyük fel a következő propertyket:

```swift
private let watchCommunicator = WatchCommunicator.signletonInstance
private var bag = Set<AnyCancellable>()
    
@Published var connectionStatus: WatchConnectionStatus = .notActivated(nil)
@Published var heartRate: String = "---"
```

> Majd az init-ben iratkozzunk fel a WatchCommunicator példány ``messagePublisher``-ére a main threaden, az üzenet dictionnary-ből kiszedve a pulzust, String-gé alakítva:

```swift
init() {
	watchCommunicator.messagePublisher
		.receive(on: DispatchQueue.main)
		.compactMap { dict in
			if let hr = dict["message"] as? Int {
				return "\(hr)"
			} else {
				return "---"
			}
		}.assign(to: &$heartRate)
}
```
 

> Ugyanitt, a fentihez analóg módon, kössük rá a megfelelő publisher-t a ``connectionStatus`` változóra!



## ContentView<a id="contentView"></a>
> Hozzunk létre egy ContentViewModel példányt a UI számára, és kössük be a view model adatait a nézetekbe (connectionStatus és heartRate)! Frissítsük a képeket is:

- ``checkmark.circle.fill``, ha connected állapot van
- ``exclamationmark.bubble.fill``, ha inaktív
- ``x.circle.fill``, ha not activated
- ``heart.fill``, ha van pulzus adat

> Ne felejtsünk el az iFitnessApp file-ban átadni egy view modelt a nézetünknek!


## Watch kód<a id="watchos"></a>
Az iOS appunk már teljesen fel van készítve arra, hogy adatokat fogadjon az órától, és azokat megjelenítse a felhasználói felületen. Most már csak az órának kell küldenie az adatokat. A pulzusadatok lekérése hosszadalmas (és kell hozzá Apple Watch), helyette 5 másodpercenként fogunk valamilyen 50 és 200 közötti random értéket küldeni a telefonnak. 

Első lépésként az óra UI-t alakítsuk át.
> Cseréljük le a VStack belsejét az alábbira:

```swift
Image(systemName: "heart.fill")
	.font(.system(size: 72))
	.imageScale(.large)
	.foregroundColor(.accentColor)
Text("Measurement ongoing")
```

> Készítsük el a WatchCommunicator mintájára a PhoneCommunicator osztályt!

```swift
class PhoneCommunicator: NSObject, WCSessionDelegate {
    
    private let receiveMessageSubject = PassthroughSubject<[String:Any], Never>()
    
    // Outputs
    let messagePublisher: AnyPublisher<[String:Any], Never>
    
    // Inputs
    let sendMessageSubject = PassthroughSubject<Int, Never>()
    
    private var bag = Set<AnyCancellable>()
    
    static let instance = PhoneCommunicator()
    
    private override init() {
        messagePublisher = receiveMessageSubject.eraseToAnyPublisher()
        super.init()
        if WCSession.isSupported() {
            let session = WCSession.default
            session.delegate = self
            session.activate()
        }
        
        sendMessageSubject.sink { msg in
            if WCSession.default.isReachable {
                let msg = ["message": msg]
                WCSession.default.sendMessage(msg, replyHandler: nil)
            }
        }.store(in: &bag)
    }
    
    func session(_ session: WCSession, activationDidCompleteWith activationState: WCSessionActivationState, error: Error?) {
        
    }
    
    func session(_ session: WCSession, didReceiveMessage message: [String : Any]) {
        receiveMessageSubject.send(message)
    }
    
}
```

A megoldás teljesen azonos mint az iOS kódban.

> Adjunk hozzá a watchOS projekthez egy HeartRateViewModel osztályt:

```swift
class HeartRateViewModel: ObservableObject {
        
    private let phoneCommunicator = PhoneCommunicator.instance
    
    private var bag = Set<AnyCancellable>()
    
    let timerPublisher = Timer.publish(every: 5.0, on: RunLoop.main, in: .default)
        
    init() {
        timerPublisher
            .autoconnect()
            .map { _ in return Int.random(in: 50...200) }
            .subscribe(phoneCommunicator.sendMessageSubject)
            .store(in: &bag)
    }

}
```

A létrehozott Combine ``Timer`` 5 másodpercenként küldi az aktuális dátumot. Ezt az ``init``-ben átalakítjuk a ``map``-en belül, random Int-té, majd feliratkoztatjuk a PhoneCommunicator ``sendMessageSubject``-ét, így ahányszor a timer elsül, új üzenet küldődik. Végül eltároljuk a feliratkozást a ``bag``-be, így ha az objektum megszűnik, akkor a feliratkozás is. Az ``autoconnect()`` metódus pedig biztosítja, hogy amint szerez egy felirtatkozót a ``Timer``, el is indul. **Példányosítsuk a ViewModelt a ContentView-ban**, és el is készültünk!

**Nincs más hátra, mint a megoldásunk kipróbálása. Itt két dologra kell figyelni**.
- Az iOS és WatchOS app egyszerre fusson (szimulátorban)

<img width="624" alt="image" src="https://github.com/user-attachments/assets/0ec0ee7f-be38-4941-ba3d-0a54a9aabbff">

- Olyan iPhone szimulátort válasszunk ki, amelyhez van párosított Apple Watch. Amennyiben nem látunk ilyet a meglévő szimulátorok között, könnyen létrehozhatunk egyet, ha a Window -> Devices and simulators opciót választjuk a menüsorból (Command + Shift + 2), majd a bal alsó sarokban egy új szimulátort készítünk. Itt lehetőségünk lesz megadni, hogy legyen a telefonhoz párosított óra.
<img width="523" alt="image" src="https://github.com/user-attachments/assets/d134f7a2-4151-46d6-ada8-8d8eefe9395e">



# Szorgalmi feladat: Edzéstípus <a id="szorgalmi-feladat"></a>
Az iOS alkalmazásban lehessen kiválasztani aktív edzés típust, amit változtatva a watchOS appban változzon a UI szövege. Például így:


<img width="678" alt="szorgalmi" src="https://user-images.githubusercontent.com/42976408/205032615-199c8bf1-3e55-4440-b2ab-876b0779e66e.png">
