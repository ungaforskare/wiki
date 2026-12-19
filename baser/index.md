---
title: Baser
---

Tabeller som samlar uppgifter ur wikins noter, till exempel alla stämmor med medlemsavgift och förbundsstyrelsens storlek år för år. Uppgifterna hämtas ur notenas egenskaper, och varje uppgift går att följa tillbaka till sin källa.

- [Föreningar](Föreningar.base): föreningar som antogs och avregistrerades och som hade ombud på stämmorna, år för år, och vyn "Föreningens historik", som är inbäddad i varje föreningsnot
- [Förtroendeposter](Förtroendeposter.base): förbundsstyrelser, valberedningar och revisorer år för år, och vyn "Personens uppdrag" att bädda in i en personnot med `![[Förtroendeposter.base#Personens uppdrag]]`
- [Motioner och propositioner](Motioner%20och%20propositioner.base): alla motioner och propositioner som stämmorna behandlade, med utfall
- [Perioder](Perioder.base): när verksamheter, distrikt och föreningar var aktiva, och vilka som var aktiva ett visst år, vilka föreningar som var med i förbundet ett visst år (ur registreringar och avregistreringar), föreningarna per distrikt, per ämne, per typ och per avregistreringsskäl och vyn "Distriktets föreningar" att bädda in i en distriktsnot med `![[Perioder.base#Distriktets föreningar]]`, "Skolans föreningar" för skolnoterna och "Verksamhetens föreningar" för verksamhetsnoterna
- [Stämmor](Stämmor.base): alla årsstämmor och riksstämmor, med nyckeltal och vilka typer av dokument som står i varje stämmas bilagelista, vilka vi har och vilka som saknas, och verksamhetsåren med antal medlemmar och föreningar

Några vyer är gjorda för att bäddas in i en not och visar då det som hör till just den noten: "Föreningens historik", "Personens uppdrag", "Distriktets föreningar", "Skolans föreningar" och "Verksamhetens föreningar". Öppnar man basen direkt visar de i stället allt, utan att filtrera.

I vyn "Stämmornas dokument" visar kolumnen "I bilagelistan" vilka typer av dokument som står i protokollets bilagelista, "Har" vilka av dem det finns noter för i wikin, och "Saknar" skillnaden. Vyerna "Stämmor med verksamhetsberättelse" och "Stämmor utan verksamhetsberättelse" går att ändra till en annan typ, till exempel "röstlängd" eller "motion".

Varje rad i protokollens bilagelistor har en egen not med bilagenummer och dokumentstatus: helt ifylld, delvis ifylld, granskad, återges i protokollet, inte överförd (bilagan finns i källan men inte i wikin), saknas i källan, utelämnad (förs inte in i wikin, till exempel ekonomiska handlingar och kandidaturer) eller okänd (det är inte känt om bilagan finns i källan). Vyerna "Bilagor" och "Bilagor per status" visar dem per stämma och per status.

![[Stämmor.base]]
