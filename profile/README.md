# ColombiaTransit

**Open public transport data for Colombia.** We build, repair and validate [GTFS](https://gtfs.org/) feeds for Colombian cities and intercity services, and run a journey planner on top of them: **[colombiatransit.co](https://colombiatransit.co/)**

> **En español:** ColombiaTransit reúne datos abiertos del transporte público en Colombia. Creamos, corregimos y validamos feeds GTFS de ciudades y servicios intermunicipales. Es un proyecto independiente, no una fuente oficial. ¿Encontró un error o tiene datos de una ruta? Abra un *issue* en el repositorio de la ciudad; puede escribir en español.

This is an independent project, not affiliated with the transport operators or authorities. Many feeds contain estimated times or stops. Each repository documents its own sources and assumptions, so check those before you rely on a feed.

## Feeds

### Cities

The download links always give the latest version. The release notes of a feed marked \* list its assumptions: some or all of its stops and passing times are estimates.

| City | Covers | Download |
|---|---|---|
| Armenia | [City buses of TINTO (BASA, Cooburquin and TUCM)](https://github.com/ColombiaTransit/gtfs-armenia) \* | [gtfs-armenia.zip](https://github.com/ColombiaTransit/gtfs-armenia/releases/latest/download/gtfs-armenia.zip) |
| Barranquilla | [Transmetro and the city buses in one feed](https://github.com/ColombiaTransit/gtfs-barranquilla) \* | [gtfs-barranquilla-metropolitana.zip](https://github.com/ColombiaTransit/gtfs-barranquilla/releases/latest/download/gtfs-barranquilla-metropolitana.zip) |
| Barranquilla | [Only Transmetro](https://github.com/ColombiaTransit/gtfs-barranquilla) | [gtfs.zip](https://github.com/ColombiaTransit/gtfs-barranquilla/releases/latest/download/gtfs.zip) |
| Barranquilla | [Only the city buses](https://github.com/ColombiaTransit/gtfs-barranquilla-urbanas) \* | [gtfs-barranquilla-urbanas.zip](https://github.com/ColombiaTransit/gtfs-barranquilla-urbanas/releases/latest/download/gtfs-barranquilla-urbanas.zip) |
| Bogotá | [Official city feed, with improved route shapes](https://github.com/ColombiaTransit/gtfs-bogota) | [latest_gtfs_pfaedle.zip](https://github.com/ColombiaTransit/gtfs-bogota/releases/latest/download/latest_gtfs_pfaedle.zip) |
| Bogotá | [Monserrate funicular and cable car](https://github.com/ColombiaTransit/gtfs-bogota-monserrate) | [Releases](https://github.com/ColombiaTransit/gtfs-bogota-monserrate/releases) |
| Bucaramanga | [Metrolínea and the city buses in one feed](https://github.com/ColombiaTransit/Gtfs-Bucaramanga) \* | [gtfs-bucaramanga-metropolitana.zip](https://github.com/ColombiaTransit/Gtfs-Bucaramanga/releases/latest/download/gtfs-bucaramanga-metropolitana.zip) |
| Bucaramanga | [Only Metrolínea](https://github.com/ColombiaTransit/Gtfs-Bucaramanga) \* | [gtfs-bucaramanga.zip](https://github.com/ColombiaTransit/Gtfs-Bucaramanga/releases/latest/download/gtfs-bucaramanga.zip) |
| Bucaramanga | [Only the city buses](https://github.com/ColombiaTransit/Gtfs-bucaramanga-urbana) \* | [gtfs-bucaramanga-urbana.zip](https://github.com/ColombiaTransit/Gtfs-bucaramanga-urbana/releases/latest/download/gtfs-bucaramanga-urbana.zip) |
| Cali | [MIO](https://github.com/ColombiaTransit/gtfs-cali) | [gtfs.zip](https://github.com/ColombiaTransit/gtfs-cali/releases/latest/download/gtfs.zip) |
| Cartagena | [Transcaribe and the city buses in one feed](https://github.com/ColombiaTransit/gtfs-cartagena) \* | [gtfs-cartagena-metropolitana.zip](https://github.com/ColombiaTransit/gtfs-cartagena/releases/latest/download/gtfs-cartagena-metropolitana.zip) |
| Cartagena | [Only Transcaribe](https://github.com/ColombiaTransit/gtfs-cartagena) \* | [transcaribe-gtfs.zip](https://github.com/ColombiaTransit/gtfs-cartagena/releases/latest/download/transcaribe-gtfs.zip) |
| Cartagena | [Only the city buses](https://github.com/ColombiaTransit/gtfs-cartagena-urbanas) \* | [gtfs-cartagena-urbanas.zip](https://github.com/ColombiaTransit/gtfs-cartagena-urbanas/releases/latest/download/gtfs-cartagena-urbanas.zip) |
| Chía | [Auto Servicio Chía, including routes to Bogotá](https://github.com/ColombiaTransit/gtfs-bogota-auto-servicio-chia) | [Releases](https://github.com/ColombiaTransit/gtfs-bogota-auto-servicio-chia/releases) |
| Cúcuta | [City buses, also to Los Patios, Villa del Rosario and the border towns in Venezuela (incomplete)](https://github.com/ColombiaTransit/gtfs-cucuta) \* | [gtfs-cucuta.zip](https://github.com/ColombiaTransit/gtfs-cucuta/releases/latest/download/gtfs-cucuta.zip) |
| Duitama and Sogamoso | [City buses](https://github.com/ColombiaTransit/gtfs-duitama-sogamoso) \* | [gtfs-duitama-sogamoso.zip](https://github.com/ColombiaTransit/gtfs-duitama-sogamoso/releases/latest/download/gtfs-duitama-sogamoso.zip) |
| Florencia | [City buses of CyberBus (without routes 4/7, 6 and 10)](https://github.com/ColombiaTransit/gtfs-florencia) \* | [gtfs-florencia.zip](https://github.com/ColombiaTransit/gtfs-florencia/releases/latest/download/gtfs-florencia.zip) |
| Ibagué | [City buses of the SETP (TransMusical)](https://github.com/ColombiaTransit/Gtfs-ibaque) \* | [gtfs-ibague.zip](https://github.com/ColombiaTransit/Gtfs-ibaque/releases/latest/download/gtfs-ibague.zip) |
| Manizales | [Cable Aéreo and the city buses, also to Villamaría (many routes from 2016)](https://github.com/ColombiaTransit/gtfs-manizales) \* | [gtfs-manizales.zip](https://github.com/ColombiaTransit/gtfs-manizales/releases/latest/download/gtfs-manizales.zip) |
| Medellín | [Metro de Medellín](https://github.com/ColombiaTransit/gtfs-medellin) | [latest_gtfs_pfaedle.zip](https://github.com/ColombiaTransit/gtfs-medellin/releases/latest/download/latest_gtfs_pfaedle.zip) |
| Medellín | [City buses and Metro feeder routes](https://github.com/ColombiaTransit/gtfs-medellin-colectivos) | [gtfs-medellin-merged.zip](https://github.com/ColombiaTransit/gtfs-medellin-colectivos/releases/latest/download/gtfs-medellin-merged.zip) |
| Montería | [City buses of Movisinú](https://github.com/ColombiaTransit/gtfs-monteria) \* | [gtfs-monteria.zip](https://github.com/ColombiaTransit/gtfs-monteria/releases/latest/download/gtfs-monteria.zip) |
| Neiva | [City buses of MIGO](https://github.com/ColombiaTransit/gtfs-neiva) \* | [gtfs-neiva.zip](https://github.com/ColombiaTransit/gtfs-neiva/releases/latest/download/gtfs-neiva.zip) |
| Palmira | [Palmibús](https://github.com/ColombiaTransit/gtfs-palmira) \* | [gtfs-palmira.zip](https://github.com/ColombiaTransit/gtfs-palmira/releases/latest/download/gtfs-palmira.zip) |
| Pasto | [City buses of Avante](https://github.com/ColombiaTransit/gtfs-pasto) \* | [gtfs-pasto.zip](https://github.com/ColombiaTransit/gtfs-pasto/releases/latest/download/gtfs-pasto.zip) |
| Pereira | [Megabús, Megacable and the city buses](https://github.com/ColombiaTransit/gtfs-pereira) \* | [gtfs-pereira.zip](https://github.com/ColombiaTransit/gtfs-pereira/releases/latest/download/gtfs-pereira.zip) |
| Popayán | [City buses (routes and headways of 2022)](https://github.com/ColombiaTransit/gtfs-popayan) \* | [gtfs-popayan.zip](https://github.com/ColombiaTransit/gtfs-popayan/releases/latest/download/gtfs-popayan.zip) |
| Riohacha | [City buses of TransPadilla](https://github.com/ColombiaTransit/gtfs-riohacha) \* | [gtfs-riohacha.zip](https://github.com/ColombiaTransit/gtfs-riohacha/releases/latest/download/gtfs-riohacha.zip) |
| San Gil | [City buses](https://github.com/ColombiaTransit/gtfs-san-gil) \* | [gtfs-san-gil.zip](https://github.com/ColombiaTransit/gtfs-san-gil/releases/latest/download/gtfs-san-gil.zip) |
| Santa Marta | [City buses that run now](https://github.com/ColombiaTransit/gtfs-santa-marta) \* | [gtfs-santa-marta.zip](https://github.com/ColombiaTransit/gtfs-santa-marta/releases/latest/download/gtfs-santa-marta.zip) |
| Sincelejo | [Ruta del Corazón Verde](https://github.com/ColombiaTransit/gtfs-sincelejo) \* | [gtfs-sincelejo.zip](https://github.com/ColombiaTransit/gtfs-sincelejo/releases/latest/download/gtfs-sincelejo.zip) |
| Tunja | [City buses of Mi Ruta](https://github.com/ColombiaTransit/gtfs-tunja) \* | [gtfs-tunja.zip](https://github.com/ColombiaTransit/gtfs-tunja/releases/latest/download/gtfs-tunja.zip) |
| Valledupar | [City buses of SIVA](https://github.com/ColombiaTransit/gtfs-valledupar) \* | [gtfs-valledupar.zip](https://github.com/ColombiaTransit/gtfs-valledupar/releases/latest/download/gtfs-valledupar.zip) |
| Villavicencio | [City buses, also to nearby villages (routes of 2022)](https://github.com/ColombiaTransit/gtfs-villavicencio) \* | [gtfs-villavicencio.zip](https://github.com/ColombiaTransit/gtfs-villavicencio/releases/latest/download/gtfs-villavicencio.zip) |
| Yopal | [City buses](https://github.com/ColombiaTransit/gtfs-yopal) \* | [gtfs-yopal.zip](https://github.com/ColombiaTransit/gtfs-yopal/releases/latest/download/gtfs-yopal.zip) |
| Zipaquirá | [City buses (without the rural routes)](https://github.com/ColombiaTransit/gtfs-zipaquira) \* | [gtfs-zipaquira.zip](https://github.com/ColombiaTransit/gtfs-zipaquira/releases/latest/download/gtfs-zipaquira.zip) |

**Barranquilla, Bucaramanga and Cartagena:** use either the combined feed or the separate ones. With both, every trip appears twice. The data of the Barranquilla city buses is for non-commercial use only, with credit to the Área Metropolitana de Barranquilla.

**Santa Marta:** the same release also has `gtfs-santa-marta-planned.zip`, the planned network. We found no sign that it is running yet, so do not use it for passenger information.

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

- **Preview available:** [Bogotá airport shuttle](https://github.com/ColombiaTransit/gtfs-bogota-opain-shuttle)
- **Research:** [Barranquilla RíoBus](https://github.com/ColombiaTransit/gtfs-barranquilla-riobus), [jeeps, chivas and other mixed rural transport](https://github.com/ColombiaTransit/gtfs-colombia-transporte-mixto)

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
