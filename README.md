# tank sim
Here i made a simulator setup  for tanks 
<img width="1146" height="608" alt="image" src="https://github.com/user-attachments/assets/168cb541-7f88-4729-9450-27153276cd03" />
You heve two handles one to control each axis of the tank turret.
You also have two pedals to control the tracks with one pedal = one track sadly no reverse gear.

The encoders are screwed in with 6x m3 16mm screws to the platform and than follow the assembly in the CAD file.
You can attach the platforms to your table with the four m27 printed screws.


It utilises a custom PCB made in Kicad to connect the pedal buttons and encoders to the soldered on esp 32,
to then be sent to your computer through USB C.

here are the pcb editor pictures :

<img width="801" height="472" alt="image" src="https://github.com/user-attachments/assets/0753fff1-6c75-4936-84dd-a0972973d078" />

<img width="945" height="704" alt="Screenshot 2026-12-28 154708" src="https://github.com/user-attachments/assets/8e6bf517-7fa5-4b46-8a04-4ace88b9d30e" />
<img width="996" height="684" alt="Screenshot 2026-12-28 154730" src="https://github.com/user-attachments/assets/173c8f63-dea8-466f-9828-e0e893e2405a" />

Printability:

the whole sim set can be printed on just 6 256mmx 256mm 3d printer plates as shown below :

<img width="1390" height="738" alt="image" src="https://github.com/user-attachments/assets/17b1c3f4-d249-4b9b-9fc2-e972cf13d041" />


Here is the BOM 
## Bill of Materials (BOM)

| Qty | Component | Verified Part / Spec | Verified Unit Price (TTC) | Verified Subtotal (TTC) | Verified Source / Buy Link |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **1** | **3D Printed Housing** | PLA — 1,086.73 g total (1,055.49 g model + 31.24 g support; 6 plates, 1d 5h 8m) + ~30 cm (~0.9 g) 1.75 mm filament for pedal hinge pins | ~€15.18 / kg | **~€16.50** | [Bambu Lab EU Store](https://eu.store.bambulab.com/products/pla-basic-filament) |
| **5** | **Custom Main Hub PCB** | PCB fabrication (2-day build) | ~€0.75 *($0.80)* | **~€3.75** *($4.00)* | [JLCPCB](https://jlcpcb.com/) |
| **5** | **Main Hub PCBA (Assembled)** | Standard PCBA (`ESP32-S3-WROOM-1-N8`, `USBLC6-2SC6`, `AP2112K-3.3`, USB-C, JST-XH, passives) | ~€16.84 *($17.96)* | **~€84.19** *($89.81)* | [JLCPCB](https://jlcpcb.com/) |
| **2** | **Optical Encoders** | `LPD3806-600BM` (5 V, NPN open-collector, 600 PPR, 6 mm shaft) | €22.39 | **€44.78** | [LaskaKit EU](https://www.laskakit.cz/en/la131174/) / [AliExpress FR](https://fr.aliexpress.com/item/1005003483893498.html) |
| **2** | **Pedal Push Buttons** | `KW11-3Z` lever microswitches / momentary pushbuttons (5-pack) | €3.18 *(pack of 5)* | **€3.18** | [AliExpress FR](https://fr.aliexpress.com/item/1005004786446965.html) |
| **2** | **Return Springs** | Compression springs (`STANDERS Ø10 × 70 mm`, 4-pack) | €4.59 *(4-pack)* | **€4.59** | [Leroy Merlin FR](https://www.leroymerlin.fr/produits/quincaillerie/corniere-tube-tole-et-profile/accessoires-de-mecanique/ressort/ressorts-de-compression-p.html) |
| **16** | **M3 × 16 mm Screws** | Socket head cap screws / BTR CHC DIN 912 A2 (2× 10-packs) | ~€3.50 *(10-pack)* | **~€7.00** | [Leroy Merlin FR](https://www.leroymerlin.fr/produits/vis-a-metaux-tete-cylindrique-six-pans-creux-m3-x-16mm-x-10pcs-vm-chc-btr-acier-inoxydable-a2-usage-exterieur-interieur-norme-din912-85563055.html) |
| | | | **Estimated Total (5 PCBs):** | **~€163.99** | *(~€93.64 per single unit build; excl. shipping)* |[cite: 2, 4]


Some ai was used for the decidal of parts and components for the pcb but none was used for the modelling .
