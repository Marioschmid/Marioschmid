# Hardware-Spezifikation – Home Assistant / Proxmox

## 1. Gerät

| Merkmal | Spezifikation |
|---|---|
| Hersteller | Lenovo |
| Modell | ThinkCentre M910q Tiny |
| Geräteklasse | Mini-PC / Tiny Desktop |
| Formfaktor | Ultra Small Form Factor (1 Liter) |
| Produktionsgeneration | 2017–2018 |
| Zustand | Generalüberholt (Premium-Qualität) |

## 2. Prozessor

| Merkmal | Spezifikation |
|---|---|
| Hersteller | Intel |
| Prozessor | Core i7-7700T |
| Generation | 7. Generation (Kaby Lake) |
| Architektur | x86-64 |
| Kerne | 4 |
| Threads | 8 |
| Basistakt | 2,90 GHz |
| Maximale Turbo-Frequenz | 3,80 GHz |
| Cache | 8 MB |
| TDP | 35 W |
| Virtualisierung | Intel VT-x / VT-d |

## 3. Arbeitsspeicher

| Merkmal | Spezifikation |
|---|---|
| Installierter RAM | 16 GB |
| Speichertyp | DDR4 SO-DIMM |
| Speichertakt | Bis 2400 MHz |
| Speichersteckplätze | 2 |
| Maximale Kapazität | 32 GB |
| Speichertechnik | Dual Channel möglich |

## 4. Massenspeicher

| Merkmal | Spezifikation |
|---|---|
| Installierter Speicher | 256 GB SSD |
| Erweiterung | 2,5-Zoll-SATA-Laufwerk möglich |
| M.2-Steckplatz | Vorhanden |
| M.2-Schnittstelle | PCIe 3.0 x4 / NVMe möglich |

Der konkrete Typ der installierten SSD (SATA oder NVMe) ist noch zu überprüfen.

## 5. Grafik

| Merkmal | Spezifikation |
|---|---|
| Grafikprozessor | Intel HD Graphics 630 |
| Typ | Integrierte Grafik |
| Grafikspeicher | Shared Memory |
| DirectX | 12 |

## 6. Netzwerk und Kommunikation

| Merkmal | Spezifikation |
|---|---|
| Ethernet | 1 Gbit/s (RJ45) |
| WLAN | Nicht vorhanden |
| Bluetooth | Nicht bestätigt |

## 7. Anschlüsse

### Vorderseite

| Anzahl | Anschluss |
|---:|---|
| 2 | USB 3.1 Gen 1 |
| 1 | Mikrofonanschluss (3,5 mm) |
| 1 | Kopfhörer-/Mikrofon-Kombianschluss |

### Rückseite

| Anzahl | Anschluss |
|---:|---|
| 4 | USB 3.1 Gen 1 |
| 2 | DisplayPort |
| 1 | USB-C |
| 1 | RJ45 Ethernet |

## 8. Stromversorgung

| Merkmal | Spezifikation |
|---|---|
| Netzteil | Extern |
| Nennleistung | 65 W |
| Energieeffizienz | 88 % |

## 9. Abmessungen und Gewicht

| Merkmal | Spezifikation |
|---|---|
| Breite | 179 mm |
| Tiefe | 183 mm |
| Höhe | 34,5 mm |
| Gewicht | Ca. 1,32 kg |

## 10. Betriebssystem und Garantie

| Merkmal | Spezifikation |
|---|---|
| Installiertes Betriebssystem | Windows 11 Professional 64-Bit |
| Windows-Lizenz | Windows 10 Professional |
| Händlergarantie | 12 Monate |
| Herstellergarantie | Abgelaufen |

## 11. Geplanter Einsatzzweck

Der Rechner wird als Basis für eine Home-Automatisierungsplattform eingesetzt.

**Geplante Software:**

- Proxmox VE als Virtualisierungsplattform
- Home Assistant OS als virtuelle Maschine
- Weitere Dienste bei Bedarf als zusätzliche virtuelle Maschinen oder Container

### Bewertung der Hardware für diesen Einsatzzweck

| Anforderung | Bewertung |
|---|---|
| 64-Bit-Prozessor | Erfüllt |
| Hardware-Virtualisierung | Erfüllt |
| Mindestens 16 GB RAM | Erfüllt |
| RAM-Erweiterbarkeit | Erfüllt, bis 32 GB |
| Mindestens 500 GB Speicher | Nicht erfüllt |
| Austauschbare SSD | Erfüllt |
| Gigabit-Ethernet | Erfüllt |
| Mindestens 3 USB-Anschlüsse | Erfüllt |
| Kompakte Bauform | Erfüllt |

**Gesamtbeurteilung:** Der Lenovo ThinkCentre M910q Tiny bietet eine gute Hardwarebasis für Proxmox und Home Assistant. Die 4 Kerne und 8 Threads ermöglichen den parallelen Betrieb mehrerer Dienste. Der Arbeitsspeicher kann bei Bedarf auf 32 GB erweitert werden. Der Speicherplatz von 256 GB ist die wesentliche Einschränkung und kann durch eine grössere SSD erweitert werden.

## 12. Noch zu überprüfende Angaben

- Exakter Hersteller und Typ der installierten SSD
- SATA- oder NVMe-Anbindung der SSD
- Tatsächliche RAM-Bestückung (1 × 16 GB oder 2 × 8 GB)
- BIOS-Version und aktivierte Virtualisierungsfunktionen
- Tatsächlicher Stromverbrauch im Leerlauf
- Vorhandensein und Funktion von Intel VT-x und VT-d
