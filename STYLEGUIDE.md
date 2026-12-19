# Styleguide

Alla filer skrivs i filformatet Markdown. Det finns olika varianter av Markdown men vi försöker hålla oss till CommonMark, Github Flavored Markdown och Obsidian Markdown.
Om det är en funktion som bara funkar i Obsidian, kan det vara bra att det fortfarande är möjligt att ta del av informationen i andra editorer.

Detta för att det är ett rent, öppet textformat med extrafunktioner som kan utnyttjas av olika program. Om ett program skulle sluta fungera är det enkelt att flytta över till ett annat.

[Commonmark](https://commonmark.org/) är en standard som många texteditorer stöder. Då mycket av den kod som delas finns på Github så har många editorer stöd för [GFM (Github Flavored Markdown)](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

[Obsidians version av Markdown](https://obsidian.md/help/syntax) bygger vidare på GFM och har fler funktioner än vad GFM och Commonmark har.

## Filstruktur

### Filnamn

Användning av förkortningar och unika namn

#### Unika namn

För att `wikilinks` ska fungera så bra som möjligt är det viktigt att en fil inte har samma namn som en fil i en annan mapp. Exempel: `om/abc.md` `källor/abc.md`. Detta kan enklast lösas genom att filnamnet innehåller en del av mappnamnet och separera med bindesstreck `-` `om/abc-om.md`

Undantaget är `index.md`, som finns i flera mappar (se [Mappar](#mappar)). Den länkas aldrig till med wikilänk, så namnet behöver inte vara unikt.

#### Förkortningar

Långa namn kan ofta ha en förkortning. För att man i filnamnet ska kunna läsa både förkortningen och namnet är det bra att förkortingen står först och namnet inom parentes `KORT (Fullständigt namn)`
Senare kan Obsidians [aliasfunktion](https://obsidian.md/help/aliases) användas för att kunna länka till filen antingen genom förkortningen eller det fullständiga namnet.

### Mappar

Varje fil ska ligga i en mapp. Om en fil kan tillhöra flera mappar, låt den vara i den mapp där den passar bäst eller ändra innehållet så att filen kan delas i två.

| Mapp | Innehåll | `kategorier` |
|---|---|---|
| `personer` | Personer som förekommer i källorna | `person` |
| `föreningar` | Lokala medlemsföreningar i Unga Forskare. `start`/`end` gäller föreningens egen start och slut, när de är kända; åren då den antogs i och avregistrerades ur förbundet står i `registreringar`/`avregistreringar` | `förening` |
| `distrikt` | Förbundets regionala distrikt. `landsdelar` anger Norrland, Svealand eller Götaland | `distrikt` |
| `verksamheter` | Verksamhet som förbundet självt har drivit: arrangemang, läger, verksamhetsgrupper, Riksstämman, Förbundsstyrelsen. `verksamhetstyper` anger arrangemang, fond, material, organ, projekt, stämma, utmärkelse eller verksamhetsgrupp | `verksamheter` |
| `organisationer` | Organisationer utanför förbundet: stiftelser, företag, myndigheter, andra föreningar och förbund | `extern` |
| `skolor` | Skolor och högskolor | `skolor` |
| `platser` | Platser, uppdelade i undermapparna `länder`, `landskap` och `orter` | `land`, `landskap`, `ort` |
| `källor` | En not per historisk källa, som övriga noter hänvisar till | `källa` |
| `dokument` | Källdokument avskrivna i sin helhet, en mapp per riksstämma (`RS ÅÅÅÅ`) | Se mallarna i `obsidian-mallar` |
| `om` | Sidor om förbundet som helhet och om wikin | `om` |
| `förtroendeposter` | En not per post och stämma med dem som valdes: `FS ÅÅÅÅ`, `Valberedningen ÅÅÅÅ` och `Revisorer ÅÅÅÅ`. Fyllnadsval hamnar i stämmans not, ett extra årsmöte får en egen not | `förtroendepost` |
| `baser` | [Obsidian Bases](https://obsidian.md/help/bases) (`.base`) som samlar noternas egenskaper i tabeller. Quartz visar dem som egna sidor | – |

För distrikt och verksamheter anger `nämns_först` och `nämns_sist` första och sista året de nämns i dokumenten och källorna. Egenskaperna sätts bara när `start` respektive `end` saknas, och tidslinjerna i `om/` börjar och slutar då vid de åren.

#### Mappens startsida

Varje mapp har en `index.md` med en kort beskrivning av vad mappen innehåller, skriven för den som läser wikin. [Quartz](https://quartz.jzhao.xyz/) visar den överst på mappens sida, ovanför listan med noter. Rubriken sätts med `title` i frontmatter. Konventioner för hur noterna skrivs hör hemma i den här filen, inte i `index.md`.

### Mallar

För att göra det enkelt som möjligt att skapa liknande filer flera gånger går det att använda sig av mappen `obsidian-mallar`

## Länkar

Obsidian har stöd för både wikilänkar och markdownlänkar medans GFM bara har stöd för markdownlänkar.

* Använd relativa markdownlänkar i brödtext

```markdown
Se [Tekniska Museet](../organisationer/Tekniska%20Museet.md)
```

* Använd wikilänkar i Frontmatter, även när noten finns. [Obsidian Bases](https://obsidian.md/help/bases) och Quartz läser bara wikilänkar i egenskaper. Länka till notens filnamn och skriv källans namn efter `|` om det skiljer sig, till exempel `"[[Paula Langöe|Paula Langöe Eliasson]]"`

```yaml
källor:
  - "[[Verksamhetsberättelse 1997]]"
```

* Använd wikilänkar för sidor som ännu inte har skapats, men skulle kunna skapas.

```markdown
Wikilänk till [[finns ej]]
```

## Callouts

I dagsläget har Github bara stöd för fem (`NOTE`, `TIP`, `IMPORTANT`, `WARNING` och `CAUTION`) olika typer men i Obsidian går det att skapa egna.
Ref:

* [Github Alerts](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#alerts)
* [Obsidian Callouts](https://obsidian.md/help/callouts)

En kompromiss är att använda Github Alerts och sen skriva typen i fetstil (eller liknande). Om wikin senare skulle publiceras på en hemsida skulle det vara möjligt att dra nytta av typen skriven i fetstil genom att skriva ett skript med hjälp av [remark](https://remark.js.org/)

```markdown
>[!NOTE]
>
>**BESLUT**
>
>Riksstämman beslutar att ...
```

>[!NOTE]
>
>**BESLUT**
>
>Riksstämman beslutar att ...

### Obsidian callouts

 Inte bara att man kan ha egna typer. Obsidian har även stöd för expanderbara och minimerbara block (genom att använda `+` och `-` ). Men detta fungerar inte på Github och alerten visas istället som ett vanligt block. Undvik att använda dessa.

```markdown
>[!NOTE]+
> Är expanderad från början, men inte längre en alert på Github
```

>[!NOTE]+
> Är expanderad från början, men inte längre en alert på Github

```markdown
>[!NOTE]-
> Är minimerad från början, men inte längre en alert på Github
```

>[!NOTE]-
> Är minimerad från början, men inte längre en alert på Github

## Diagram

Ref: [Github](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams), [Obsidian](https://obsidian.md/help/advanced-syntax#Diagram)
För att göra det enkelt att uppdatera ett diagram, använd gärna [Mermaid](https://mermaid.ai/open-source/) som både fungerar på Github och i Obsidian.

## Frontmatter

Frontmatter gör det möjligt för filer att innehålla metadata.

### Properties

Properties kan återanvändas i alla filer och sparas i [.obsidian/types.json](.obsidian/types.json)
Ref: [Obsidian](https://obsidian.md/help/properties)
Skriv gärna egenskaper (`properties`) i frontmatter som med namnet i plural och använd typen `multitext` istället för `text` även när det bara finns ett värde just nu, till exempel:

```yaml
---
personer:
  - [[Namn Namnsson]]
kategorier:
  - läger
  - 1997
---
```

Fördelen med detta är att man i efterhand enkelt kan lägga till fler värden
utan att behöva ändra typen på egenskapen (från text till lista). Det gör det också möjligt att söka och filtrera på egenskapen konsekvent i hela projektet,
oavsett om ett dokument har ett eller flera värden.

### Dokumentstatus

Varje rad i ett protokolls bilagelista har en egen not i stämmans mapp under `dokument/`. Noten har egenskapen `bilagenummer` (en lista, eftersom en not kan innehålla flera bilagor, till exempel en motion och motionssvaret) och `dokumentstatus` med ett av värdena:

| Status | Betyder |
|---|---|
| `helt ifylld` | Hela texten är inskriven |
| `delvis ifylld` | En del av texten är inskriven |
| `granskad` | Texten är inskriven och jämförd mot källan |
| `återges i protokollet` | Innehållet står i protokollet och behöver ingen egen text, till exempel en dagordning som står överst i protokollet |
| `inte överförd` | Bilagan finns i källan men är inte inskriven i wikin |
| `saknas i källan` | Bilagan finns inte i det material wikin bygger på |
| `utelämnad` | Bilagan förs inte in i wikin, till exempel ekonomiska handlingar (budgetar, resultat- och balansräkningar, årsbokslut, revisionsberättelser) och kandidaturer |
| `okänd` | Det är inte känt om bilagan finns i källan |

Röstlängden förs in för att visa vilka föreningar som hade ombud på stämman. Närvarolistan får status `utelämnad` och förs inte in. Saknas röstlängden, men närvarolistan visar vilken förening deltagarna var ombud för, blir närvarolistan med bara ombuden en not `Röstlängd - RS ÅÅÅÅ`. En kommentar i noten säger att den bygger på närvarolistan och motsvarar röstlängden så långt det går (till exempel RS 1984 och RS 2002). Närvarolistan från ÅS 1977, den första stämman, förs in som den är, eftersom deltagarna företrädde organisationer snarare än föreningar.

Röstlängden får egenskapen `föreningar` med de föreningar som hade ombud, och visas i vyn "Ombud på stämmorna" i [Föreningar](baser/Föreningar.base).

Varför en bilaga har en viss status står i protokollets avsnitt "Bilagor till protokollet". Ändra statusen när texten förs in eller granskas. Vyerna "Bilagor" och "Bilagor per status" i [Stämmor](baser/Stämmor.base) visar noterna per stämma och per status.

## Källor

Om möjligt länka gärna till källor, detta för att man ska kunna gå tillbaka och verifiera, ändra eller lägga till information. Lägg källan som en egen not under
`källor/` och länka till den från de sidor som bygger på den, i stället för att upprepa hänvisningen.

## Automatiska verktyg (valfritt)

För att snygga till texten automatiskt och upptäcka eventuella felaktigheter finns linters och textformaterare.

* [mise](https://mise.jdx.dev) (en place) är ett verktyg för att kunna installera olika versioner av samma program på samma maskin.

* [hk](https://hk.jdx.dev) är framtaget av samma utvecklare och är ett verktyg för att automatiskt validera text innan commit eller push.

* [rumdl](https://rumdl.dev/) används för att linta och formattera Markdownfiler. Går att installera direkt genom mise och har inbyggt stöd i hk.

### Installationsinstruktioner

>[!WARNING]
> Det är viktigt att kunna förstå vad man gör när man håller på att konfigurera saker på sin maskin. Generellt tips är att inte följa instruktioner om du inte förstår vad som händer.

>[!NOTE]
> Om man vill installera så lite som möjligt på Windows går det att hämta hem via `winget` som är förinstallerat.

1. [Installera mise](https://mise.jdx.dev/installing-mise.html#installing-mise). Det finns för Windows, Mac, och Linux.
2. Öppna en terminal i samma mapp som projektet
   1. Läs först filen `mise.toml` förstå vad den gör.
      1. Installerar hk och rumdl
      2. Konfigurerar git hooks för projektet med hk.
   2. Kör `mise trust` om du litar på vad som står i filen
   3. Kör sedan `mise install` så kommer alla verktyg som behövs installeras och konfigureras
3. Vid en commit eller push kommer hk att köra rumdl för att validera filerna som har ändrats.
