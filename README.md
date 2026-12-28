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
| **1** | **3D Printed Housing** | PLA — 1,086.73 g total (1,055.49 g model + 31.24 g support; 6 plates, 1d 5h 8m) | €27.16 *(slicer)* | **€27.16** *(slicer)* | [Bambu Lab EU Store](https://eu.store.bambulab.com/products/pla-basic-filament) |
| **1** | **MCU** | `ESP32-S3-WROOM-1-N8` (`ESP32-S3-WROOM-1`, LCSC `C2913198`) | ~€4.02 *($4.37)* | **~€4.02** | [LCSC](https://www.lcsc.com/product-detail/C2913198.html) / [JLCPCB](https://jlcpcb.com/partdetail/Espressif-ESP32_S3_WROOM_1/C2913198) |
| **1** | **USB ESD Protection** | `USBLC6-2SC6` (`SOT-23-6`, LCSC `C7519`) | ~€0.15 *($0.16)* | **~€0.15** | [LCSC FR](https://www.lcsc.com/fr/product-detail/Diodes-ESD_STMicroelectronics_USBLC6-2SC6_USBLC6-2SC6_C7519.html) / [JLCPCB](https://jlcpcb.com/partdetail/Stmicroelectronics-USBLC62SC6/C7519) |
| **1** | **3.3 V Regulator** | `AP2112K-3.3` (`SOT-23-5`, LCSC `C51118`) | ~€0.15 *($0.17)* | **~€0.15** | [LCSC](https://www.lcsc.com/product-detail/C51118.html) / [JLCPCB](https://jlcpcb.com/partdetail/DiodesIncorporated-AP2112K_33TRG1/C51118) |
| **1** | **USB-C Receptacle** | 16-pin (`USB_C_Receptacle_HRO_TYPE-C-31-M-12`, LCSC `C165948`) | ~€0.17 *($0.19)* | **~€0.17** | [LCSC](https://www.lcsc.com/product-detail/C165948.html) / [JLCPCB](https://jlcpcb.com/partdetail/Korean_HropartsElec-TYPE_C_31_M12/C165948) |
| **2** | **Encoder Headers** | JST-XH 4-pin vertical (`JST_XH_B4B-XH-A_1x04_P2.50mm_Vertical`, LCSC `C144395`) | ~€0.05 *($0.05)* | **~€0.10** | [LCSC](https://www.lcsc.com/product-detail/C144395.html) |
| **2** | **Pedal Headers** | JST-XH 2-pin vertical (`JST_XH_B2B-XH-A_1x02_P2.50mm_Vertical`, LCSC `C158012`) | ~€0.04 *($0.04)* | **~€0.08** | [LCSC](https://www.lcsc.com/product-detail/C158012.html) / [JLCPCB](https://jlcpcb.com/partdetail/B2B-XH-A(LF)(SN)/C158012) |
| **2** | **Tactile Switches** | `BOOT` / `EN` (`TL3342F260QG`, `SW_SPST_TL3342`, LCSC `C2886894`) | ~€0.79 *($0.86)* | **~€1.58** | [JLCPCB](https://jlcpcb.com/partdetail/ESwitch-TL3342F260QG/C2886894) |
| **2** | **Resistors (5.1 kΩ)** | 0603 `CC1`/`CC2` pull-downs (`R_0603_1608Metric`, LCSC `C23186`) | ~€0.01 *($0.001)* | **~€0.02** | [LCSC](https://www.lcsc.com/product-detail/C23186.html) |
| **7** | **Resistors (10 kΩ)** | 0603 pull-ups (`R_0603_1608Metric`, LCSC `C25804`) | ~€0.01 *($0.001)* | **~€0.07** | [JLCPCB](https://jlcpcb.com/) *(part `C25804`)* |
| **3** | **Capacitors (100 nF)** | 0603 decoupling/debounce (`C_0603_1608Metric`, LCSC `C14663`) | ~€0.01 *($0.002)* | **~€0.03** | [JLCPCB](https://jlcpcb.com/) *(part `C14663`)* |
| **1** | **Capacitor (1 µF)** | 0603 `EN` reset (`C_0603_1608Metric`, LCSC `C15849`) | ~€0.02 *($0.02)* | **~€0.02** | [LCSC](https://www.lcsc.com/product-detail/C15849.html) |
| **3** | **Capacitors (10 µF)** | 0805 regulator/bulk (`C_0805_2012Metric`, LCSC `C15850`) | ~€0.03 *($0.03)* | **~€0.09** | [LCSC FR](https://www.lcsc.com/fr/product-detail/C15850.html) |
| **4** | **Mounting Holes** | M3 unpopulated drill holes (`MountingHole_3.2mm_M3`) | €0.00 | **€0.00** | PCB Gerber / drill |
| **2** | **Optical Encoders** | `LPD3806-600BM` (5 V, NPN open-collector, 600 PPR, 6 mm shaft) | €22.39 | **€44.78** | [LaskaKit EU](https://www.laskakit.cz/en/la131174/) / [AliExpress FR](https://fr.aliexpress.com/item/1005003483893498.html) |
| **2** | **Pedal Limit Switches** | `KW11-3Z` lever microswitches (5-pack) | €3.18 *(pack of 5)* | **€3.18** | [AliExpress FR](https://fr.aliexpress.com/item/1005004786446965.html) |
| **4** | **Ball Bearings** | `608ZZ` (8 × 22 × 7 mm, 2 per handle shaft) | €1.73 | **€6.92** | [123Roulement](https://www.123roulement.com/roulement-palier/roulement-bille/simple-rangee/608-zz) |
| **12** | **M3 × 16 mm Screws** | Socket head cap screws / BTR CHC DIN 912 A2 (2× 10-packs) | ~€3.50 *(10-pack)* | **~€7.00** | [Leroy Merlin FR](https://www.leroymerlin.fr/produits/vis-a-metaux-tete-cylindrique-six-pans-creux-m3-x-16mm-x-10pcs-vm-chc-btr-acier-inoxydable-a2-usage-exterieur-interieur-norme-din912-85563055.html) |
| **2** | **Main Shafts** | 8 mm smooth steel round bar (`Rond plein acier étiré Ø8 mm × 0.5 m`, cut to length) | €2.96 *(0.5 m bar)* | **€2.96** | [Tecnomat / Leroy Merlin FR](https://www.leroymerlin.fr/produits/quincaillerie/cheville-vis-clou-et-boulon/tige-filetee/tige-acier-8mm-p.html) |
| **2** | **Shaft Couplers** | Flexible aluminum coupler (8 mm to 6 mm, 2-pack) | €15.87 *(2-pack)* | **€15.87** | [Cdiscount FR](https://www.cdiscount.com/juniors/r-rc+hpi.html) / [StepperOnline EU](https://www.omc-stepperonline.com/fr/5mm-8mm-accouplement-flexible-18x25mm-cnc-moteur-pas-a-pas-coupleur-d-arbre-st-fc04) |
| **2** | **Pedal Hinges** | Steel flat hinges (`Charnière plate acier 40 × 25 mm`) | €1.59 | **€3.18** | [Leroy Merlin FR](https://www.leroymerlin.fr/produits/quincaillerie/quincaillerie-du-meuble/charniere-fiche-et-paumelle/charniere-de-porte-charniere-de-meuble/charniere-acier-p.html) |
| **2** | **Return Springs** | Compression springs (`STANDERS Ø10 × 70 mm` or `Ø18 × 27 mm`, 4-pack) | €4.59 *(4-pack)* | **€4.59** | [Leroy Merlin FR](https://www.leroymerlin.fr/produits/quincaillerie/corniere-tube-tole-et-profile/accessoires-de-mecanique/ressort/ressorts-de-compression-p.html) |
| **1** | **Fasteners & Wiring Kit** | Brass heat-set inserts M3 assortment + 24–28 AWG silicone wire + JST-XH crimp kit | ~€17.99 | **~€17.99** | [Amazon / PicClick FR](https://picclick.fr/7X-Lot-de-50Pcs-Pince-de-Peinture-en-384967661229.html) |
| | | | **Estimated Total (TTC):** | **~€140.11** | *(Excl. JLCPCB PCB fab, assembly setup/extended feeder fees & shipping)* |
