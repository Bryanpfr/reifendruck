# Reifendruck-App für Rennräder (iOS) – Projektplan

## 1. Ziel

Eine iOS-App berechnet den optimalen Reifendruck (vorne und hinten getrennt) für ein Rennrad. Grundlage sind:

- **Außentemperatur** (automatisch aus Wetterdaten am aktuellen Standort bzw. zur geplanten Startzeit)
- **Straßenbeschaffenheit** (vom Fahrer gewählt)
- **Fahrergewicht + Radgewicht** (Systemgewicht)
- **Reifentyp** (Tubeless / Schlauch Butyl / Schlauch Latex / TPU / Schlauchreifen) und **Reifenbreite**
- **Felgen-Innenweite** und Felgentyp (hooked / hookless), weil sie die echte Reifenbreite und den maximal erlaubten Druck bestimmen

Man kann **mehrere Fahrräder** anlegen (z. B. Rennrad, Winterrad, Zeitfahrrad), jedes mit eigenen Reifen- und Felgendaten.

---

## 2. Technik

| Bereich | Wahl | Begründung |
|---|---|---|
| Sprache / UI | **Swift + SwiftUI** | Standard für iOS, wenig Code für Formulare und Listen |
| Mindestversion | **iOS 17** | Damit lässt sich SwiftData nutzen |
| Speicherung | **SwiftData** (optional iCloud-Sync über CloudKit) | Fahrräder und Profil bleiben lokal gespeichert und werden optional zwischen iPhone und iPad synchronisiert |
| Wetter | **Apple WeatherKit**, Alternative: **Open-Meteo** | WeatherKit liefert die Daten der Apple-Wetter-App (500.000 Abrufe pro Monat inklusive, setzt das Apple Developer Program voraus). Open-Meteo ist kostenlos und braucht keinen API-Key. |
| Standort | **CoreLocation** („Beim Verwenden der App“) | Für das Wetter am Standort; alternativ manuelle Ortswahl |
| Architektur | MVVM, Services über Protokolle | Die Berechnung lässt sich unabhängig testen und die Wetterquelle austauschen |
| Tests | XCTest / Swift Testing | Für die Druckformel unverzichtbar |

> ⚠️ **Wichtig:** Für die iOS-Entwicklung brauchst du einen **Mac mit Xcode**. Unter Windows lässt sich keine iOS-App bauen. Möglich sind ein eigener Mac (ein Mac mini reicht) oder ein Cloud-Mac (z. B. MacinCloud). Für WeatherKit, TestFlight und den App Store kommt das **Apple Developer Program** hinzu (99 €/Jahr).

---

## 3. Datenmodell

```swift
@Model class RiderProfile {
    var weightKg: Double           // Fahrergewicht
    var gearWeightKg: Double       // Kleidung, Flaschen, Taschen (Standard: 2 kg)
    var preferredUnit: PressureUnit // .bar / .psi
    var comfortBias: Double        // -1 (komfortabel) … +1 (straff), Standard 0
}

@Model class Bike {
    var name: String               // "Canyon Ultimate"
    var bikeWeightKg: Double
    var frontLoadShare: Double     // Lastverteilung vorne, Standard 0.45
    var front: TireSetup
    var rear: TireSetup
    var isDefault: Bool
    var createdAt: Date
}

struct TireSetup: Codable {
    var tireType: TireType         // .tubeless, .tubeButyl, .tubeLatex, .tubeTPU, .tubular
    var nominalWidthMm: Double     // 25, 28, 30, 32 …
    var rimInnerWidthMm: Double    // 19, 21, 23, 25 …
    var rimType: RimType           // .hooked, .hookless
    var tireMaxBar: Double?        // Angabe auf der Reifenflanke
    var tireMinBar: Double?
}

enum RoadSurface { case perfect, normal, worn, rough, cobbles, gravel }
enum Wetness   { case dry, wet }
```

---

## 4. Berechnungsmodell

Der Druck wird in vier Schritten berechnet.

### Schritt 1: Effektive Reifenbreite
Auf breiteren Felgen baut der Reifen breiter auf. Als Faustregel gilt pro mm Felgen-Innenweite über 19 mm etwa +0,4 mm Reifenbreite:

