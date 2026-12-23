
# Features
- 6x IN-8 + 2/4x NE-2
- GPS disciplined, temperature compensated crystal oscillator
- Input voltage variation robust
- Automatisk lysstyrkedæmpning
- Individual per-lamp soft blanking.
- Temperature sensor
- Show temperature / date when ???
- Komponenter skal virke ved 85C (varm dag &leq;40C+4W*10K/W=80C)
- Backup-batteri, skal holde oscillator og tæller kørende i 1 måned??


# Strømforsyning
Lysnetspænding i EU kan lovligt variere mellem 207Vac til 253Vac, som giver halveret DC på 146-182Vdc. Uret skal kunne klare begge dele.
Nixie uret skal bruge to spændinger for at fungere: 5Vdc til microcontroller og logiske kredse, samt 180Vdc til at trække nixierørene. 
Hvert rør kan tåle op til 3.5mA, så med 6 rør skal strømforsyningen levere 21mA + lidt til de 4 små nixie prikker, så i alt maks. 30mA v. 180Vdc. 
Det er nok ikke nødvendigt med PFC ved 30mA, men det kunne måske være sjovt at lave hvis der er plads til det. 
Evt. kan strøforsyningen blive lavet på et separat print, som kan placeres under nixie-printet, så burde der være masser af plads. 
Skal den kunne skifte mellem 230Vac og 120Vac, og skal den gøre det automatisk?



### Specifikationer
- Fra IN-8 datablad:
    - Ignition voltage: &leq; 170V
    - Indication current: &leq; 2.5mA
    - Turn-off voltage: ??
- NE-2 lampe:
    - &lt;1mA
