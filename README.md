# EUROPA PROJECTED SCALE GEODATA (EPSG)
Initially started as the _EU4 Province Map_, aims to recreate the Europa Universalis IV game map in QGIS, for geospatial analyses and enhanced realism.

---
# Inspiration
I'm a map "fanatic", and QGIS is like a game to me (no wonder why I play EU4 then...). But I'm not alone ! I took my inspiration from the mysterious _Missouri_EMGIS_ who uploaded its version of the map on ArcGIS : [online viewer](https://www.arcgis.com/apps/mapviewer/index.html?webmap=194c90245ba4421486afa888c622dd1e) and [download](https://www.arcgis.com/home/item.html?id=16f470b5be2b4c25a76e0151bd4f76e7#overview). Sadly, this file is largely outdated, and with simple geometries.
# Data Origin
The raw data comes from varied sources, including game files and geospatial datasets.

## EUIV data
Game files were scrapped with python codes to extract `.xlsx` and `.csv` files in `\DEFAULT_values`. All values correspond to the 1444-11-11 start date :
- `countries.xlsx` links countries tags, names and map colours. Tags are from `Europa Universalis 4/history/countries`, and colours from `Europa Universalis 4/common/countries`. Some end-game tags colours are missing.
- `religions.xlsx` links the religions codes, names, groups and map colours.
- `provinces.ods` contains most of the provinces data, like the owner, development, region etc. Provinces/cities in green are already mapped. Some data are directly extracted from a 1444-11-11 game save. I've added a few columns :
	- _capital_status_: is the capital mapped.
	- _province_status_: is the province mapped.
	- _Note : capital point location_: where is placed the capital point. Drop down menu with the following values: Palace, Religious building (main), Religious building (secondary), Fort, Place, City center, Coastline, Other.
	- _Note : capital point detail_: more detail abouth the capital point (name of palace or fort, "coordinates given by Wikipedia", etc.).
	- _Note : other_: any other note about the capital or province.
- `definition.csv` links the provinces IDs and their map colour. Sourced from `Europa Univrsalis 4/map`, I've added each province colour in it. I don't know what the "x" column is for.
- `regions.csv` links regions and their colours. Manually compiled from the wiki.
- `religions.csv`links religions and their colours. Manually compiled from the wiki.
- `trade_goods.csv` links trade goods and their colours. Manually compiled from the wiki.
- `save_default_1444-11-11.txt` is a game save from the start date, to retrieve miscellaneous data.

## Basemaps
The "real world data" I'm using comes from these sources :
- The coastline is from [Natural Earth](https://www.naturalearthdata.com/). I'm using the [10 meters](https://www.naturalearthdata.com/downloads/10m-physical-vectors/10m-land/) version, which provides a sufficient precision for this project. Islands <2 km² are not shown, and not relevant for this work.
- The lakes are also from [Natural Earth](https://www.naturalearthdata.com/). I'm also using the [10 meters](https://www.naturalearthdata.com/downloads/10m-physical-vectors/10m-lakes/) model, with "lakes" and "playas" (todays open lakes and endorheic basins) as well as "historic lakes" (for past lakes, such as some Netherlands polders or the Aral Sea).

I'm using 2 datasets for the political subdivisions :
- one from [World Bank](https://datacatalog.worldbank.org/search/dataset/0038272/world-bank-official-boundaries) : unknown precision, but simpler geometry with fewer errors. Useful for dense areas (e.g., Poland, where GADM data is overly complex).
- one from [GADM](https://gadm.org/download_world36.html) : high precision, with full administrative subdivisions (up to level 6 in some countries like France). Allows flexible province boundaries but can be resource-intensive.

**Why using 2 political datasets ?**
GADM offers high precision and deep subdivisions, enabling detailed province boundaries. However, its complexity can slow down processing (e.g., Poland’s polygons are overly detailed). The World Bank dataset provides a simpler, error-free alternative for performance-critical areas.

## Custom Data and Layers
- `Cities` layer : a point layer with the cities, you guessed it. I chose the exact point coordinates depending on a few factors :
	- For coastal cities, I snapped the point to the coast vertex/line.
	- For inland cities, I placed the point on the biggest religious edifice (Notre Dame de Paris, Milano Duomo...) or a major military feature (Kruja Fortress, Russian Kremlins...).
	- If none was available (province capital is a really small town, the city doesn't exists anymore or no historical building remains, the map raster (Google or Bing) is jammed (like in China)...), I placed the point in a central park or an intersection.
- `my_run_XXX` : used for custom runs. In this repository, my own runs are not included. I'll do it later. This layer allows you to map your own country (see [How to make a map for your own run ?](#how-to-make-a-map-for-your-own-run-?)). You can edit many properties, including the possession type :
	- Subject :
		- Personal Union
		- Vassal
		- March
		- Colonial Nation
		- Client State
	- Own :
		- Full Core
		- Territory
		- Trade Company
		- Colonial Outpost
	
# How I map
1. Georeferencing : `provinces.bmp` needed to be accurately georeferenced to draw the provinces over it. the georeferenced version is named `MAP_provinces_projected.tif` in `\DEFAULT_vales\Provinces 1.37`. 2100 reference points were used on coastlines and lakes, you can find them in `DEFAULT_values\Provinces 1.37\province_GCP.points`.
2. Placing the cities : since I don't want to draw a province and find out that its capital is not included in it (meaning reworking the provinces around it) I place all cities from a region (and, since 0.2.20, the cities from neighbouring provinces too), **then** I map the provinces. I made this mistake with Germany, it was a hell to recover.
3. Province Splitting : using the _split features_ tool with the _snapping_/_tracing_ options, the NE_10m map was split into provinces, loosely following today's political borders. I voluntarily **not** follow modern borders when I can, in order to not make another "Modern Borders mod" and keep a bit of fantasy.

**/!\ Disclaimer /!\\**
This project **does not intend to make political judgments** about regional ownership. Modern borders are used as a _reference only_ and may not fully align with historical or cultural realities. Errors or omissions are unintentional.

# How to make a map for you own run ?
Ok, maybe there's a more efficient way to do it. Here how I go :
1. On the `provinces` layer, select and copy (CTRL+C) the desired provinces.
2. On the `my_run_XXX` layer, past your provinces. Edit them to provide the country tag, the date where you started and stopped being their lord, what type of possession it is (see the [Custom data and layers](#custom-data-and-layers) chapter above), and what country you got them from. For possession dates, you can go the esea way (give all you provinces either _full core_ or the appropriate subject type) or the mad way (start and end dates for each stage of legitimacy : territorial and full core, even trade company of needed).
3. Repeat until done.
4. Change the map style (right click on layer > Style > chose) if you want.
5. Some styles are "temporal", such as _Political_. Activate the Temporal Controller Panel in the QGIS toolbar to view an animation of your borders !
6. Share on Reddit !
---
# Further Development ideas:
- In `Provinces.ods`, add the following columns : local name of the place (both in local language, romanised and english), justification of precise location (_this_ palace, _this_ fort, _along coastline_, etc. : started in 0.2.24 with _Western India_, need to backtrack from the previous ~1600 provinces).
- Check every vertex to ensure there is no duplicate or missing point.
---
# Author
- iceSpurr : [u/iceSpurr](https://www.reddit.com/user/iceSpurr/submitted/), [DeviantArt](https://www.deviantart.com/icespurr)

# Changelog

| **Version** | **Date** | **Changes** | **Completion** (land+wasteland) |
|---|---|---|---|
| 0.2.31 | 2026-12-03 | **Provinces:** _Niger, Guinea_.<br>**Cities:** _Niger, Guinea_.<br>Continued corrections on provinces common-vertices errors: 9/n. | 2245/3359 |
| 0.2.30b | 2026-11-29 | **Provinces:** _Sahel_.<br>Continued corrections on provinces common-vertices errors: 8/n. | 2120/3359 |
| 0.2.30a | 2026-11-28 | **Cities:** _Sahel_.<br>Continued corrections on provinces common-vertices errors: 7/n. | 2074/3359 |
| 0.2.29 | 2026-11-21 | **Provinces:** _Horn of Africa_.<br>**Cities:** _Horn of Africa_.<br>Continued corrections on provinces common-vertices errors: 6/n. | 2074/3359 |
| 0.2.28 | 2026-11-16 | **Provinces:** _Malay_.<br>**Cities:** _Malay_. | 2005/3359 |
| 0.2.27 | 2026-11-15 | **Provinces:** _Indochina_.<br>**Cities:** _Indochina_.<br>Continued corrections on provinces common-vertices errors: 5/n. | 1951/3359 |
| 0.2.26 | 2026-11-08 | **Provinces:** _Burma_.<br>**Cities:** _Burma_.<br>Continued corrections on provinces common-vertices errors: 4/n. | 1886/3359 |
| 0.2.25 | 2026-11-07 | **Provinces:** _Bengal_.<br>**Cities:** _Bengal_.<br>Continued corrections on provinces common-vertices errors: 3/n. | 1853/3359 |
| 0.2.24b | 2026-11-02 | **Provinces:** _Deccan, Coromandel_.<br>**Cities:** _Deccan, Coromandel_. | 1801/3359 |
| 0.2.24a | 2026-10-31 | **Cities:** _Western India_.<br>Added fields "Note : capital point location" and "Note : capital point detail" to `provinces.ods`. Modified the corresponding [ReadMe chapter](#EUIV-Data) accordingly.<br>Continued corrections on provinces common-vertices errors: 3/n. | 1670/3359|
| 0.2.23b | 2026-10-25 | **Provinces:** _Hindustan_.<br>**Cities:** _Hindustan_.<br>Continued corrections on provinces common-vertices errors: 2/n. | 1670/3359|
| 0.2.23a | 2026-10-25 | **Provinces:** _Arabia_, parts of _Hindustan_.<br>**Cities:** _Arabia_, parts of _Hindustan_.<br>Corrected adjacency of Provinces #2109-#4675.<br>Started corrections on provinces common-vertices errors ("holes" when merging features): 1/n. | 1614/3359|
| 0.2.22 | 2026-10-23 | **Provinces:** _Maghreb_.<br>**Cities:** _Maghreb_.<br>Added layer `NE_10m_playas` as a [basemap](#Basemaps) for the Maghreb lakes (Province #2471 : _Chott el Jerid_). | 1534/3359 |
| 0.2.21 | 2026-10-20 | **Provinces:** _Egypt_.<br>**Cities:** _Egypt_.<br>Corrected typos and updated a few informations in `README.md`. | 1468/3359 |
| 0.2.20 | 2026-10-15 | **Provinces:** _Xinan_.<br>**Cities:** _Xinan_.<br>Also added Provinces #2395 from Burma and #2954 from Maghreb for personal use. | 1437/3359 |
| 0.2.19 | 2026-10-14 | **Provinces:** _South China_.<br>**Cities:** _South China_.<br>Added Yaeyama Islands to Province #1015 (Ryukyu archipelago). | 1412/3359 |
| 0.2.18 | 2026-10-13 | **Provinces:** _North China_.<br>**Cities:** _North China_. | 1365/3359 |
| 0.2.17 | 2026-10-11 | **Provinces:** _Tibet_.<br>**Cities:** _Tibet_.<br>Also added Provinces #707 and #708 from _North China_. | 1324/3359 |
| 0.2.16 | 2026-10-10 | **Provinces:** _Khorasan_.<br>**Cities:** _Khorasan_.<br>Also added Province #2078 from _Hindustan_. | 1295/3359 |
| 0.2.15 | 2026-10-09 | **Provinces:** _Persia_, _Caspian Sea_.<br>**Cities:** _Persia_.<br>Added missing IDs for some wastelands, cleaned unnecessary geometries and errors.<br>For the province map (`Region Progress.png`), lake colors switched to white for better visibility against wastelands. | 1255/3359 |
| 0.2.14 | 2026-10-08 | **Provinces:** _Mashriq_.<br>**Cities:** _Mashriq_.<br>Corrected city ID 4121 (was wrong). | 1199/3359 |
| 0.2.13 | 2026-10-06 | **Provinces:** _Japan_.<br>**Cities:** _Japan_. | 1168/3359 |
| 0.2.12 | 2026-10-05 | **Provinces:** _Korea_.<br>**Cities:** _Korea_. | 1120/3359 |
| 0.2.11 | 2026-10-03 | **Provinces:** _Manchuria_.<br>**Cities:** _Manchuria_.<br>Reviewed `provinces.ods` to correct old mistakes. | 1099/3359 |
| 0.2.10 | 2026-09-30 | **Provinces:** _Mongolia_.<br>**Cities:** _Mongolia_. | 1053/3359 |
| 0.2.9 | 2026-09-25| **Provinces:** _Central Asia_.<br>**Cities:** _Central Asia_.<br>Corrected geometry errors in western Europe.<br>Added conditional formatting to `provinces.ods` for a clearer view of what is done/to do ; added fields _capital_status_ and _province_status_ to follow progress. |	991/3359 |
| 0.2.8 | 2026-09-10 | **Provinces:** _Caucasus_.<br>**Cities:** _Caucasus_. | 925/3359 |
| 0.2.7 | 2026-09-08 | **Provinces:** _Anatolia_.<br>**Cities:** _Anatolia_.<br>Renamed main file to `Europa_Projected_Scale_Geodata.qgz`<br>Corrected Greenland PROVID and merged neighbouring islands.<br>Added `Regions Progress.png` to show progress. | 895/3359 |
| 0.2.6b | 2026-09-04 | **Provinces:** : _West Siberia_. | 815/3359 |
| 0.2.6a | 2026-09-03 | **Cities:** Part of _West Siberia_. Now using the help of the "Dynamic Province Names" mod to get different city names when the original isn't available.<br>Converted `provinces.xlsx` to `provinces.ods` for usage of LibreOffice.| 774/3359 |
| 0.2.6  | 2026-08-31 | **Provinces:** _Ural_.<br>**Cities:** _Ural_. (some provinces without cities due to unrealistic city names)| 774/3359 |
| 0.2.5  | 2026-08-26 | **Provinces:** _Russia_, _Pontic Steppe_ (had to make weird shapes, far from the game provinces, to follow the cities locations).<br>**Cities:** _Pontic Steppe_| 739/3359 |
| 0.2.4b | 2026-08-18 | README.md written | 697/3359 |
| 0.2.4a | 2026-08-17 | **Provinces:** Part of _Russia_.<br>**Cities:** _Russia_. | 697/3359 |
| 0.2.3b | 2026-08-15 | **Provinces:** _Ruthenia_.<br>**Cities:** _South Germany_, _Italy_ (now up to date).<br>Added `my_run_XXX` layer. | 677/3359 |
| 0.2.3a | 2026-07-31 | **Cities:** _Ruthenia_. | 636/3359                    |
| 0.2.2 | 2026-07-29 | **Provinces:** _Poland_.<br>**Cities:** Additional entries.<br>Added hexadecimal colors to files. | 634/3359 |
| 0.2.1 | 2026-07-22 | **Provinces:** _Carpathia_ (remaining).<br>**Cities:** _North Germany_. | 603/3359 |
| 0.1.4 | 2026-07-20 | **Provinces:** _Balkans_, _Wallachia_, _Moldova_. | 581/3359 |
| 0.1.3 | 2026-07-17 | **Provinces:** Baltic.<br>Added `provinces.bmp` with reference points. | 523/3359 |
| 0.1.2 | 2026-07-10 | **Provinces:** _Scandinavia_, _France_, _Iberia_, _Britain_, _Italy_, _Low Countries_, _North Germany_, _South Germany_. | 515/3359 |
| 0.1.1 | 2026-07-08 | **Initial upload.**<br>Provinces: Greenland and Iceland.<br>Added trade goods pictures. | 005/3359 |
