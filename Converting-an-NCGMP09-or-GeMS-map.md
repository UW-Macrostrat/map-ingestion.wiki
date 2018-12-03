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
Lexington Limestone | Lexington Limestone Formation | Edenian | Kirkfieldian | limestone; shale | Text description from the .gdb | Text Description from PDF report *if different* from .gdb | A WKB or WKT geometry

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

### Unit Lithologies
Explicitly listed lithologies are a key feature of the Macrostrat database. Maps that do not report any liths are **inadmissible**. A list of accepted lithologies can be found at https://macrostrat.org/api/v2/defs/lithologies?all.

This should be as complete of a list as possible and may include information taken from any source associated with the published geologic map - e.g., the text report, the .gdb attribute tables.

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`lith` | *** | rhyolite; dacite; tonalite

### Unit Descriptions
Unit descriptions for Macrostrat maps must be fully embedded in the attribute tables. There are two potential locations where unit descriptions may be held in NCGMP09 and GeMS geologic maps: 1) in the DescriptionOfMapUnits table or 2) in a separate PDF or text report.

The former should go in the `descrip` field and the latter should go in the `comments` field. If there is no description of units included in the DescriptionOfMapUnits table, but there is a map unit description in a separate PDF or text report, then that information should go into the `descrip` field. 

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`descrip` | DescriptionOfMapUnits::Description **OR** from non-gdb text report | Coarse, feldspathic and lithic volcanic allochthonous conglomerate and sandstone, with minor bedded siltstone/mudstone.
`comments` | from non-gdb text report | Basement (Eastern Province) sedimentary rocks. Age based on absolute age calculated from stratigraphic age range