```
w_eff = w_nominal + 0.4 × (rimInner − 19)
```

### Schritt 2: Basisdruck aus Breite und Systemgewicht
Ausgangspunkt ist eine Referenztabelle für den **Hinterreifen bei 80 kg Systemgewicht** auf gutem Asphalt mit Butylschlauch. Zwischenwerte werden linear interpoliert:

| w_eff (mm) | 23 | 25 | 28 | 30 | 32 | 35 |
|---|---|---|---|---|---|---|
| P_ref (bar) | 6,9 | 6,0 | 5,0 | 4,6 | 4,1 | 3,6 |

```
m_system  = Fahrer + Ausrüstung + Rad
P_rear    = P_ref(w_eff) × (1 + 0.9 × (m_system / 80 − 1))
P_front   = P_rear × frontFactor        // abgeleitet aus Lastverteilung, ca. 0.92
```

> Die Tabelle und die Faktoren sind **Startwerte**. In Phase 2 werden sie mit etablierten Rechnern (SRAM/Zipp, SILCA, Schwalbe, Continental) für etwa 30 Kombinationen abgeglichen und dann festgeschrieben. Alle Konstanten liegen zentral in einer Datei `PressureConstants.swift`.

### Schritt 3: Korrekturfaktoren

| Einflussgröße | Faktor |
|---|---|
| **Straße:** perfekter Asphalt | 1,03 |
| normaler Asphalt | 1,00 |
| abgefahrener Asphalt / Flicken | 0,95 |
| rau / grob | 0,90 |
| Kopfsteinpflaster | 0,85 |
| Schotter / Gravel | 0,80 |
| **Reifen:** Butylschlauch | 1,00 |
| Latex- / TPU-Schlauch | 0,97 |
| Tubeless | 0,95 |
| Schlauchreifen | 1,00 |
| **Nässe** (Regen laut Wetter oder manuell) | 0,93 |
| **Komfort-Regler** | 1 + 0,05 × comfortBias |

### Schritt 4: Temperatur (Gay-Lussac)
Die Luft im Reifen verliert Druck, wenn es draußen kälter ist als dort, wo gepumpt wird. Die App rechnet deshalb den **Pumpdruck** aus, also den Druck, den du im Keller oder in der Wohnung einstellen musst, damit draußen der Zieldruck anliegt:

```
P_pump = (P_ziel + 1.013) × (T_pump_K / T_draußen_K) − 1.013     // bar, Überdruck
```

*Beispiel:* Zieldruck 4,5 bar, draußen 8 °C, gepumpt bei 20 °C → **4,7 bar pumpen**.
Die Pumptemperatur ist einstellbar (Standard 20 °C). Als Außentemperatur dient der Wert zur geplanten Startzeit aus der stündlichen Vorhersage.

### Schritt 5: Sicherheitsgrenzen
- **Hookless-Felgen:** Höchstens **5,0 bar (72,5 psi)** gemäß ETRTO/ISO. Liegt die Empfehlung darüber, wird sie gekappt und ein Warnhinweis angezeigt.
- Die Min- und Max-Angaben des Reifens werden eingehalten, falls hinterlegt.
- Ergebnis auf 0,05 bar bzw. 1 psi runden.

### Rechenbeispiel
Fahrer 75 kg, Ausrüstung 2 kg, Rad 8 kg (85 kg), 28 mm Tubeless auf 21 mm Felge, abgefahrener Asphalt, trocken, 8 °C:

- w_eff = 28,8 mm → P_ref ≈ 4,84 bar
- Gewichtsfaktor 1,056 → 5,11 bar
- × 0,95 (Tubeless) × 0,95 (Straße) → **hinten 4,61 bar**, **vorne ≈ 4,24 bar**
- Temperatur: Pumpdruck **hinten ≈ 4,85 bar**, **vorne ≈ 4,46 bar**

---

## 5. Screens

