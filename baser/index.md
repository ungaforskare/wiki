---
title: Baser
---

Tabeller som samlar uppgifter ur wikins noter, till exempel alla stämmor med medlemsavgift och förbundsstyrelsens storlek år för år. Uppgifterna hämtas ur notenas egenskaper, och varje uppgift går att följa tillbaka till sin källa.

Förklaringar till baserna och vyerna står här och inte i basfilerna, eftersom Obsidian tar bort kommentarer när en bas sparas.

Några vyer är gjorda för att bäddas in i en not och visar då det som hör till just den noten. I vyn är `this` den not som vyn är inbäddad i. Öppnar man basen direkt är `this` basfilen, och då visar vyn allt, utan att filtrera.

Quartz kan inte läsa namn med å, ä eller ö i filter och formler. Därför skrivs en sådan egenskap i ett uttryck som `note["ämnen"]` i stället för `ämnen`, och formlerna har engelska namn (`formula.from_date`), eftersom formeln själv visar vad den räknar ut. Egenskaperna behåller sina svenska namn, och kolumnens rubrik sätts med `displayName`. I `order`, `sort` och `groupBy` går å, ä och ö bra.

## Föreningar

[Föreningar](Föreningar.base): föreningar som antogs och avregistrerades och som hade ombud på stämmorna, år för år. Vyerna utgår från listnoterna i `dokument/` (antagna och avregistrerade föreningar, föreningsförteckningar och röstlängder) och deras egenskap `föreningar`.

### Ombud på stämmorna

