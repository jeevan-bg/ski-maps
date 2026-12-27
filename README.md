# Ski maps

Map files for an iPhone app that shows ski slopes, how steep they are, lifts, hotels and restaurants, and plans days on skis.

- Every resort is one file, `<name>.mbtiles`, under [Releases](../../releases): a drawn background in the MBTiles format, with the slopes, lifts and streets in a table called `files`.
- `catalog.json` lists all of them with their size, date and SHA-256.

Not an official map of any resort. Signs and ski patrol always come first.

## Sources and licences

- Slopes, lifts, hotels, restaurants and streets: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The database made from it is offered under the same licence.
- Heights: © BEV (Bundesamt für Eich- und Vermessungswesen), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Slope angles are calculated from them.
- Heights beyond the Austrian border: Bayerische Vermessungsverwaltung, [www.geodaten.bayern.de](https://www.geodaten.bayern.de), CC BY 4.0; © swisstopo; and Copernicus DEM, © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018, provided under COPERNICUS by the European Union and ESA, all rights reserved.
- Names and numbers of lifts and slopes in most resorts were checked against [LiftRadar](https://liftradar.eu), CC BY 4.0.
