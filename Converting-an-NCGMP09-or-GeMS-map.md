## Converting an NCGMP09 or GeMS map to a Macrostrat compatible format

### Introduction
The USGS GeMS and NCGMP09 formats are distributed as ESRI File Geodatabases that contain a variety of tables. Macrostrat is principally interested (i.e., required) in the information within the `MapUnitPolys` and `DescriptionOfMapUnits` tables, with secondary interest (i.e., optional) in the `ContactsAndFault`, `OrientationPoints`, `Stations`, and `Glossary` tables.

A geologic map in Macrostrat requires the following information
+ [MapUnitPolys Table Outline](#mapunitpolys)
+ [Unit Names](#unit-names)
+ [Geologic Ages](#geologic-ages)
+ [Unit Descriptions](#unit-descriptions)
+ [Unit Lithologies](#lithologies)

### MapUnitPolys Table Outline
The final polygon table should have the following fields. Most of the information from these fields can be found by making a left-join of the `MapUnitPolys` and `DescriptionOfMapUnits` tables.

#### Example in POSTGIS/SQL

````SQL
CREATE TABLE macrostrat_polys AS 
SELECT * FROM descriptionfmapunits AS A 
LEFT JOIN MapUnitPolys AS B ON A.labels = B.labels
````

#### Example in Python

````python
import pandas as pd
import geopandas as gpd
from shapely.geometry import Point
from fiona.crs import from_epsg
import fiona

df = gpd.sjoin(points, polys[['column1', 'column2', 'geometry']], how='left', op='intersects') # Here I am using intersects with left join
````

#### Final Table

name | strat_name | t_interval | b_interval | liths | description | comments | geom
---- | --- | --- | --- | --- | ---- | ---- | ----
Lexington Limestone | Lexington Limestone Formation | Edenian | Kirkfieldian | limestone; shale | Text description from GeMS DB | Text Description from PDF report *if different* from GeMS DB | A WKB or WKT geometry

### Unit Names
Macrostrat has two separate conceptions of a unit name: `name` and `strat_name`.

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`name` | `DescriptionOfMapUnits::Name` | "Chemehuevi Formation, gravel unit, sand facies"; Pleistocene Alluvium"

The 'name' field is a relatively unrestricted field with almost no limitations or standards attached. This is by design to give geologists the freedom to describe/name their units according to their own conscience. The only limitation has to do with age information. Age information should only be incorporated into the name of unit if that unit is a generic unit types - e.g., Pleistocene Alluvium, Holocene River Deposits. Named units should NOT have the age attached - e.g., Lexington Limestone ~~(Ordovician)~~, ~~Lower Silurian~~Crab Orchard Group.

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`strat_name` | `DescriptionOfMapUnits::Name` | "Chemehuevi Formation, gravel unit, sand facies" -> Chemehuevi Formation"

The `strat_name` field is a formal field that is validated against the lexicon of recognized unit names in the Macrostrat Database. This lexicon comes from a variety of sources - e.g., the [U.S.G.S. Lexicon](https://ngmdb.usgs.gov/Geolex/search). You can find the list of currently recognized Macrostrat names at https://macrostrat.org/api/v2/defs/strat_names?all.

If your unit name is not currently recognized by Macrostrat, you will have to submit a new unit name (see [Submitting New Strat Names]()). Please note that all strat names need to be attached to a citable (i.e., published), peer-reviewed reference.

### Geologic Ages
Macrostrat expresses all of its ages as `t_interval` (top interval) and `b_interval` (bottom_interval). Despite the names, these ages are chronostratigraphic rather than lithostratigraphic - i.e., top interval is always the youngest inteveral and bottom interval is always the oldest interval, ***even if the bed is overturned***.

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`t_interval` | `DescriptionOfMapUnits::Age` | "Pleistocene -> Pleistocene"; "Cretaceous - Eocene" -> "Eocene"
`b_interval` | `DescriptionOfMapUnits::Age` | "Pleistocene -> Pleistocene"; "Cretaceous - Eocene" -> "Cretaceous"

All geologic ages need to come from officially recognized geologic timescales - e.g., the International Commission for Stratigraphy. You can find a comprehensive list of recognized geologic time intervals at https://macrostrat.org/api/v2/defs/intervals?all.

### Unit Descriptions
Unit descriptions for Macrostrat maps must be fully embedded in the attribute tables. Many geologoic maps will have three separate types of unit description: Type 1) a shorter description in the `description` field of the DescriptionOfMapUnits table, Type 2) miscellaneous comments in the `comments` field of the DescriptionOfMapUnits table and Type 3) a text description of the units held in a separate PDF report. Macrostrat has a complex hierarchy of preference for which type of information should be placed in which field depending on the information available in the original map, which is detailed below

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`description` | *** | Coarse, feldspathic and lithic volcanic allochthonous conglomerate and sandstone, with minor bedded siltstone/mudstone.
`comments` | *** | Basement (Eastern Province) sedimentary rocks. Age based on absolute age calculated from stratigraphic age range

#### description field
The description field should ideally include all text information from the `Description` field of the MapUnitDescriptions table (Type 1). If, however, the `MapUnitDescriptions::Description` field is blank, and the description is *instead* included in a separate PDF report (Type 3) then those descriptions should be used. **Maps without any unit descriptions are inadmissible.**

#### comments field
If the `description` field is filled out with information from the `MapUnitDescriptions::Description` field of the GeMS database (Type 1), then any **new** information contained in a separate report (Type 3) should be placed in the `comments` field. 

If no new information is included in the separate text report or if no text report exists, then the `comments` field can be left blank OR filled with information from the `MapUnitDescriptoins:Comments` field of the geodatabase (Type 2).

Importantly, if Type 3 information is placed in the `comments` field, then Type 2 information is not included.

 


