# iOS Labor 5 - Tabok, Sheet, Local notification

Kezdjük a mai labort egy egyszerű feladattal. Töltsük le az előző labor végállapotát:

[MyTodo_kezdo.zip](https://github.com/user-attachments/files/26111619/MyTodo_kezdo.zip)

Ezután állítsunk be egy szép alkalmazás ikont az appunknak.

## Alkalmazás ikon

Adjunk hozzá az alkalmazáshoz egy ikont! Letölthetjük a következőt:

[AppIcon.appiconset.zip](https://github.com/user-attachments/files/26111661/AppIcon.appiconset.zip)

Vagy létrehozhatunk nekünk tetszőt is pl. [ezen a weboldalon](https://www.appicon.co/#app-icon) keresztül, csak egy 1024x1024-es kép kell, amiből legyártja a megfelelő méreteket. 

Az ikoncsomag `AppIcon.appiconset` mappáját húzzuk bele az Assetek közé, és ezzel meg is volnánk!

## Beviteli mező mozgatása

> Vigyük át a `TextField`-et és a gombot a `toolbar`-ból a lista aljára, hogy a meglévő teendők után tudjunk felvenni új elemeket!

```
List {
	ForEach { ... }
	HStack {
		TextField("Új teendő", text: $newTodoTitle)
		    .padding(.leading, 8)
		Button {
		    if !newTodoTitle.isEmpty {
		        viewModel.addNewTask(with: newTodoTitle)
		        newTodoTitle = ""
		    }
		} label: {
		    Label("Hozzáad", systemImage: "plus")
		}.buttonStyle(.glassProminent)
	}
}
```

Ha most megnézzük, nem látjuk a gombnak a `+` ikonját, ezért a `label` paraméterként megadott `Label`-nek adjunk fehér színt:

`.foregroundStyle(.white)`

Ezzel elvittük a bevitelő mezőt és gombot az alsó toolbar-ból. Erre azért volt szükség, hogy bevezessük a tab bar-t! Mielőtt továbbmennénk, ellenőrizzük a kinézetet, minden rendben van-e a módosítás után!


## Tab bar

Tab-alapú megjelenítést SwiftUI-ban a `TabView` biztosít számunkra. A tab kinézetet előadáson már megismertük, a kóddal ismerkedjünk meg most. Az alkalmazás kiinduló pontján csomagoljuk be a meglévő `TodoView`-t egy ilyen nézetbe, így:

```
TabView {
    Tab("Teendők", systemImage: "tray") {
        TodoView()
    }
}
```

Nézzük, hogy néz ki a kód:

- `TabView`: Ő valósítja meg a tab-alapú viselkedést. Legegyszerűbb inicializálója egyszerűen a megjelenítendő nézeteket várja, ezek lesznek a `Tab`-ok.
- `Tab`: A `TabView`-ba kell őket pakolni. Nézzünk egy inicializálót:

```
init(
    _ titleKey: LocalizedStringKey,
    systemImage: String,
    @ViewBuilder content: () -> Content
) where Label == DefaultTabLabel
```

Az első paramétere a tab nevét fogja megadni, a második a megjelenítendő ikont, a harmadik pedig a tabhoz kapcsolódó nézet. Ellenőrizzük, hogy a most becsomagolt nézetünk tényleg ezt a konstruktort használja, és értjük a szintaktikát!

Futtassuk az alkalmazást, ha minden jól megy, már lesz egy tab bar az alkalmazás alján, ahol eddig az új todo-kat vettük föl. Jelenleg így kell kinéznie az appnak:

 
<img width="466" height="881" alt="Képernyőfotó 2026-03-18 - 15 44 24" src="https://github.com/user-attachments/assets/27b0aaa4-3143-46ad-bd7d-10d27977ffa4" />


## Beállítások nézet

Készítsünk egy beállítás nézetet, majd kössük be a tab bar-ra! A beállítás nézet elkészítése a labor végén lesz feladat, egyelőre:

- Hozzunk létre egy dummy nézetet
- Készítsünk neki view model-t
- Kössük be a tab bar-ra

### Hozzunk létre egy dummy nézetet

> Hozzunk létre új SwiftUI nézetet `SettingsView` néven a megfelelő mappába!
> 
> Cseréljük le a default `Text` szövegét arra, hogy `SettingsView`

### Készítsünk neki view modelt

> Hozzuk létre a filet `SettingsViewModel` néven (ismét a megfelelő mappába, már mondani sem kell).
> 
> Készítsük el az azonos nevű osztályt
> 
> Rakjuk rá már most az `@Observable` makrót. Gondolkozzunk el, mire is kell ez?
> 
> Vegyünk fel a nézetünkben egy ilyen típusú, `viewModel` nevű változót. Milyen property wrappert is kell most használnunk? Milyen láthatóságú legyen ez a property?

### Kössük be a tab bar-ra

Ahogy a `TodoView`-t is tettük. Használjuk a `gear` system image-t!

## Önálló feladat: Sheet-ek használata

Eddig kétféle appon belüli navigációt használtunk:

- Tab bar: egy van az alkalmazáson belül, általában a gyökér nézetben (alnézeten belül nem szoktuk használni). A mai laboron ismerkedtünk meg vele.
- `NavigationStack`: stack-szerű navigációt valósít meg. Gyakran használjuk Tab bar-ral együtt, az egyes tabokon belüli navigálásért. Előző laboron megismerkedtünk vele.

Most a sheet-tel fogunk megismerkedni, ami valamilyen modális, hamar eltűntethető nézetet jelent, ami vizuálisan az aktuális nézetünk fölött jelenik meg, részben kitakarva azt. [Dokumentáció.](https://developer.apple.com/design/human-interface-guidelines/sheets)

A sheetet jelen laboron a részletes nézetben fogjuk mutatni, és az értesítést lehet majd rajta beállítani. 

> Első lépésként vegyünk fel a `TodoItem`-en belül egy `Date` típusú property-t, `dueDate` néven. Ez a property fogja tárolni, mikor van az adott todo határideje. Alapértéke lehet a mai nap (egyszerűen `Date()`).

Ezután nézzük, hogyan lehet sheet-et megjeleníteni. A `TodoDetailView`-ban fogjuk megjeleníteni. Kövessük a lépéseket!

### Gomb felvétele

Vegyünk fel a prioritás szekcióban a prioritás mező alá a listába egy új gombot:

```
Button {
    // action
} label: {
    Text("Határidő és értesítés beállítása...")
}
```

Figyeljük meg a szöveget. Elsősorban MacOS-en szabály, de sokan iOS-en is alkalmazzák, hogy ha egy gombnyomás nem közvetlen végez valamit, hanem előtte elnavigál máshova, akkor a szöveg `...`-tal végződik. Példának elég a `File` menüpontra kattintani az Xcode menü baron.

Következő lépések:
> Vegyük fel a `@State private var isSheetPresented = false` property-t. Ő fogja kontrollálni a sheet megjelenését. 

> A gomb megnyomása esetén állítsuk ezt a változót igazra, hiszen ekkor szeretnénk, ha megjelenne. 

> Végül jelenítsük meg a sheet-et, ha igaz a változónk. Ehhez ezt a modifiert rakjuk a gombra:

```
.sheet(isPresented: $isSheetPresented) {
    Text("Értesítés beállítások")
        .presentationDetents([.medium, .fraction(0.3)])
}
```

Próbáljuk ki a sheet-et a Preview-ban!

Nézzük, mit is kellett csinálnunk, hogy a sheet megjelenjen:

- Kell egy `@State` bool változó, ami a megjelenést szabályozza.
- Amikor meg szeretnénk jeleníteni, ezt a változót igazra kell állítani. Amikor visszalépünk, pl. lehúzzuk a sheet-et (pun intended 💩) ez automatikusan majd vissza fog állni false-ra.
- Rá kell raknunk valamire a `.sheet` modifiert, és meg kell adni a bindingot, ami a megjelenést szabályozza (`isPresented` paraméter).
- A modifier-en belül pedig a megjelenítendő nézetet kell megadni, ami egyelőre csak egy text. 
- `.presentationDetents` modifier: nem kötelező, ha nincs, full screen lesz a sheet. Ha megadunk többet, lehet resize-olni. Ha van kedvünk, megadhatjuk neki a `.large` opciót is, megnézhetjük milyen a full screen.


### Sheet tartalma

A modális nézetünkben jelenítsünk meg egy date picker-t, amivel dátumot lehet kiválasztani, kössük azt a teendőnk `dueDate` property-jére:

```
DatePicker("Határidő",
           selection: $task.dueDate,
           displayedComponents: [.date])
```

## Értesítés kérése

Utolsó feladatként oldjuk meg, hogy értesítsen az app a teendőről. A sheet-be rakjunk egy gombot, amit megnyomva 5 másodperc múlva értesítsen az alkalmazás. Ez nem a legjobb funkció, de a lokális értesítések bemutatásának ez a legegyszerűbb módja.

### Értesítés kérése gomb

A sheet-ben jelenleg csak egy `DatePicker` van. Egészítsük ki, hogy ezt a kinézetet kapjuk (ha nem világos melyik UI elem micsoda, kérdezd a labvezt, segít):

<img width="212" height="150" alt="Képernyőfotó 2026-03-18 - 17 04 12" src="https://github.com/user-attachments/assets/92765591-4c6c-4df9-b012-e1cb497bd4fd" />

Az értesítésért felelős kódot a gomb `action` paramétereként adott closure-be írjuk a továbbiakban!

1.) Engedély kérése - egyszer kell csak adnunk az app használata során

```
UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .badge, .sound]) { success, error in
    if success {
        print("All set!")
    } else if let error {
        print(error.localizedDescription)
    }
}
```

2.) Értesítés összerakása

```
let content = UNMutableNotificationContent()
content.title = task.title
content.body = "A határidő ma van!"
```

3.) Trigger beállítása pl. 5 másodpercre

`let trigger = UNTimeIntervalNotificationTrigger(timeInterval: 5, repeats: false)`

4.) Request összerakása

```
let uuidString = UUID().uuidString
let request = UNNotificationRequest(identifier: uuidString, content: content, trigger: trigger)
```

5.) Utolsó lépés: Request hozzáadása

```
let notificationCenter = UNUserNotificationCenter.current()
notificationCenter.add(request)
```

Teszteljük az értesítést! Elsőre mikor a gombra nyomunk, engedélyt kér, értesítést ekkor nem fog elhelyezni. Minden további gombnyomásnál viszont már igen. Ahhoz, hogy ezek a meg is jelenjenek, lépjünk ki az appból a kis házikó gomb segítségével a főképernyőre! Erre azért van szükség, mert ha az app az előtérben van, a notification nem jelenik meg, hanem egy eseménykezelővel tudnánk azt lekezelni.