# E-Bike-Ladung bei ~90 % abschalten (Home Assistant)

Ziel: Das E-Bike-Ladegerät soll **nicht mehr auf 100 %**, sondern nur noch auf
**ca. 90 %** laden. Die Abschaltung läuft über die **Ladestromüberwachung** der
Steckdose („Switch Bikeladung").

## Warum die reine Strom-Schwelle sonst immer ~100 % erreicht

E-Bike-Ladegeräte laden nach dem **CC/CV-Prinzip**:

- **Konstantstrom-Phase (CC), ~0 % bis ~85–90 %:** Das Ladegerät zieht
  durchgehend **vollen Strom**. Beobachtet an der Steckdose: konstant **~0,85 A**
  (≈ 195 W bei 230 V). In dieser Phase lässt sich am Strom der Ladestand **nicht**
  ablesen – 50 % sehen aus wie 80 %.
- **Konstantspannung-Phase (CV), ab ~85–90 %:** Der Strom **fällt ab** und läuft
  gegen den Standby-Wert (**~0,05 A**). Das „Ladeende" (≈ 100 %) liegt nahe
  diesem Standby-Strom.

Kernpunkt: Eine Automation nach dem Muster „ausschalten, wenn Strom **unter
Schwelle X**" triggert in dieser Auslaufphase. Liegt die Schwelle **zu tief**
(nahe 0,1 A), wird sie erst ganz am Ende erreicht → **~100 %**. Bei 90 % ist der
Strom noch fast voll.

**Lösung:** Die Schwelle **höher** setzen, damit sie schon **früh im Abfall**
(am „Knie" der Kurve, ~90 %) auslöst.

## Gemessene Eckwerte (Sensor „Switch Bikeladung Stromstärke", Einheit A)

| Zustand              | Strom        |
|----------------------|--------------|
| Standby / Leerlauf   | ~0,05 A      |
| Laden (CC-Phase)     | ~0,85 A      |
| Ladeende (~100 %)    | ~0,05–0,1 A  |

Der ~90 %-Punkt liegt im Abfall zwischen 0,85 A und 0,1 A. Ein guter
**Startwert** ist etwa die **Hälfte des Ladestroms**, also **~0,45 A**.

## Automation

> Entity-IDs vor dem Speichern prüfen (Einstellungen → Geräte & Dienste →
> Entitäten, Suche „Bikeladung"). Unten die wahrscheinlichen IDs.

```yaml
alias: E-Bike Ladung Stopp bei ~90%
description: Schaltet die Bikeladung ab, sobald der Ladestrom am "Knie" abfällt (~90%).
triggers:
  - trigger: numeric_state
    entity_id: sensor.switch_bikeladung_stromstarke   # Strom-Sensor (A) – ID prüfen
    below: 0.45                                        # Kalibrierwert, siehe unten
    for:
      minutes: 3                                       # Entprellung
conditions:
  - condition: state
    entity_id: switch.switch_bikeladung                # Steckdosen-Schalter – ID prüfen
    state: "on"
actions:
  - action: switch.turn_off
    target:
      entity_id: switch.switch_bikeladung
mode: single
```

### Die drei wichtigen Punkte

1. **Schwelle höher statt tiefer** (`below: 0.45` statt nahe 0,1) → Abschaltung
   bei ~90 % statt ~100 %.
2. **`for: minutes: 3` (Entprellung):** Beim Einstecken springt der Strom sofort
   auf ~0,85 A (über der Schwelle), es gibt also keinen Fehlstart; kurze
   Schwankungen werden ignoriert.
3. **`condition: switch = on`:** Nur abschalten, wenn wirklich geladen wird.

Der Standby-Strom (0,05 A) liegt zwar unter der Schwelle, löst aber nichts aus:
Ein `numeric_state`-Trigger feuert nur beim **Unterschreiten** (Kreuzen von oben),
nicht wenn der Wert ohnehin schon darunter liegt.

## Kalibrierung des Schwellwerts (`below`)

- **Grob (sofort):** Mit **0,45 A** starten (≈ halber Ladestrom).
- **Genau (empfohlen, eine Ladung lang):** Einmal laden und parallel den SOC im
  Bike-Display beobachten. **Sobald das Display 90 % zeigt, den aktuellen Wert des
  Strom-Sensors ablesen** und diesen Wert (evtl. −0,03 A Reserve) als `below`
  eintragen.

Weil die Kurve am Ende steil abfällt, verschiebt schon eine kleine Änderung der
Schwelle den Abschalt-SOC deutlich: einmal einstellen, nächste Ladung prüfen, um
wenige Hundertstel-Ampere nachjustieren.

- Schaltet **zu früh** ab (< 90 %) → Schwelle **senken** (z. B. 0,45 → 0,40).
- Schaltet **zu spät** ab (Richtung 100 %) → Schwelle **erhöhen** (z. B. 0,45 → 0,55).
