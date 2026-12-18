# My-Zard — Custom Kayak NFC Business Card PCB

A custom NFC business card PCB designed in KiCad When tapped against an NFC-enabled smartphone, the card harvests energy from the phone's RF field to light up an LED and open my personal portfolio website—while also having a backup QR code and custom silkscreen artwork on the back (super formal stuff bec am formal :))))) for now)

## Design Choices
- **Custom Silkscreen Art & Personal Identity:** Features a custom kayak paddler vector silhouette(from my photo btw :)), gaming/music/athletics icons, personal quote, and a scannable QR code on the back and also it has rounded-rectangle card outline so its pretty cool not gonna lie.
- 
- **Two-Layer Antenna Layout:** Placed the chip, capacitor, resistor and LED inside one corner of the PCB coil antenna so i can put some words and i just put it there bec i didnt understand pcbs at first but its pretty neat and i like wiring a lil too much :D oh and used vias its a cool trick

## Screenshots

### 3D PCB View (Front & Back)
![3D Front View](<img width="1266" height="712" alt="front" src="https://github.com/user-attachments/assets/064b4606-aff9-46a9-9766-d4992bd7327f" />
)
![3D Back View](<img width="1266" height="712" alt="Back" src="https://github.com/user-attachments/assets/f7e61c76-80d1-4990-816d-59cedb07a769" />
)

### PCB Layout & Schematic
![PCB Layout](<img width="534" height="381" alt="image" src="https://github.com/user-attachments/assets/3f6d2c71-55fc-402d-b619-d9f73db73073" />
)
![Schematic]()

## Bill of Materials (BOM) & JLCPCB Cost (copied it from there)

| Designator | Component | Value / Part | Footprint | JLCPCB Part # | Qty | Unit/Ext Price (USD) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **U1** | NXP NFC Tag IC | `NT3H2111W0FHKH` | `XQFN-8 (1.6x1.6mm)` | `C710403` | 2 | $1.1002 |
| **D1** | SMD LED (Yellow) | `KT-0805Y` | `0805` | `C2296` | 2 | $0.0296 |
| **R1** | Thick Film Resistor | `47 Ω` | `0603` | `C23182` | 2 | $0.0030 |
| **C1** | MLCC Capacitor | `220 nF` | `0603` | `C21120` | 2 | $0.0156 |
| **AE1** | PCB Coil Antenna | `25x48mm` | Custom Footprint | — | 1 | Included in PCB |

### Estimated JLCPCB Manufacturing Total (5 PCBs + 2 Economic PCBA)
- **PCB Fabrication (5 boards, 2-layer, Green, HASL):** `$2.00`
- **Economic PCBA (2 assembled boards, Setup + Stencil + Components + Extended Fee):** `$14.08`
- **Total JLCPCB Quote (before shipping):** **`$16.08 USD`**

i really wanted red :(
