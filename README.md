# tank sim
Here i made a simulator setup  for tanks 
<img width="1146" height="608" alt="image" src="https://github.com/user-attachments/assets/168cb541-7f88-4729-9450-27153276cd03" />
You heve two handles one to control each axis of the tank turret.
You also have two pedals to control the tracks with one pedal = one track sadly no reverse gear.

It utilises a custom PCB made in Kicad to connect the pedal buttons and encoders to the soldered on esp 32,
to then be sent to your computer through USB C.

here are the pcb editor pictures :

<img width="801" height="472" alt="image" src="https://github.com/user-attachments/assets/0753fff1-6c75-4936-84dd-a0972973d078" />

<img width="945" height="704" alt="Screenshot 2026-12-28 154708" src="https://github.com/user-attachments/assets/8e6bf517-7fa5-4b46-8a04-4ace88b9d30e" />
<img width="996" height="684" alt="Screenshot 2026-12-28 154730" src="https://github.com/user-attachments/assets/173c8f63-dea8-466f-9828-e0e893e2405a" />


Here is the BOM 

## Bill of Materials (BOM)

| Qty | Component | Verified Part / Spec | Verified Unit Price (TTC) | Verified Subtotal (TTC) | Verified Source / Buy Link |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **1** | **3D Printed Housing** | PLA — 1,086.73 g total (1,055.49 g model + 31.24 g support; 6 plates, 1d 5h 8m) | 27.16 *(slicer)* | **27.16** *(slicer)* | [Bambu Lab EU Store](https://eu.store.bambulab.com/products/pla-basic-filament) |
| **1** | **MCU** | `ESP32-S3-WROOM-1-N8` (`ESP32-S3-WROOM-1`, LCSC `C2913198`) | TBD | **TBD** | [LCSC](https://www.lcsc.com/product-detail/C2913198.html) |
| **1** | **USB ESD Protection** | `USBLC6-2SC6` (`SOT-23-6`, LCSC `C7519`) | TBD | **TBD** | [LCSC FR](https://www.lcsc.com/fr/product-detail/Diodes-ESD_STMicroelectronics_USBLC6-2SC6_USBLC6-2SC6_C7519.html) |
| **1** | **3.3 V Regulator** | `AP2112K-3.3` (`SOT-23-5`, LCSC `C51118`) | TBD | **TBD** | [LCSC](https://www.lcsc.com/product-detail/C51118.html) |
| **1** | **USB-C Receptacle** | 16-pin (`USB_C_Receptacle_HRO_TYPE-C-31-M-12`, LCSC `C165948`) | TBD | **TBD** | [LCSC](https://www.lcsc.com/product-detail/C165948.html) |
| **2** | **Encoder Headers** | JST-XH 4-pin vertical (`JST_XH_B4B-XH-A_1x04_P2.50mm_Vertical`, LCSC `C144395`) | TBD | **TBD** | [LCSC](https://www.lcsc.com/product-detail/C144395.html) |
| **2** | **Pedal Headers** | JST-XH 2-pin vertical (`JST_XH_B2B-XH-A_1x02_P2.50mm_Vertical`, LCSC `C158012`) | TBD | **TBD** | [LCSC](https://www.lcsc.com/product-detail/C158012.html) |
| **2** | **Tactile Switches** | `BOOT` / `EN` (`SW_SPST_TL3342`, LCSC `C2886894` — verify match) | TBD | **TBD** | [JLCPCB](https://jlcpcb.com/) *(match `C2886894`)* |
| **2** | **Resistors (5.1 kΩ)** | 0603 `CC1`/`CC2` pull-downs (`R_0603_1608Metric`, LCSC `C23186`) | TBD | **TBD** | [LCSC](https://www.lcsc.com/product-detail/C23186.html) |
| **7** | **Resistors (10 kΩ)** | 0603 pull-ups (`R_0603_1608Metric`, LCSC `C25804`) | TBD | **TBD** | [JLCPCB](https://jlcpcb.com/) *(match `C25804`)* |
| **3** | **Capacitors (100 nF)** | 0603 decoupling/debounce (`C_0603_1608Metric`, LCSC `C14663`) | TBD | **TBD** | [JLCPCB](https://jlcpcb.com/) *(match `C14663`)* |
| **1** | **Capacitor (1 µF)** | 0603 `EN` reset (`C_0603_1608Metric`, LCSC `C15849`) | TBD | **TBD** | [LCSC](https://www.lcsc.com/product-detail/C15849.html) |
| **3** | **Capacitors (10 µF)** | 0805 regulator/bulk (`C_0805_2012Metric`, LCSC `C15850`) | TBD | **TBD** | [LCSC FR](https://www.lcsc.com/fr/product-detail/C15850.html) |
| **4** | **Mounting Holes** | M3 unpopulated drill holes (`MountingHole_3.2mm_M3`) | — | **—** | PCB Gerber / drill |
| **2** | **Optical Encoders** | `LPD3806-600BM` (5 V, NPN open-collector, 600 PPR, 6 mm shaft) | TBD | **TBD** | [AliExpress FR](https://fr.aliexpress.com/item/1005003483893498.html) |
| **2** | **Pedal Limit Switches** | `KW11-3Z` / `V-156` lever microswitches | TBD | **TBD** | [LCSC](https://www.lcsc.com/) *(search `KW11-3Z`)* |
| **4** | **Ball Bearings** | `608ZZ` (8 × 22 × 7 mm, 2 per handle shaft) | ~€1.73 ea | **~€6.92** | [123Roulement](https://www.123roulement.com/roulement-palier/roulement-bille/simple-rangee/608-zz) |
| **12** | **M3 × 16 mm Screws** | Socket head cap screws / BTR CHC (DIN 912, stainless A2) | TBD *(pack)* | **TBD** | [Leroy Merlin FR](https://www.leroymerlin.fr/produits/vis-a-metaux-tete-cylindrique-six-pans-creux-m3-x-16mm-x-10pcs-vm-chc-btr-acier-inoxydable-a2-usage-exterieur-interieur-norme-din912-85563055.html) *(10-pack; buy 2 packs)* |
| **2** | **Main Shafts** | 8 mm smooth steel rod or M8 bolts (cut to length) | TBD | **TBD** | [Leroy Merlin FR](https://www.leroymerlin.fr/) *(search `tige acier 8mm`)* |
| **2** | **Shaft Couplers** | Flexible aluminum coupler (8 mm to 6 mm) | TBD | **TBD** | [AliExpress FR](https://fr.aliexpress.com/) *(search `couplage 8mm 6mm`)* |
| **2** | **Pedal Hinges** | Small metal hinges or M5/M6 bolts + locknuts | TBD | **TBD** | [Leroy Merlin FR](https://www.leroymerlin.fr/) *(search `charniere`)* |
| **2** | **Return Springs** | Compression springs (~10–15 mm OD, 25–40 mm length) | TBD | **TBD** | [Leroy Merlin FR](https://www.leroymerlin.fr/) *(search `ressort compression`)* |
| **—** | **Fasteners & Wiring** | M3/M4 screws, brass heat-set inserts, 24–28 AWG wire, JST-XH crimps | TBD | **TBD** | [AliExpress FR](https://fr.aliexpress.com/) *(search `inserts M3 JST-XH`)* |
| | | | **Estimated Total (TTC):** | **27.16 + PCBA & HW** | *(Excl. shipping & PCBA quote)* |
