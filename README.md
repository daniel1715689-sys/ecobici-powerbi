English | [Español](README.es.md)

# Ecobici Mexico City: where and when do bikes run short?

A Power BI analysis of Ecobici bike-share trips to identify which stations and
times of day run short of bikes or end up with too many.

The report is in Spanish, as is the source data.

![Report summary page](images/portada.png)

![Demo of the report's interactivity](images/demo.gif)

[View the full report as PDF](report/ecobici.pdf) · [Download the Power BI file](report/ecobici.pbix)

## Report pages

| Page | Question it answers |
| --- | --- |
| Resumen (Summary) | How much and when is Ecobici used? |
| Estaciones (Stations) | Where do bikes run short or pile up, and at what time? |
| Usuarios y rutas (Users and routes) | Who rides, how long do trips last, and between which stations? |

Each station also has a drill-through detail page (right-click → Drill
through) with its departures and arrivals by hour, and the map shows a custom
tooltip with the station's balance.

![Stations page](images/estaciones.png)

![Users and routes page](images/usuarios.png)

## Business question

At which stations and times should Ecobici move bikes so that no station runs
empty or full?

## Findings

- **Daily use:** 52,274 trips per day on average.
- **Duration:** the average trip lasts 15.2 minutes, and it barely changes from
  month to month (15.0 in January, 15.2 in February and March).
- **Commuting:** 79.9% of trips happen Monday to Friday, even though weekdays
  are only 71% of the period (64 of 90 days).
- **Stations that accumulate bikes:** three neighboring stations hold the
  largest surplus in the system.

| Station | Departures | Arrivals | Net balance |
| --- | --- | --- | --- |
| 271-272 · Jesus Garcia y Carlos J. Meneses | 27,579 | 48,247 | +20,668 |
| 266-267 · Jesus Garcia y Carlos J. Meneses | 11,424 | 20,793 | +9,369 |
| 273-274 · Luis Donaldo Colosio y Jesus Garcia | 14,874 | 20,949 | +6,075 |

  All three are next to the Buenavista terminal (suburban train and metro).
  Filtering by time of day confirms these are trips connecting with mass
  transit (see "Daily flow").

- **Stations that lose bikes:** 376 stations had more departures than arrivals
  over the quarter. The largest deficits:

| Station | Departures | Arrivals | Net balance |
| --- | --- | --- | --- |
| 208 · Hesiodo y Lamartine | 29,686 | 25,128 | -4,558 |
| 237-238 · Andres Bello y George Eliot | 17,375 | 13,826 | -3,549 |
| 495 · Amado Nervo y Avenida de los Maestros | 16,610 | 13,251 | -3,359 |

  They are concentrated in the western part of the network, especially in
  Polanco.

- **Monthly use:** March had the most trips, 8.1% above February. February
  almost matched January with three fewer days, so it had the highest daily
  average.

| Month | Trips | Monthly change | Trips per day |
| --- | --- | --- | --- |
| January | 1,524,491 | | 49,177 |
| February | 1,527,836 | +0.2% | 54,566 |
| March | 1,652,295 | +8.1% | 53,300 |

- **Weekday peak hours:** use concentrates at 8 a.m. and 6 p.m. Trips started
  from 7:00 to 8:59 and from 17:00 to 18:59 add up to 31.5% of all weekday
  trips. The evening peak (17.6%) is larger than the morning peak (13.9%). The
  busiest hour of the quarter is Tuesday at 18:00, with 73,660 trips.
- **Weekends:** the pattern changes. There is no commuting peak; use rises
  slowly and peaks around midday (Sunday at 12:00, 46,861 trips; Saturday at
  14:00, 41,977). A weekend day averages 36,308 trips, compared with 58,760 on
  a weekday, and trips are longer: 17.3 minutes on average, versus 14.6 on
  weekdays.
- **Fridays:** the evening starts earlier. At 15:00 there are almost as many
  trips (61,308) as at 18:00 (61,865).
- **Operating hours:** there are no trips between 1:00 and 4:59, because the
  service does not run overnight.

- **Daily flow:** the balance flips between morning and evening, showing a
  round-trip commuting pattern.

| Station | Morning (6:00 to 9:59) | Evening (16:00 to 20:59) |
| --- | --- | --- |
| 271-272 · Jesus Garcia y Carlos J. Meneses (Buenavista) | -8,925 | +26,515 |
| 273-274 · Luis Donaldo Colosio y Jesus Garcia (Buenavista) | -8,775 | +12,970 |
| 014 · Av. Paseo de la Reforma y Rio de la Plata | +7,940 | -4,032 |

  In the morning, Buenavista empties out and the stations along Paseo de la
  Reforma and in Polanco fill up: people arrive by public transit or metro and finish
  their trip by bike to the office districts. In the evening, the reverse
  happens.

- **Asymmetry:** far more bikes arrive at Buenavista in the evening than leave
  it in the morning. That is why it accumulates more than 20,000 bikes over the
  quarter, while the western stations accumulate the deficit.

- **Users:** women make 27.7% of trips. The 25 to 34 age group rides the most,
  with about twice as many trips as the 35 to 44 group.
- **Duration:** most trips last under 15 minutes; the most common range is 5 to
  10 minutes, and almost none exceed 45.
- **Routes:** there is no dominant corridor. The 10 most used routes add up to
  17,340 trips, 0.4% of the total. Several appear as round-trip pairs between
  the same stations (621 ↔ 618, 494 ↔ 486, 548 ↔ 498), with trips of 5 to 12
  minutes. The exception is station 710 · Molino del Rey y Glorieta de la
  Lealtad, where many trips start and end at the same station and last 37
  minutes on average: these are leisure rides, not commutes.

## Recommendation

Schedule rebalancing by time of day, not only by station:

1. **Before 16:00, free up docks at Buenavista.** It receives the most arrivals
   in the evening; if it fills up, riders cannot return their bikes.
2. **Overnight, move bikes from Buenavista back to the west.** Buenavista's
   surplus more than covers its morning departures, and the west (Polanco) is
   the area that ends the day short of bikes.
3. **In the morning, keep docks free along Paseo de la Reforma.** These
   stations receive the most bikes during the morning commute.

## Data

- Trips: [Ecobici open data](https://ecobici.cdmx.gob.mx/datos-abiertos/)
- Data dictionary and stations: [Ecobici stations, Mexico City Open Data Portal](https://www.datos.cdmx.gob.mx/dataset/cicloestaciones-ecobici-nuevo-sistema)
- Period: January to March 2026
- Volume: 4,707,285 original trips; 4,704,622 after cleaning
- Station catalog: downloaded as a .dbf file and converted to Excel to load it
  into Power BI

## Data cleaning

2,663 records (0.06% of the total) were removed with these rules:

| Rule | Records removed |
| --- | --- |
| Duration under 1 minute or over 180 minutes | 2,298 |
| Missing departure or arrival station | 0 |
| Age outside the 16 to 90 range | 289 |
| Trips started on December 31, 2025 | 76 |

Other transformations in Power Query:

- Dates parsed with the Spanish (Mexico) locale, because they come in
  day/month/year format.
- Station IDs kept as text, to preserve leading zeros (`059`) and double IDs
  (`271-272`).
- Calculated columns: duration in minutes, hour of day, age group and route.
- A DAX calculated column, `Ruta Nombre`, showing each route with the names of
  its origin and destination stations.

## Data model

Star schema with one fact table and three dimensions:

| Table | Type | Contents |
| --- | --- | --- |
| Viajes (Trips) | Fact | One row per trip |
| Estaciones (Stations) | Dimension | ID, name, neighborhood, borough, latitude and longitude |
| Calendario (Calendar) | Dimension | One row per day: year, month, weekday and day type |
| Horas (Hours) | Dimension | 24 rows: hour and time slot |

`Estaciones` is related to `Viajes` twice: by departure station (active
relationship) and by arrival station (inactive relationship, activated in the
`Llegadas` measure with `USERELATIONSHIP`).

## DAX measures

The report uses 9 main measures and 5 supporting ones. The key measure is
`Balance Neto` (arrivals minus departures): a negative value means the station
loses bikes, and a positive value means it accumulates them. All measures are
documented, in Spanish, in [dax/medidas.md](dax/medidas.md).

## Limitations

- The analysis covers 3 months, so it does not capture seasonality.
- Besides M and F, the gender column includes the values "O" and "?", which
  the open data portal does not document. They were kept as they are; the share
  of trips by women is calculated over the total, including those values.
- The net balance measures trip flows, not how many bikes were at each station.
- 40 departures and 18 arrivals belong to stations missing from the station
  catalog and appear without a name.
- The monthly files appear to be organized by arrival date, so trips that
  started on March 31 and ended on April 1 are missing.

## Tools

Power BI Desktop, Power Query, DAX

## How to reproduce

1. Download the trip CSV files from the source and place them in
   `data/raw/viajes/`.
2. Download the station catalog (see `data/README.md`).
3. Open `report/ecobici.pbix` and update the data folder path.
4. Refresh the data.

## Author

**Alan Daniel Rojas Serrano** · [LinkedIn](https://www.linkedin.com/in/alan-daniel-rojas-serrano-9410b9358)

---

Personal project using open data. Not affiliated with Ecobici or the Mexico
City Government.
