# ⚡ powerHELPER
**a little Home Assistant integration for power flows**

[![HACS Badge](https://img.shields.io/badge/HACS-default-41BDF5?style=flat-square&logo=homeassistantcommunitystore&logoColor=white)](https://hacs.xyz)
[![GitHub Release](https://img.shields.io/github/v/release/Dennis90BW/ha-power-helper?style=flat-square&logo=github)](https://github.com/Dennis90BW/ha-power-helper/releases)
[![GitHub License](https://img.shields.io/github/license/Dennis90BW/ha-power-helper?style=flat-square)](https://github.com/Dennis90BW/ha-power-helper?tab=MIT-1-ov-file)
[![Installs Badge](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fanalytics.home-assistant.io%2Fcustom_integrations.json&query=%24.power_helper.total&suffix=%20installs&style=flat-square&logo=home-assistant&logoColor=white&label=usage)](https://analytics.home-assistant.io/)
[![Code size](https://img.shields.io/github/languages/code-size/Dennis90BW/ha-power-helper?style=flat-square&logo=python&logoColor=white)](https://github.com/Dennis90BW/ha-power-helper)

🇩🇪 [Deutsch](README_de.md) | 🇺🇸 [English](README.md)

**powerHELPER** ist eine Custom Integration für **Home Assistant**, mit der elektrische Leistungsflüsse zwischen **PV-Anlage, Netz, Akku und Haus** automatisch aufgeschlüsselt werden.

Ideal für Nutzer von [Solar Forecast ML](https://github.com/Zara-Toorox/ha-solar-forecast-ml) und SFML-Stats. Danke @Zara-Toorox für diese tollen Integrationen!

---

## ⚠️ Disclaimer
Dies ist mein erstes GitHub-Projekt und die Custom Integration wurde mithilfe von KI erstellt. Trotz sorgfältiger Umsetzung **können Fehler oder Ungenauigkeiten auftreten**. Feedback, [Issues](https://github.com/Dennis90BW/ha-power-helper/issues) und Verbesserungsvorschläge sind jederzeit willkommen!

---

## ✨ Features

- 🧩 Erstellt automatisch fehlende **kombinierte oder getrennte Leistungssensoren** für **Netz-** und **Akkuleistung**
- 🔌 Aufteilung von Leistungsflüssen (PV, Netz, Akku, Haus)
- 🔋 Akku-Leistung kann invertiert werden
- ➕ Mehrere PV-Anlagen und Akkus können hinzugefügt werden
- 📈 PV-Eigenverbrauch und Autarkiegrad als Kennzahlen (optional)
- 🗺️ Dashboard-Karte für die Leistungsflüsse in drei Darstellungen
- ⚙️ Einfache Einrichtung und Bearbeitung über die UI
- 📊 Leistungen in **Watt (W)**, Kennzahlen in **Prozent (%)**
- 🔄 Unterstützt Sensoren in **W** und **kW**
- 🌍 Mehrsprachig (DE / EN)

---

## 📦 Voraussetzungen

- Home Assistant **2025.12.x oder neuer**
- Vorhandene Leistungssensoren mit device_class "power":
  - Pflicht: Netz Leistung **oder** Netzbezug & Einspeisung
  - Optional: PV-Leistung
  - Optional: Akku Leistung **oder** Akku Laden & Entladen

---

## 🚀 Installation

### 🔹 Marketplace (empfohlen)

1. Auf den Button klicken oder **Einstellungen → Marketplace** (vor HA 2026.11: **HACS**) öffnen und nach **powerHELPER** suchen
2. Auf **Herunterladen** klicken
3. Home Assistant neu starten

[![powerHELPER im Marketplace öffnen](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=Dennis90BW&repository=ha-power-helper)

---

### 🔹 Manuelle Installation

1. Repository herunterladen
2. Ordner `power_helper` kopieren nach: `config/custom_components/`
3. Home Assistant neu starten

---

## ⚙️ Konfiguration

1. Auf den Button klicken oder **Einstellungen → Geräte & Dienste → Integration hinzufügen** öffnen und **powerHELPER** auswählen
2. Gerätenamen festlegen
3. Leistungssensoren auswählen

[![powerHELPER als Integration hinzufügen](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=power_helper)

---

## 🧠 Erzeugte Sensoren und Geräte

powerHELPER legt ein **Hauptgerät** an und darunter **je PV-Anlage und je Akku ein eigenes Gerät**.
Weitere PV-Anlagen und Akkus fügst du auf der Integrationsseite über **PV-Anlage hinzufügen** bzw. **Akku hinzufügen** hinzu; bearbeiten und löschen geht über das Menü der jeweiligen Anlage.

Die Entity-IDs entstehen aus Gerätename und Sensorname (z. B. `<gerät>` = `powerhelper`).

Sensoren, die nur einen deiner Quellsensoren wiederholen, werden als Diagnose-Sensoren angelegt und sind deaktiviert. Ebenfalls deaktiviert sind die invertierten Akku-Sensoren und die Kennzahlen. Bei Bedarf aktivierst du sie in den Entitäts-Einstellungen.

### ⚖️ Leistungsflüsse und Bilanz

powerHELPER bilanziert die Leistungen von PV, Netz, Akku und Haus und teilt sie auf die möglichen Leistungsflüsse auf. Für jeden Fluss im Bild gibt es einen eigenen Sensor; zwischen Netz und Akku sind beide Richtungen möglich.

<p align="center"><img src="docs/images/flows-de.png" alt="Mögliche Leistungsflüsse zwischen PV, Netz, Akku und Haus" width="560"></p>

**Bilanz:** Haus Leistung = PV Leistung + Netzbezug − Netzeinspeisung + Akku entladen − Akku laden

**Aufteilung:** PV versorgt zuerst das Haus, lädt danach die Akkus und speist den Rest ins Netz ein. Akkus mit Priorität (z. B. DC-gekoppelt) bekommen PV-Leistung schon vor dem Haus. Was PV und Akku nicht decken, kommt aus dem Netz.

### 🏠 Hauptgerät powerHELPER

#### 🔌 Netz
| Entität | Name |
|---|---|
| `sensor.<gerät>_netz_leistung` | Netz Leistung |
| `sensor.<gerät>_netzbezug` | Netzbezug |
| `sensor.<gerät>_netzeinspeisung` | Netzeinspeisung |

#### ☀️ PV – Summe aller PV-Anlagen
| Entität | Name |
|---|---|
| `sensor.<gerät>_pv_leistung` | PV Leistung |

#### 🔋 Akku – Summe aller Akkus
Mehrere Akkus werden zuerst miteinander verrechnet: Lädt ein Akku, während ein anderer entlädt, fließt diese Leistung nur zwischen den Akkus.

| Entität | Name |
|---|---|
| `sensor.<gerät>_akku_leistung` | Akku Leistung *positiv = Entladen* |
| `sensor.<gerät>_akku_leistung_invertiert` | Akku Leistung (invertiert) *positiv = Laden* |
| `sensor.<gerät>_akku_laden` | Akku laden |
| `sensor.<gerät>_akku_entladen` | Akku entladen |

#### 🔀 Leistungsflüsse
| Entität | Name |
|---|---|
| `sensor.<gerät>_pv_zu_haus` | PV zu Haus |
| `sensor.<gerät>_pv_zu_akku` | PV zu Akku |
| `sensor.<gerät>_pv_zu_netz` | PV zu Netz |
| `sensor.<gerät>_netz_zu_haus` | Netz zu Haus |
| `sensor.<gerät>_netz_zu_akku` | Netz zu Akku |
| `sensor.<gerät>_akku_zu_haus` | Akku zu Haus |
| `sensor.<gerät>_akku_zu_netz` | Akku zu Netz |

#### 🏠 Haus
| Entität | Name |
|---|---|
| `sensor.<gerät>_haus_leistung` | Haus Leistung |

#### 📊 Kennzahlen
| Entität | Name |
|---|---|
| `sensor.<gerät>_pv_eigenverbrauch` | PV-Eigenverbrauch |
| `sensor.<gerät>_autarkiegrad` | Autarkiegrad |

### ☀️ Verbundenes Gerät je PV-Anlage
| Entität | Name |
|---|---|
| `sensor.<pv-anlage>_leistung` | Leistung |

### 🔋 Verbundenes Gerät je Akku
| Entität | Name |
|---|---|
| `sensor.<akku>_leistung` | Leistung *positiv = Entladen* |
| `sensor.<akku>_leistung_invertiert` | Leistung (invertiert) *positiv = Laden* |
| `sensor.<akku>_laden` | Laden |
| `sensor.<akku>_entladen` | Entladen |

Alle Leistungssensoren liefern **Watt (W)**, die Kennzahlen **Prozent (%)**; alle sind Dashboard-fähig.

---

## 🗺️ Dashboard-Karte „powerHELPER Leistungsfluss“

powerHELPER bringt eine eigene Karte mit, die sich am Energie-Dashboard orientiert. Sie zeigt die aktuellen Leistungen von PV, Netz, Akku und Haus und **die Leistung jedes Flusses direkt an der Linie**.

| Klassisch | Rund | Dreieck |
|:---:|:---:|:---:|
| ![Klassisch](docs/images/card-classic-de.gif) | ![Rund](docs/images/card-round-de.gif) | ![Dreieck](docs/images/card-triangle-de.gif) |

**Hinzufügen:** Dashboard bearbeiten → **Karte hinzufügen** → **powerHELPER Leistungsfluss** → Gerät auswählen.

| Option | Beschreibung |
|---|---|
| Gerät | Hauptgerät von powerHELPER |
| Titel | Überschrift, beim Hinzufügen mit dem Gerätenamen vorausgefüllt |
| Darstellung | **Klassisch**, **Rund** oder **Dreieck** |
| Akku-Ladestand | zeigt den Ladestand über dem Akku-Icon (optional) |
| 0 W an Linien anzeigen | zeigt „0 W“ auch an Linien ohne Leistungsfluss (Standard: aus) |
| 0 W in Kreisen anzeigen | zeigt bei Netz und Akku auch Zeilen mit 0 W (Standard: an) |
| Eigenverbrauch und Autarkiegrad anzeigen | zwei Ringe oben rechts: außen grün der **PV-Eigenverbrauch**, innen gelb der **Autarkiegrad** (Standard: aus) |
| Bezeichnungen | eigene Namen für PV, Netz, Akku, Haus, Eigenverbrauch und Autarkiegrad; *leer* = Standardname, `-` = ausblenden |
| Linien anklickbar | ein Klick auf eine Linie öffnet den zugehörigen Fluss-Sensor (Standard: an) |
| Link zum Energie-Dashboard | Link „Energie-Dashboard aufrufen“ in der Fußzeile (Standard: an) |
| Link zum powerHELPER | Link „powerHELPER aufrufen“ zur Integrationsseite (Standard: aus) |

```yaml
type: custom:power-helper-card
device_id: <id des powerHELPER-Geräts>
layout: classic # classic | round | triangle
battery_soc_entity: sensor.akku_ladestand # optional
show_zero_flows: false
show_zero_node_values: true
show_ratios: false
clickable_lines: true
link_energy_dashboard: true
link_power_helper: false
name_pv: Balkonkraftwerk
name_autarky: "-" # "-" blendet einen Namen aus
```

Ein Klick auf einen Kreis öffnet den zugehörigen Sensor, ein Klick auf eine Linie den Sensor des Leistungsflusses. Ein Klick auf einen Ring öffnet den Kennzahl-Sensor – ist er deaktiviert, kannst du ihn dort als Administrator direkt aktivieren.

---

## ❓ FAQ

### Benötige ich AC oder DC Sensoren?

Im Allgemeinen sollten alle Sensoren für diese Bilanz AC-Leistungen sein, da diese die tatsächlichen Leistungsflüsse im Stromkreis darstellen.

DC-Sensoren, wie sie beispielsweise von Wechselrichtern direkt aus der PV-Anlage oder bestimmten Akkuspeichern kommen, können ebenfalls genutzt werden. In diesem Fall spiegeln sich die DC/AC-Wandlungsverluste einfach in der **Haus Leistung** wider, wodurch der Gesamtverbrauch des Hauses entsprechend steigt, ähnlich wie bei anderen elektrischen Verbrauchern.

---

## 🧪 Status

Version: **2.1.1**

Getestet mit PV + Akku Systemen

---

## 📄 Lizenz

MIT License

Copyright (c) 2026 Dennis

---