Röstlängderna, med antalet ombud (`antal_ombud`, raderna i röstlängden) och de föreningar som hade ombud. RS 2013 saknar antal, eftersom underlaget bara innehåller röstkort 45–70. Där röstlängden saknas men närvarolistan visar ombuden bygger röstlängdsnoten på närvarolistan, se [styleguiden](../STYLEGUIDE.md#dokumentstatus).

### Föreningens historik

Bäddas in i varje föreningsnot under `## Historik` med `![[Föreningar.base#Föreningens historik]]`, och visar de listor där föreningen står.

## Förtroendeposter

[Förtroendeposter](Förtroendeposter.base): förbundsstyrelser, valberedningar och revisorer år för år.

### Personens uppdrag

Bäddas in i varje personnot under `## Uppdrag` med `![[Förtroendeposter.base#Personens uppdrag]]`, och visar personens förtroendeposter.

## Motioner och propositioner

[Motioner och propositioner](Motioner%20och%20propositioner.base): alla motioner och propositioner som stämmorna behandlade, med utfall.

## Omnämnanden

[Omnämnanden](Omnämnanden.base): i vilka dokument en organisation eller en person förekommer, år för år.

### Organisationens historik

Bäddas in i varje organisationsnot under `## Historik` med `![[Omnämnanden.base#Organisationens historik]]`, och visar dokumenten som länkar till organisationen.

### Personens dokument

Bäddas in i varje personnot under `## Dokument` med `![[Omnämnanden.base#Personens dokument]]`. Vyn visar dokumenten som länkar till personen, och kolumnen "Roll" visar om personen står i dokumentets egenskaper som till exempel mötesordförande, justerare eller motionär.

## Perioder

[Perioder](Perioder.base): när verksamheter, distrikt och föreningar var aktiva, och föreningarna per distrikt, per ämne, per typ och per avregistreringsskäl.

### Aktiva ett visst år och Föreningar i förbundet ett visst år

Visar vilka som var aktiva år 1995, och vilka föreningar som var med i förbundet det året (ur registreringar och avregistreringar). Byt årtalet i vyns filter för att se ett annat år.

### Distriktets föreningar, Skolans föreningar och Verksamhetens föreningar

Bäddas in under `## Föreningar` i distriktsnoterna, skolnoterna och verksamhetsnoterna, till exempel med `![[Perioder.base#Distriktets föreningar]]`, och visar föreningarna som hör till noten.

### Saknar källa

Arbetslista: föreningar, distrikt och verksamheter som har `start` eller `end` men inga `källor`. Ofta står källan i notens kommentar om perioden, och då räcker det att föra in den i `källor`.

### Tidslinje distrikt och Tidslinje verksamheter

Underlaget för tidslinjerna i [Distrikt](../om/Distrikt.md) och [Verksamhetsgrupper](../om/Verksamhetsgrupper.md). Vyerna är inbäddade under graferna. Kolumnen "Rad i tidslinjen" visar varje stapel som den ska stå i gantt-diagrammet, och grupperna (landsdel och typ av verksamhet) motsvarar diagrammets sektioner.

- Stapeln börjar vid `start` och slutar vid `end`. Saknas de används `nämns_först` och `nämns_sist`, och ett frågetecken före eller efter namnet visar att början eller slutet är okänt.
- En pil betyder att verksamheten pågår: den har inget `end` och nämns år 2025 eller senare. Byt 2025 i formeln `gantt` när en ny stämma förs in.
- Etiketten är notens namn utan förklaringen inom parentes och utan det som står efter ett tankstreck, till exempel UFS och Projekt TEND.
- Förbundsstyrelsen och valberedningen (`verksamhetstyper: organ`) är inte med i vyn.

## Stämmor

[Stämmor](Stämmor.base): alla årsstämmor och riksstämmor med nyckeltal, verksamhetsåren med antal medlemmar och föreningar, och vilka dokument vi har från varje stämma.

### Stämmor i orten

Bäddas in i ortnoterna under `## Stämmor` med `![[Stämmor.base#Stämmor i orten]]`, och visar stämmorna vars protokoll har orten i `orter`.

### Hedersmedlemmar

De som utsågs till hedersmedlemmar, stämma för stämma (`hedersmedlemmar` på protokollet). Vyn är inbäddad i noten [Hedersmedlemmar](../verksamheter/Hedersmedlemmar.md), och en hedersmedlem får rollen "hedersmedlem" i vyn Personens dokument.

### Stadgarnas historik

Propositioner, motioner och andra förslag om stadgarna, med utfall och de paragrafer som ändrades (`stadgeparagrafer`). Paragrafnumren gäller stadgan som den såg ut det året och kan ha bytt nummer vid de nya stadgarna 1985 och 2004 och vid revisionerna 2011 och 2017. "hela stadgan" betyder en ny stadga eller en ändring genom hela stadgan, och "okänt" att förslaget inte finns i wikin. Ändringar av syftet (§ 1.2) och namnet krävde beslut på två stämmor i rad och står därför två gånger: 2011 och 2012, 2016 och 2017.

### Stämmornas dokument

Kolumnen "I bilagelistan" visar vilka typer av dokument som står i protokollets bilagelista (egenskapen `bilagetyper`), "Har" vilka typer det finns noter för i stämmans mapp i `dokument/` (`dokumenttyper`) och "Saknar" skillnaden. Ekonomiska handlingar räknas inte, eftersom de inte förs in i wikin.

### Stämmor med och utan verksamhetsberättelse

Byt "verksamhetsberättelse" i vyns filter mot en annan typ, till exempel "röstlängd" eller "motion".

### Bilagor och Bilagor per status

Varje rad i protokollens bilagelistor har en egen not med bilagenummer och dokumentstatus, till exempel "inte överförd" eller "saknas i källan". Statusarna förklaras i [styleguiden](../STYLEGUIDE.md#dokumentstatus). Vyerna visar noterna per stämma och per status.

### Att göra

Arbetslista: bilagor som finns i källan men inte är inskrivna i wikin (`inte överförd`) eller bara delvis inskrivna (`delvis ifylld`), och bilagor där det inte är känt om de finns i det inskannade materialet (`okänd`), grupperade per stämma. De okända behöver kontrolleras mot källan och får sedan status `inte överförd` eller `saknas i källan`. Kolumnen Typ visar bilagans kategorier utom stämman. Se [Dokumentstatus](../STYLEGUIDE.md#dokumentstatus) i styleguiden.

### Sökes

Arbetslista: bilagor som står i protokollets bilagelista men inte finns i det inskannade materialet (`saknas i källan`), grupperade per stämma. De behöver letas upp, till exempel i arkiv, hos tidigare förtroendevalda eller på gamla webbplatser. Hittas en bilaga ändras statusen till `inte överförd`, och då hamnar den i Att göra.

![[Stämmor.base]]