- Justerbar ~180Vdc, 25mA
- Current limiting, [foldback](https://www.eeeguide.com/foldback-current-limiting-circuit/)
- DIP switch med to kontakter til spændingsindstilling. Vout=150V+DIP*10V &rarr; 150, 160, 170, eller 180.

På R12-150B er spændingsstyring, som justerer mellem min-max for 0-4V. 
Faktisk interval=[92-200], interval som skal bruges [150-180].
Dvs. den skal justere mellem 53.7% og 81.5% af vejen mellem Vmin og Vmax, altså [2.15V,3.26V] på Vadj.
Det giver [43.0%, 50.4%, 57.8%, 65.2%] af 5V.

Konfigurationer: 
1. Brug forsyningens interne 1k&ohm; og dipswitch til spændingsdeling &rarr; alle spændinger vil ikke kunne ligge nøjagtig hvor de skal, da der ikke kan være uniform afstand mellem niveauer **god hvis nivear er *tætte nok***
1. Samme som over men mindre modstande til dipswitch + forstærker &rarr; stadig diskrepans, men den kan blive arbitrært lille ved højt gain / bruger en opamp **3 er bedre**
1. Constant current pump + dipswitchmodstand / bruger en opamp og en transistor **ret god**
1. Feedback kredsløb direkte fra HV udgang som er koblet tilbage til Vadj &rarr; kan få *nøjagtig* de rigtige spændinger / bruger også en opamp + måske stabilitetsproblemer?? **risikabel**

### 1. 
Der er tre modstande, R1||LS, R2||MS, og R3 som er i serie med begge. 
R3 er givet, da den i serie alene skal give Vmin.
R1+R2 er også givet da den sammen med R3 skal give Vmax.
Det efterlader én frihedsgrad, R1, som så bestemmer R2 (eller omvendt).
Alternativt, kald frihedsgraden for x=R2-R1.
Større x giver større afstand mellem V1 og V2.
Løsninger: enten sæt R1 så V1=160V, og løs for R2; sæt R2 så V2=170V og løs for R1; eller optimér x så RMS afvigelse af V1 og V2 minimeres.

R3/(1k&ohm;+R3) = 43.0% &rarr; R3 = 754&ohm;

- V1=160: (R3+R1)/(R3+R1+1k&ohm;) = 50.4% &rarr; 
- (R3+R1+R2)/(R3+R1+R2+1k&ohm;) = 65.2% &rarr; 



### Der findes mange forskellige måder at opnå disse to spændinger:
- 12/24Vdc indgang &rarr; DC-DC til 5V + boost converter til 180Vdc
    - [Recom R12-150B](https://www.tme.eu/dk/en/details/r12-150b/dc-dc-converters/recom/)
- USB PD indgang 12V / 20V &rarr; DC-DC til 5V + boost converter til 180Vdc
    - [Adafruit HUSB238](https://www.adafruit.com/product/5807)
- 230Vac indgang &rarr; diodebro som giver 325Vdc, med den rigtige modstand før 
nixierørene kan denne spænding bruges direkte; 5V AC-DC
    - Rimelig ueffektivt og ikke så sejt, men meget nemt
    - Nixiestrøm afhængig af netspænding
- 230Vac &rarr; styret thyristorbro som giver 180Vdc direkte; 5V AC-DC
    - Thyristorbroer er som regel store, ved ikke om man kan få en i DIP
- 230Vac &rarr; styret MOSFET ensretter som giver 180Vdc direkte; 5V AC-DC
    - Mere effektiv end thyristorbro
    - Skal bruge to MOSFETS hver vej for at kunne blokere = 8 MOSFETS
    - Kan evt. også laves som halvbølgeensretter, da den ikke skal levere ret meget strøm
- ~~230Vac &rarr; halveringstransformer 230V&rarr;115Vac &rarr; ensretter (styret/ikke styret); & 5V AC-DC~~
    - ~~Ret nemt, få komponenter, ret effektivt, galvanisk adskillelse~~
    - ~~Giver 160Vdc v. 230Vac, hvilket er fint, men hvis nettet går ned til 207Vdc så har vi kun 146Vdc hvilket ikke helt er nok~~
- 230Vac &rarr; 2/3-transformer = 195/217/239Vdc (min, nom, max)
    - enten direkte til nixierør, kunne sikkert fungere
        - Her vil varmetab være i modstande og måske IC, bedre at have det centreret i en NPN med varmeplade
    - eller transistor med varmetab
        - skal smide mellem 15-59V
        - ved 20mA &rarr; 0.3W-1.2W
        - TO-92: [PHE13003A](https://mou.sr/43Gdbwc) 60K/W, nogle af dem måske op til 2W??
        - TO-252 [MJD340](https://mou.sr/4o38ar5): 8.3K/W op til 15W
        - TO-220 [BUL741](https://mou.sr/3Q8gnh7): 2K/W op til 60W
        - TO-3 [MJ15024](https://mou.sr/4uGqn01): 0.7K/W op til 250W
    - eller buck-converter?
- 230Vac + ensretter &rarr; reguleret flyback converter med 2 udgange!!
    - Ret sej løsning, galvanisk adskillelse, høj virkningsgrad, ikke nemt.
- 5V / 12V &rarr; flyback converter
    - [Lillebitte transformer](https://www.lcsc.com/product-detail/C415291.html?s_z=n_q_c415291&globalKeyword=c415291)

Skal power supply være på et separat print? Ja

### Varmeplader
- Fischer Eletronik SK 13
    - 17 K/W
    - Lille U-formet, mindste heatsink som kan bruges
    - Højde: 13mm
- Mindste PCB mount
    - [link](https://www.digikey.com/en/products/detail/boyd-laconia-llc/581002B02500G/1216391)
    - 17.4 K/W
    - Højde: 25.4mm
- Fischer Elektronik SK 64
    - 2.7 K/W
    - Fås i [sort](https://www.digikey.com/en/products/detail/fischer-elektronik/SK-64-37-5-SA-1-x-M3-TO-220/25827581) eller [natural](https://www.digikey.com/en/products/detail/fischer-elektronik/SK-64-37-5-ME-1-x-M3-TO-220/25828864)
    - Højde: 25mm
- [SK 65](https://fischerelektronik.de/web_fischer/en/heatsinks/A01/Standard%20extruded%20heatsinks/$catalogue/fischerData/PR/SK65_/search.xhtml) Til SOT-32 transistor, lidt lavere end SK 64
- [U-formet](https://fischerelektronik.de/web_fischer/en/heatsinks/A07/U-Extruded%20heatsinks/$catalogue/fischerData/PR/ICK35_SA_/search.xhtml), lidt større end den jeg har, 15K/W
- ~~[SK 36](https://fischerelektronik.de/web_fischer/en/heatsinks/A01/Standard%20extruded%20heatsinks/$catalogue/fischerData/PR/SK36_/search.xhtml) Sej en til TO-3~~
- [SK 31](https://fischerelektronik.de/web_fischer/en/heatsinks/A01/Standard%20extruded%20heatsinks/$catalogue/fischerData/PR/SK31_/search.xhtml) Til TO-3, kun 12mm høj
- [SK 145](https://www.fischerelektronik.de/web_fischer/en_GB/heatsinks/A01/Standard%20extruded%20heatsinks/$catalogue/fischerData/PR/SK145_/search.xhtml)
- SK 59
- SK 09
- Adam tech
    - HSK-53-01 Højde: 18.5mm
    - HSK-55-01 Højde: 18.5mm
- [680-5A](https://mou.sr/4eQcQgR)
    - 12.7mm højde
    - 46x46mm footprint


### Komponenter
- AC Sikring + sikringsholder
    - 100mA glassikring?
- Transformer:
    - [Hammond 229A230](https://www.digikey.com/en/products/detail/hammond-manufacturing/229A230/454947) Unhoused
        - Height: 21.6mm
    - [Bel Signal IF-6-230](https://mou.sr/49APmcG) Red housing
        - Height: 22.6mm
    - [Bel Signal 230-25-LPI](https://mou.sr/4x3g8o8) Black housing
        - Height: 22.7mm
    - [Bel Signal LP-230-25](https://mou.sr/4uTkMDK) Unhoused
        - Height: 21.6mm
- 5V supply:
    - [Mean Well IRM-01-5](https://mou.sr/4u9H5E1)
    - [PBO-3E/F](https://www.belfuse.com/products/power-supplies/ac-dc-converters)
    - [PSK-5E](https://www.belfuse.com/products/power-supplies/ac-dc-converters/psk-5e-series)
    - [TRACO Power TMPS 05-105](https://mou.sr/49ALLeS) 1x1"
    - [Mornsun LS05-23B05DR3](https://www.mornsun-power.com/html/pdf/LS05-23B05DR3.html) Very small
- Ensretter IC
    - sdf

# Microcontroller

## Krav
- 2/3 timer/counters, en/to normale (afhængig af clock layout), en med input capture
- Extern oscillator
- 20MHz
- 12x GPIO (8 til rør, 3 til multiplexing, 1 til kommaer)
- 2x I2C/SPI/UART (til temperaturføler + GPS)
- PWM- eller analogudgang til lysdæmpning?
- Software clock source switching or 20MHz at 1.8V

## Candidates
- ATmega328P
    - No live clock source switching
- ATmega1284P
    - No live clock source switching
    - Big DIP package
- megaAVR 0 series: 
    - Only [ATmega4809](https://mou.sr/4aIu5yk) available as DIP-40
- AVR DA
    - [AVR32DA28](https://mou.sr/4bh1ksJ), [AVR64DA28](https://mou.sr/4vTyoQ1), [AVR128DA28](https://mou.sr/4vSp2nj)
    - Run-time clock switching, also 24MHz at 1.8V
    - Internal 24MHz oscillator


# GNSS modul
Different types of GNSS modules exist, some have IMUs and can do dead-reckoning when GNSS signal is lost. 
Some are single band, others are multi band and can keep a fix on multiple different frequencies at once, to increase accuracy and likelyhood of enough visible satellites, and decrease time-to-fix. 
Assisted GNSS is when the module acquires ephemeris data about satellites from a source such as cell towers, making time-to-fix much faster.
As we are building a clock, positioning accuracy, dead-reckoning and IMU are completely irrelavant, and as the clock will not have a sim-card, so is A-GNSS. 
There is however one feature which is exceedingly useful: single satellite time-fix.
Normally, a GNSS module requires view of four satellites to maintain a position-and-time fix, but since the clock is stationary, you can trust that the position does not change.
Therefore, when the position is known, only a single satellite is technically required to maintain the time-only. 
There are only a few module available with this functionality, such as the uBlox units ending in -T of -F, and most are a little pricey.
You can sometimes be lucky to find an NEO/LEA-M8T on ebay at a highly advantageous price though. 
This seems the only reasonable way to get a GNSS module with single-satellite timing without paying €200+.


- Position modules
    - [Teseo LIV3F](https://dk.farnell.com/stmicroelectronics/teseo-liv3f/rf-receiver-1-57542ghz-40-to-85deg/dp/2980958)
    - u-Blox NEO-6M V2 (den som sidder på alle de billige boards)
- Timing modules
    - uBlox NEO-F10T (very good but very expensive)
    - uBlox M8T (single-satellite reception, 250kr on ebay)

## Antenne
GNSS bruger forskellige frekvenser på tværs af kontinenter, men også indenfor samme. Spænder mellem ca. 1175MHz til 1575MHz. L1 vs L5 multiband?

- PCB ceramic patch antenna
    - Skal bruge stort ground plane (70x70mm helst)
- Micro strip antenna (rigtig PCB antenne)?
- Aktiv vs passiv?
- Linear vs RHCP. GPS is RHCP
- [GPS antanna design guide](https://pcbsync.com/gps-antenna-pcb/)
- Qaudrifilar hex antenna
- Chip antenne
    - Linear polarization, so -3dB by default
    - Very small, omnidirectional, no ground plane necessary, highly convenient and cheap too
    - [RUN mXTEND NN02-224](https://www.digikey.com/en/products/detail/ignion/NN02-224/10108242)
    - [TRIO mXTEND NN03-310](https://www.digikey.com/en/products/detail/ignion/NN03-310/10108235) &larr; they say it works well inside even metal enclosures?? impressive

# Offline timekeeping
Forskellige niveauer af præcision: MCUens interne RC oscillator, normal kvartskrystal, temperaturkonpenseret krystaloscillator (TCXO), ovnkontrolleret krystaloscillator (OCXO). Desuden kan en oscillator *disciplineres* mht. et præcist eksternt signal, f.eks. GPS for en stor forbedring i stabilitet.

Stratum 3??

Full size/half size = de normale ovalformede man kender. Full size er den høje, half size er samme footprint men lavere.
De store firkantede hedder enten DIP14 (20.3x13.2mm) eller DIP8 (13.2x13.2mm). 

Output types: sine, clipped sine, CMOS/HCMOS/LVCMOS

ATtiny2313 man tage 0-16MHz som ekstern clock (tabel 9 i datablad). Ekstern clock på XTAL1

- OCXO
    - [CTS 139VGEVS10M000](https://mou.sr/4afKvxZ)
    - [Connor-Winfield OH20TSE-010.0M](https://www.digikey.dk/en/products/detail/connor-winfield/OH20TSE-010-0M/22111524)
    - [IQD Micro Crystal OCXOV‑AV5‑10.000](https://dk.rs-online.com/web/p/ocxo-oscillatorer/0566009) SMD
    - Bruger en lille "ovn" til at opvarme krystallen og holde dens temperatur stabil
- TCXO
    - Typisk tilgændelige i 280ppb, hvilket er super
    - De har god temperaturstabilitet, men ikke nødvedigvis god *aging*
    - MEMS vs quartz. MEMS har bedre aging, bedre temperaturforudsigelighed, bedre dynamisk stabilitet (når temp. ændrer sig), lavere fejlrater. De er dog dyrere, har mere fasestøj, og bruger mere strøm.
    - [SiTime MEMS](https://www.sitime.com/products/ultrastable-mhz-super-tcxos/super-tcxos/sit5356)
    - [ECS ECS-TXO53-S3](https://mou.sr/4wcsA3K)


Vi vil gerne under 1s afvigelse over et år uden GPS, dette kræver &lt;31ppb afvigelse. Fordi afvigelse altid er opgivet over hele oscillatorens temperaturspænd, vil den virkelige nøjagtighed være en del bedre. Vi går efter &lt;50ppb efter disciplinering. Ved at antage at disciplinering giver 10x forbedring &rarr; 500ppb.

XO specifikationskrav: &pm;0.5ppm or better, 10-16MHz, quartz/mems, DIP14 package, 70&deg;C

# Lysstyrkedæmpning
Lysstyrken fra rørene skal kunne dæmpes af MCUen, for at tilpasse til lysniveau i værelset.
Rørenes lysstyrke er strømstyret, så der skal være justerbar strømbegrænser i serie med rørene.
Hver lampe skal have sin egen uafhængige strømbegrænser, både for at sikre jævn lysstyrke ved variationer i rørimpedans mellem lamper og mellem cifre, men mere vigtigt som overstrømsbeskyttelse i tilfælde af at et rør fejler eller bliver afmonteret.

SN74141 skal være ved GND niveau, derfor må strømbegrænser placeres før denne, og altså med collector ved ca. 60V når røret er slukket og &lt;2.5V når det er tændt. Du skal også bruge 10x så mange ved at sætte dem mellem rør og IC &rarr; de skal være før røret!

1:6 high-side current mirror med PNP transistorer, hvor hvert rør får en transistor.
Emitter degeneration
Til at generere referencestrøm bruges en low-side opamp drevet NPN transistor. 
Mellem NPN og PNP sættes en modstand så ingen behøver kunne klare høje spændinger.


# ~~Reserveforsyning~~ Første version har ingen reserveforsyning
## Standby strømforbrug
- Oscillator
    - SiTime rækker ca. 50mA - aaaaalt for meget
    - ECS trækker 8mA @ 3V, også alt for meget
- MCU
    -  Trækker <1uA @ 1.8V ved korrekt brug af strømsparefunktioner.
- GNSS
    - NEO-M8T Standby power = 15uA @ 1.8V
- LDO eller buck
    - [MCP1700](https://mou.sr/4wEtxCd): Vmin=2.3V, Iq=1.6uA (TO-92)
    - [TPS7A02](https://mou.sr/3RoL02q): Vmin=1.5V, Iq=25nA, Faktisk dropout ved uA=50-100mV (SOT-23-5)

Der skal bruges en backup-krystal, som bruger mindre strøm

For at MCUen bruger mindst muligt strøm skal den køres ved 1.8V, men ved denne spænding kan den kun køre op til 4MHz. 

Options: 
- Kør MCU ved 5V 20MHz, også under reserveforsyning
    - 2 20MHz oscillatorer, en ultra strabil og en strømsparende. Strømsparende driver altid clocken og en timer, stabil driver en anden timer. Skift mellem timere ved strømafbrydelse.
    - Skal forsynes med 5V &rarr; enten meget lavt headroom for LDO, ellers kræver det buck-boostconverter.
- Kør MCU ved 1.8V 4MHz, også under normal drift.
    - En stabil 20MHz oscillator og en strømsparende 4MHz. 20MHz driver en timer, 4MHz driver altid clocken+en timer. Skift til 4MHz timer ved strømafbrydelse.
    - Hvis 4MHz er nok til det den skal udregne fungerer det fint.
- Find en MCU som kan tage to clock inputs, og skifte mellem dem i software.
    - Ingen classic AVR kan, skal bruge 
- Extern clock multiplexer
- Brug AVR Dx, de kan køre 20MHz ved 1.8V!?

To ting kan ødelægge livstiden af en supercap: spænding samt temperatur. Hvis begge disse er lave er der måske håb for at den holder længe nok. Spænding har en langt stærkere effekt end temperature. 0.2V lavere spænding vil fordoble levetiden, mens 10C mindre gør det samme [Supercap lifetime explained PDF].

Med switchmode vil den ligge under 30C næsten altid &rarr; 40C under 70C &rarr; 10^4 forbedring i levetid.

# Udførsel, første version
### Isenkram
Bruger en ny urkasse som er 3D printet da der ikke er plads i den oprindelige. 
6 IN-8 rør, 2x2 NE-2 lamper.

### Printkort
Uret består af tre printkort, hver med deres funktion: driverprint, styreprint, og forsyningsprint. Dette gør prototypen mere modulær og dermed nemmere at fejlsøge og videreudvikle. Det gør også vedligeholdelse og reparation lettere i tilfælde af fejl, da kun det fejlramte print behøves skiftes.

Øverst er driverprintet, som får strøm fra forsyningsprintet og signal fra styreprintet, og trækker nixierørne.
Styreprintet er hvor tidtagning foregår og hvor styresignaler bliver genereret.
Forsyningsprintet indeholder strømindgang, HV boost converter, samt lineære regulatorer til 5V og 1V8.


### Strømforsyningsprint
Forsynet med 12V USB PD gennem Adafruit breakout board, derefter HV boost-converter samt to små lineære regulatorer, 5V og 1V8 til logik. 
Strømforsyning er placeret på separat print som hænger under styreprint med ??mm standoffs, og bruger disse til forbindelse.
Ingen nødstrømsforsyning.
Keramiske kondensator til spændingsudjævning, ingen elektrolytter. 
Boost converterens udgangsspænding kan justeres, og denne skal kunne indstilles på printet med en DIP switch (2 bit, fire niveauer). Højere spænding kan hjælpe med at tænde hurtigere i mørke.

Boost converter er Recom R12-150B. USB indgang er breakout board fra Adafruit.

### Styreprint
Styreprintet består af en mikrocontroller, en TCXO, en GNSS antenne, GNSS modul

AVRxxDA28 mikrocontroller v. konstant 24MHz 1V8. Den kører efter intern, unøjagtig oscillator. Den nøjagtige, eksterne oscillator bliver brugt til at trigger en timer på MCUen.
Hvilken oscillator?

TCXOen er hvad styrer tidstagning direkte - GNSS bliver brugt udelukkende til at disciplinere TCXOen, og til at hente lokation og tidspunkt.

Tidszone kan ikke sættes, den kører efter CET/CEST. Automatisk tidszoneskift kan tilføjes senere i software.

### Driverprint
Al styrelogik isoleret fra HS-elektronik ved optokoblere.
Nixierør bliver trukket af IC SN74141.




### Radio
Chip antenna booster, sandsynligvis Ignion RUN mXTEND NN02-224. Den burde være den bedste blandt Ignions portefølje til GNSS-only.
GNNS modul er uBlox M8T.
Derudover skal der være LNA og SAW filter for at give den absolut bedst mulige følsomhed, da det er kritisk indendørs. Evt. kan de to kombineres i en enhed.
PCB skal have så stort ground plane som muligt. Antennen vil gerne placeres i ground plane's længderetning, og gerne i hjørnet (kilde?).

### Lysstyrkeregulering
Hvert nixierør har sin egen strømbegrænsende transistor som styres som strømspejl af en og samme hovedtransistor. Brug BJT til strømspejler, da diskrete FETs har enorm variation i Vt. Brug også emitter degeneration til at modvirke strømfejl.
Strømmen gennem denne er fast og indstillet med en modstandskreds.


Denne styres af mikrocontroller med PWM gennem optokobler og LPF. 
Et analogt (feedback)kredsløb på HS siden sørger for at strømmen gennem rørene matcher duty-cycle.


### Diverse sensorer
Lyssensor. Temperaturføler indenfor og udenfor.


# Komponenter, generel
- Lamper
    - 6x IN-8
    - 2/4x NE-2
- Forsyningsprint
    - Sikring
        - 100mA
    - Transformer
    - Ensretter
    - Lyt
    - Zenerdiode(r)
        - hvis 180V så 5W
    - Effekttransistor
    - OCP transistor
    - Modstande
    - AC-DC forsyning
- Styreprint
    - Microcontroller (ATtiny2313?)
    - Shift register x4
    - Quad optokobler f.eks. LTV-845M x4
    - SN74141 x4
    - MPSA42 NPN transistor
    - 6x Anodemodstande til nixierør 1/2W
    - 2x Anodemodstande til NE2 lamper 1/4W
    - Højnøjagtig oscillator
    - Laveffektoscillator til backup??
    - GPS chip
    - GPS antennestik
    - Backup batteri/supercap

# Urkasse
### Varmeafgivelse
- Original laserskåret lagkagekasse
    - Test 1: P=4W, UT=22C, IT=67C &rarr; +45C v. 4W = 11.25 K/W
    - Test 2: P=3W, UT=22C, IT=58C &rarr; +36C v. 3W = 12    K/W
    - Test 3: P=2W, UT=22C, IT=49C &rarr; +26C v. 2W = 13.5  K/W
    - Test 4: P=1W, UT=22C, IT=38C &rarr; +16C v. 1W = 16    K/W
    
SMD keramiske kondensatorer 2.2uF 450V [her](https://mou.sr/4eBqHqi)

# Indkøbsliste
- MCU
- Nøjagtig oscillator [ECS ECS-TXO53-S3](https://mou.sr/4wcsA3K)
- Strømsparende oscillator
- Supercap
- LDO
- Antenna