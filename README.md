# Where are London's fire stations?

> **Part of a larger project.** This map is one piece of [LFB Intelligence](https://github.com/Labarth3/lfb-intelligence), an analysis of 17 years of London Fire Brigade response times (data warehouse, reports and all the maps: [project website](https://labarth3.github.io/lfb-intelligence/)). It is kept here as a standalone repository so you can reuse it on its own.

**In short:** an interactive map of the **113 fire stations** of the London Fire Brigade (LFB). Blue dots are the 103 active stations. Red dots are the **10 stations closed in 2014** to save money.

**[Open the map](https://labarth3.github.io/LFB-Map/)**

## How to read the map

- **Click on a dot** to see the station's name, address and borough.
- **Zoom** with the mouse wheel or the + and − buttons.
- **The panel at the top right** shows or hides the active and closed stations.

## Why this map?

It supports my analysis of London Fire Brigade response times, [LFB Intelligence](https://github.com/Labarth3/lfb-intelligence). The LFB aims to arrive at the scene within 6 minutes, and the analysis shows that **the distance to the nearest station explains most delays**.

The map makes this visible:

- **In central London**, stations are packed close together.
- **In outer London**, they are further apart. Fire engines take **48 seconds longer** on average to arrive there.
- **The stations closed in 2014** (Belsize, Bow, Clerkenwell, Downham, Kingsland, Knightsbridge, Silvertown, Southwark, Westminster, Woolwich) were among the fastest: 5.2 minutes on average, against 5.9 minutes for those that stayed open.

To see the stations on top of each borough's population density, see [LFB London Density Heatmap](https://github.com/Labarth3/LFB_London_Density_Heatmap).

## Repository contents

| File | Contents |
| --- | --- |
| `index.html` | The map. Just open it in a browser. |
| `data/lfb_stations.csv` | The 113 fire stations (name, address, borough, GPS coordinates, active or closed), ready to use in Excel or any other tool. |

## Sources

- Station list and addresses: London Fire Brigade
- 2014 closures: *Fifth London Safety Plan*, adopted in 2013
- Background map: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors

## Tools

Python and the folium library, which produces Leaflet maps (the interactive map technology used by many websites).

---

**Rayan Belharat** · Data Analyst
