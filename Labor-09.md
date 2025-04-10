# `iOS` alapú szoftverfejlesztés - Labor `9`

# Labor 9 – Háttérben futó számítás és értesítés SwiftUI-ban

## Célkitűzés
Készíts egy SwiftUI alapú iOS alkalmazást, amely egy erőforrás-igényes számítást (prímszámok összegzése) futtat háttérszálon, és értesítést küld az eredmény elkészültéről. Az alkalmazásban jelenjen meg a számítás közbeni állapot, valamint lehessen megszakítani a műveletet.

## Feladatleírás

### 1. ViewModel készítése
- Hozz létre egy `Observable` View Model osztályt, amely kezeli a háttérműveletet.
- Legyen benne:
  - Bool változó, hogy éppen dolgozik-e
  - Double progress változó
  - Az eredményt eltároló változó
  - Prímszámok összegét számoló, számításintenzív függvény
  - `cancelWork()` függvény

  
---

A számításintenzív függvény számolja ki a prímszámok összegét n-ig! Érdemes n >= 10000-et választani, hogy idő legyen míg lefut a folyamat.

- Használj `DispatchQueue.global()`-t a számítás háttérben történő elvégzéséhez.
- Frissítsd a `progress` értékét minden cikluslépésnél.
- Az eredmény és progress jelenjen meg UI-on.

Segítségül használható a következő függvény, ami megmondja egy adott számról, hogy prím-e:

``` swift
func isPrime(_ n: Int) -> Bool {
    if n < 2 { return false }
    if n == 2 { return true }
    if n % 2 == 0 { return false }

    let limit = Int(Double(n).squareRoot())
    for i in stride(from: 3, through: limit, by: 1) {
        if n % i == 0 {
            return false
        }
    }
    return true
}
```

### 2. Felhasználói felület (UI)
- Alkalmazz megfelelő adatkötést a View Modelhez!
- Készítsd el a nézetet:
  - Ha épp számolás megy, mutasd a progress százalékos értékét.
  - Ha a számítás befejeződött, mutasd az eredményt.
  - Legyen egy gomb, amely elindítja vagy megszakítja a számítást.
- Gomb színe és szövege változzon a státusztól függően (pl. Kék = Start, Piros = Cancel).

<div style="display: flex; gap: 10px;">
  <img src="labor_09/img/running.png" alt="running" style="width: 40%;" />
  <img src="labor_09/img/result.png" alt="result" style="width: 40%;" />
</div>

### 3. Értesítés küldése
- Kérj engedélyt értesítésre a felhasználótól, pl. amikor a nézet megjelenik (`onAppear`).
- A számítás befejeztével küldj push értesítést 3 másodperces késleltetéssel!
  - Ehhez segítség: 

``` swift
private func sendNotification() {
    let content = UNMutableNotificationContent()
    content.title = ...
    content.body = ...
    content.sound = ...

    let trigger = UNTimeIntervalNotificationTrigger(...)
    let request = UNNotificationRequest(...)

    UNUserNotificationCenter.current().add(request)
}
```

- Ahhoz, hogy az értesítés az appon belül is megjelenjen, a View Model feleljen meg a `UNUserNotificationCenterDelegate` protokollnak, származzon le az `NSObject` ősből, és valósítsa meg a protokoll kötelező függvényeit.


## Szorgalmi Feladatok
- Progress Bar hozzáadása: Ne csak százalékot írj ki, hanem vizuális progress bar-t is mutass.
- Időmérés: Mérd meg, mennyi ideig futott a számítás, és jelenítsd meg.

## Beküldendő
- Xcode projekt `.zip`-elve