1. **Onboarding:** Fahrergewicht, Einheit (bar/psi), Standortfreigabe, erstes Fahrrad anlegen.
2. **Home / Empfehlung** (Hauptscreen):
   - Fahrradauswahl oben (Picker bzw. horizontales Wischen zwischen den Rädern)
   - Wetterkarte: Temperatur, Regen ja/nein, Ort, Startzeit (Standard: jetzt, einstellbar)
   - Auswahl der Straßenbeschaffenheit (Segment bzw. Chips mit Icons)
   - **Große Anzeige vorne und hinten**: Zieldruck und darunter „Pumpen auf …“
   - Hinweise wie „Hookless-Limit erreicht“ oder „Nass: Druck reduziert“
3. **Garage:** Liste aller Fahrräder, anlegen, bearbeiten, duplizieren, löschen, Standardrad festlegen.
4. **Fahrrad bearbeiten:** Name, Gewicht, Reifen vorne und hinten (Typ, Breite, Felge), Option „hinten = vorne“.
5. **Einstellungen:** Profil, Einheit, Pumptemperatur, Komfort-Regler, Wetterquelle, Hinweise zur Berechnung und Haftungsausschluss.

---

## 6. Projektstruktur

```
ReifendruckApp/
├─ App/                 ReifendruckApp.swift
├─ Models/              RiderProfile, Bike, TireSetup, Enums
├─ Calculation/         PressureCalculator.swift, PressureConstants.swift
├─ Services/            WeatherService (Protokoll), WeatherKitService,
│                       OpenMeteoService, LocationService
├─ Features/
│  ├─ Home/             HomeView, HomeViewModel
│  ├─ Garage/           GarageView, BikeEditView
│  ├─ Onboarding/
│  └─ Settings/
├─ Resources/           Assets, Localizable (de/en)
└─ Tests/               PressureCalculatorTests, WeatherServiceMock
```

`PressureCalculator` ist eine reine Funktion `(Input) -> Result` ohne UI- oder Netzwerkabhängigkeit und lässt sich dadurch vollständig testen.

---

## 7. Umsetzung in Phasen

| Phase | Inhalt | Ergebnis |
|---|---|---|
| **0 – Setup** | Mac/Xcode, Apple Developer Account, Xcode-Projekt, Git | Leere App läuft im Simulator |
| **1 – Kern-Rechner** | Datenmodell und `PressureCalculator` mit Unit-Tests, Temperatur zunächst manuell | Druck lässt sich berechnen |
| **2 – Kalibrierung** | Abgleich mit bekannten Rechnern, Konstanten justieren, eigene Fahrten testen | Plausible Werte |
| **3 – Mehrere Räder** | Garage, Bearbeiten, SwiftData-Speicherung, Standardrad | Mehrere Räder verwaltbar |
| **4 – Wetter** | CoreLocation, WeatherKit (bzw. Open-Meteo), stündliche Vorhersage, Regen erkennt „nass“, Caching (z. B. 15 min) | Automatische Temperatur |
| **5 – UI-Feinschliff** | Home-Design, bar/psi, Dark Mode, Onboarding, Fehlerzustände (kein Netz, kein Standort) | Alltagstauglich |
| **6 – Release** | TestFlight, App-Icon, Datenschutzangaben (Standort), App-Store-Einreichung | Im App Store |

---

## 8. Ideen für später

- **Feedback-Lernen:** Nach der Fahrt „zu hart / passt / zu weich“ angeben. Daraus entsteht ein persönlicher Offset pro Rad.
- **Widget und Apple Watch:** Druck für das Standardrad auf dem Homescreen.
- **Mehrere Laufradsätze** pro Rad (z. B. Training und Wettkampf).
- **Strava- oder Routenimport:** Straßenbelag aus der Route abschätzen.
- **Erinnerung:** „Seit 5 Tagen nicht gepumpt – Druckverlust prüfen“ (besonders bei Latex/Tubeless).
- **Siri-Kurzbefehl:** „Welchen Reifendruck brauche ich heute?“

---

## 9. Risiken und Hinweise

- Die Formel ist ein **Modell**. Ein Haftungshinweis in der App ist Pflicht, und die Herstellergrenzen von Reifen und Felge haben immer Vorrang.
- WeatherKit verlangt die Apple-Weather-Attribution (Logo und Link) in der UI.
- Die Standortberechtigung braucht eine klare Begründung im `Info.plist`, sonst gibt es Probleme bei der App-Review.
