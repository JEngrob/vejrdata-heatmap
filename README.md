# Danmark temperatur-heatmap

Live heatmap over aktuel lufttemperatur ved danske vejrstationer, bygget på DMI's frie observationsdata.

**Se den live her: https://jengrob.github.io/vejrdata-heatmap/**

## Hvad viser den

- Et interpoleret heatmap over Danmark farvelagt efter temperatur (teal/grøn = koldt, gul/orange/rød = varmt)
- 56 landbaserede DMI-stationer (offshore-platforme som Gorm C, Harald B og Drogden Fyr er udeladt)
- Top 10 varmeste og top 10 koldeste stationer i et panel i øverste højre hjørne
- Mouseover på et punkt på kortet eller en linje i listen fremhæver det samme sted begge steder
- Tidspunkt for sidste observation samt en "live"-statusindikator

## Data

Data hentes direkte i browseren fra [DMI's Open Data API](https://opendatadocs.dmi.govcloud.dk/) (`dmigw.govcloud.dk/v2/metObs`), som er gratis og ikke kræver API-nøgle. Siden henter de seneste observationer ved indlæsning og opdaterer automatisk hvert 10. minut, svarende til DMI's observationsinterval.

## Teknologi

Ren HTML/JavaScript uden build-trin. Kortet tegnes med [D3.js](https://d3js.org/) og [TopoJSON](https://github.com/topojson/topojson), med Danmarks regionsgrænser fra [datamaps](https://github.com/markmarkoh/datamaps).

## Køre lokalt

Åbn `index.html` direkte i en browser — ingen server eller installation nødvendig.
