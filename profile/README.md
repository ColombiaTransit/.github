# ColombiaTransit

**Open public transport data for Colombia.** We build, repair and validate [GTFS](https://gtfs.org/) feeds for Colombian cities and intercity services, and run a journey planner on top of them: **[colombiatransit.co](https://colombiatransit.co/)**

> **En español:** ColombiaTransit reúne datos abiertos del transporte público en Colombia. Creamos, corregimos y validamos feeds GTFS de ciudades y servicios intermunicipales. Es un proyecto independiente, no una fuente oficial. ¿Encontró un error o tiene datos de una ruta? Abra un *issue* en el repositorio de la ciudad; puede escribir en español.

This is an independent project, not affiliated with the transport operators or authorities. Many feeds contain estimated times or stops. Each repository documents its own sources and assumptions, so check those before you rely on a feed.

## Feeds

### Published cities

| City | Covers | Download |
|---|---|---|
| Barranquilla | [Transmetro](https://github.com/ColombiaTransit/gtfs-barranquilla) | [Releases](https://github.com/ColombiaTransit/gtfs-barranquilla/releases) |
| Bogotá | [Official city feed, with improved route shapes](https://github.com/ColombiaTransit/gtfs-bogota) | [Releases](https://github.com/ColombiaTransit/gtfs-bogota/releases) |
| Bogotá | [Monserrate funicular and cable car](https://github.com/ColombiaTransit/gtfs-bogota-monserrate) | [Releases](https://github.com/ColombiaTransit/gtfs-bogota-monserrate/releases) |
| Cali | [MIO](https://github.com/ColombiaTransit/gtfs-cali) | [Releases](https://github.com/ColombiaTransit/gtfs-cali/releases) |
| Cartagena | [Transcaribe](https://github.com/ColombiaTransit/gtfs-cartagena) | [Releases](https://github.com/ColombiaTransit/gtfs-cartagena/releases) |
| Chía | [Auto Servicio Chía](https://github.com/ColombiaTransit/gtfs-bogota-auto-servicio-chia), including routes to Bogotá | [Releases](https://github.com/ColombiaTransit/gtfs-bogota-auto-servicio-chia/releases) |
| Medellín | [Metro de Medellín](https://github.com/ColombiaTransit/gtfs-medellin) | [Releases](https://github.com/ColombiaTransit/gtfs-medellin/releases) |
| Medellín | [Urban buses and Metro feeder routes](https://github.com/ColombiaTransit/gtfs-medellin-colectivos) | [Releases](https://github.com/ColombiaTransit/gtfs-medellin-colectivos/releases) |
| Pereira | [Urban buses (TPC)](https://github.com/ColombiaTransit/gtfs-pereira) | [Releases](https://github.com/ColombiaTransit/gtfs-pereira/releases) |
| Santa Marta | [Current bus network, plus a separate feed for the planned SETP network](https://github.com/ColombiaTransit/gtfs-santa-marta) (both estimated) | [Releases](https://github.com/ColombiaTransit/gtfs-santa-marta/releases) |

### Nationwide

| Service | Covers | Download |
|---|---|---|
| [Intercity buses](https://github.com/ColombiaTransit/colombia-intercity-gtfs) | Operators that are not on redBus or Pinbus | [Releases](https://github.com/ColombiaTransit/colombia-intercity-gtfs/releases) |
| [Rail](https://github.com/ColombiaTransit/gtfs-colombia-ferroviario) | Turistren, Tren Las Flores and seasonal trains | [Releases](https://github.com/ColombiaTransit/gtfs-colombia-ferroviario/releases) |
| [Boats](https://github.com/ColombiaTransit/gtfs-colombia-fluvial) | Selected river and coastal passenger services | [Releases](https://github.com/ColombiaTransit/gtfs-colombia-fluvial/releases) |
| [Taxis](https://github.com/ColombiaTransit/gtfs-colombia-taxi) | Service areas and official fares, as GTFS-Flex | [Releases](https://github.com/ColombiaTransit/gtfs-colombia-taxi/releases) |
| [Bike sharing](https://github.com/ColombiaTransit/gbfs-colombia) | GBFS for EnCicla, Tembici Bogotá and BiciRio | Self-hosted, see the repository |

### In progress

These are drafts or research. **Do not use them for passenger information.**

- **Preview available:** [Armenia](https://github.com/ColombiaTransit/gtfs-armenia), [Bogotá airport shuttle](https://github.com/ColombiaTransit/gtfs-bogota-opain-shuttle), [Bucaramanga urban buses](https://github.com/ColombiaTransit/Gtfs-bucaramanga-urbana), [Ibagué](https://github.com/ColombiaTransit/Gtfs-ibaque), [Manizales](https://github.com/ColombiaTransit/gtfs-manizales), [Montería](https://github.com/ColombiaTransit/gtfs-monteria), [Neiva](https://github.com/ColombiaTransit/gtfs-neiva), [Pasto](https://github.com/ColombiaTransit/gtfs-pasto), [Popayán](https://github.com/ColombiaTransit/gtfs-popayan) (historical, 2022), [San Gil](https://github.com/ColombiaTransit/gtfs-san-gil), [Tunja](https://github.com/ColombiaTransit/gtfs-tunja), [Valledupar](https://github.com/ColombiaTransit/gtfs-valledupar), [Yopal](https://github.com/ColombiaTransit/gtfs-yopal)
- **Research:** [Barranquilla urban buses](https://github.com/ColombiaTransit/gtfs-barranquilla-urbanas), [Barranquilla RíoBus](https://github.com/ColombiaTransit/gtfs-barranquilla-riobus), [Bucaramanga Metrolínea](https://github.com/ColombiaTransit/Gtfs-Bucaramanga), [Cúcuta](https://github.com/ColombiaTransit/gtfs-cucuta), [Duitama and Sogamoso](https://github.com/ColombiaTransit/gtfs-duitama-sogamoso), [Riohacha](https://github.com/ColombiaTransit/gtfs-riohacha), [jeeps, chivas and other mixed rural transport](https://github.com/ColombiaTransit/gtfs-colombia-transporte-mixto)

## Shared data

- [colombia-stops](https://github.com/ColombiaTransit/colombia-stops): stops and terminals with stable IDs and coordinates
- [colombia-operators](https://github.com/ColombiaTransit/colombia-operators): bus operators and the terminals they serve
- [colombia-mbtiles](https://github.com/ColombiaTransit/colombia-mbtiles): weekly vector map tiles from OpenStreetMap
- [colombia-height](https://github.com/ColombiaTransit/colombia-height): elevation tiles

## Infrastructure

Docker images prepared for Colombia: [GraphHopper](https://github.com/ColombiaTransit/graphhopper-docker) (routing), [Photon](https://github.com/ColombiaTransit/photon-docker) (geocoding) and [TileServer GL](https://github.com/ColombiaTransit/Tileserver-docker) (maps). The journey planner interface is our fork of [Digitransit](https://github.com/ColombiaTransit/digitransit-ui).

## Contributing

Corrections and local knowledge are very welcome. Open an issue in the repository of the city or service, in Spanish or English. The most useful things to include are:

- the route number and operator
- what is wrong, or what has changed
- the date you saw it, with a photo or link if you have one

Operators and authorities who want to share timetables, stops or an existing GTFS feed can use an issue too.

## Licences

There is no single licence for the whole organisation. Check the repository and the original source before you reuse data. Data derived from OpenStreetMap is © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) and available under the ODbL.
