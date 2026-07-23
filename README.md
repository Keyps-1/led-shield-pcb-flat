# LED Shield PCB

Custom PCB shield design featuring high-power LED driver circuitry with a TPS562200-based buck converter power stage (12V → 5V).

**Course project — Amasya University** (Microcontroller Systems / Hardware Design course)
**Tool:** Altium Designer

## Overview

- **Schematic capture** — full circuit design (`.SchDoc`)
- **Custom libraries** — project-specific schematic symbols and PCB footprints (`.SchLib`, `.PcbLib`)
- **PCB layout** — physical board design and routing (`.PcbDoc`)
- **Bill of Materials** — component list (`.BomDoc`)
- **Power stage** — 12V→5V buck converter (TI TPS562200) driving high-power LEDs (Cree XLamp series)

## Repository Structure

```
LED_Shield_PCB_v11.PrjPcb         # Altium project file
LED_Shield_PCB_v11.SchDoc         # Schematic
LED_Shield_PCB_v11.SchLib         # Custom schematic library
LED_Shield_PCB_v11.PcbDoc         # PCB layout
LED_Shield_PCB_v11.PcbLib         # Custom PCB footprint library
LED_Shield_PCB_v111.PcbLib        # Additional footprint library
LED_Shield_PCB_v11.BomDoc         # Bill of materials
LED_Shield_PCB_v11.PrjPcbStructure
```

## Reference Components

- Buck converter IC: [Texas Instruments TPS562200](https://www.ti.com/product/TPS562200)
- High-power LEDs: [Cree XLamp series](https://www.led-genius.de/documente/xlamp-mkr.pdf)

## Skills Demonstrated

- Schematic capture and circuit design
- Power electronics: buck converter design for LED driving
- Custom footprint/library creation in Altium
- PCB layout and routing
- Bill of Materials generation
