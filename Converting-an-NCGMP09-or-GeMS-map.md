## Converting an NCGMP09 or GeMS map to a Macrostrat compatible format

### Introduction
The USGS GeMS and NCGMP09 formats are distributed as ESRI File Geodatabases that contain a variety of tables. Macrostrat is principally interested (i.e., required) in the information within the `MapUnitPolys` and `DescriptionOfMapUnits` tables, with secondary interest (i.e., optional) in the `ContactsAndFault`, `OrientationPoints`, `Stations`, and `Glossary` tables.

A geologic map in Macrostrat consists of the following information: 

#### Polygons (Required)
+ [Polygons General Instructions](#polygons-general-instructions)
+ [Unit Names](#unit-names)
+ [Geologic Intervals](#geologic-intervals)
+ [Unit Descriptions](#unit-descriptions)
+ [~~Unit Lithologies and Environments~~](#unit-lithologies-and-environments) (Note: This is optional)

#### Lines (Optional)
+ [Lines General Instructions](#lines-general-instructions)
+ [Line Types](#line-types)

#### Points (Optional)
+ [Points General Instructions](#points-general-instructions)
+ [Point Attributes](#point-attributes)

#### GIS Formats
+ [Accepted GIS Formats](#accepted-gis-formats)

## Polygons General Instructions
The final polygon table should have the following fields. Most of the information from these fields can be found by making a left-join of the `MapUnitPolys` and `DescriptionOfMapUnits` tables.

#### Example of making a left-join in POSTGIS/SQL

````SQL
CREATE TABLE macrostrat_polys AS 
SELECT * FROM mapunitpolys AS A 
LEFT JOIN descriptionfmapunits AS B ON A.labels = B.labels
````

#### Example of making a left-join in Python

````python
import arcpy
arcpy.AddJoin_management("MapUnitPolys", "labels", "DescriptionofMapUnits", "labels")
arcpy.CopyFeatures_management( "macrostrat_polys", "macrostrat_polys.json")
````

#### Final Table
[name](#unit-names) | [strat_name](#unit-names) | [t_interval](#geologic-intervals) | [b_interval](#geologic-intervals) | [liths](#unit-lithologies) | [description](#unit-descriptions) | [comments](#unit-descriptions) | geom
---- | --- | --- | --- | --- | ---- | ---- | ----
Lexington Limestone | Lexington Limestone Formation | Edenian | Kirkfieldian | limestone; shale | Text description from the .gdb | Text Description from PDF report *if different* from .gdb | A WKB or WKT geometry

### Unit Names
Macrostrat has two separate conceptions of a unit name: `name` and `strat_name`.

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`name` | `DescriptionOfMapUnits::Name` | "Chemehuevi Formation, gravel unit, sand facies"; Pleistocene Alluvium"

The 'name' field is a relatively unrestricted field with almost no limitations or standards attached. This is by design to give geologists the freedom to describe/name their units according to their own conscience. The only limitation is that age should not be part of the name UNLESS if it is a generic unit name - e.g., Pleistocene Alluvium, Holocene River Deposits. Named units should NOT have an age attached - e.g., Lexington Limestone ~~(Ordovician)~~, ~~Lower Silurian~~Crab Orchard Group.

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`strat_name` | `DescriptionOfMapUnits::Name` | "Chemehuevi Formation, gravel unit, sand facies" -> Chemehuevi Formation"

The `strat_name` field is a formal field that is validated against the lexicon of recognized unit names in the Macrostrat Database. This lexicon comes from a variety of sources - e.g., the [U.S.G.S. Lexicon](https://ngmdb.usgs.gov/Geolex/search). You can find the list of currently recognized Macrostrat stratigraphic names at https://macrostrat.org/api/v2/defs/strat_names?all or as a [CSV](https://macrostrat.org/api/v2/defs/strat_names?all&format=csv)

If your unit name is not currently recognized by Macrostrat, you will have to submit a new unit name (see [Submitting New Strat Names]()). Please note that all strat names need to be attached to a citable (i.e., published), peer-reviewed reference. Multiple strat_names can be given (;-delimited), but all strat_names must be recognized by Macrostrat. You can leave the strat_name field blank if the unit being described is NOT a formal unit - e.g., sediment, undivided; Pleistocene Alluvium; Cretaceous Volcanics.

### Geologic Ages
Macrostrat expresses all of its ages as `t_interval` (top interval) and `b_interval` (bottom_interval). Despite the names, these ages are chronostratigraphic rather than lithostratigraphic - i.e., top interval is always the youngest interval and bottom interval is always the oldest interval, ***even if the bed is overturned***.

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`t_interval` | `DescriptionOfMapUnits::Age` | "Pleistocene -> Pleistocene"; "Cretaceous - Eocene" -> "Eocene"
`b_interval` | `DescriptionOfMapUnits::Age` | "Pleistocene -> Pleistocene"; "Cretaceous - Eocene" -> "Cretaceous"

All geologic ages need to come from officially recognized geologic timescales - e.g., the International Commission for Stratigraphy. You can find a comprehensive list of recognized geologic time intervals at https://macrostrat.org/api/v2/defs/intervals?all or as a [CSV](https://macrostrat.org/api/v2/defs/intervals?all&format=csv)

### Unit Lithologies and Environments
A list of accepted Macrostrat lithology vocabularies can be found at https://macrostrat.org/api/v2/defs/lithologies?all or as a [CSV](https://macrostrat.org/api/v2/defs/lithologies?all&format=csv). A list of accepted environments (genetic lithologies) can be found at https://macrostrat.org/api/v2/defs/environments?all or as a [CSV](https://macrostrat.org/api/v2/defs/environments?all&format=csv)

Macrostrat will automatically index the occurrence of these vocabularies from the Description, GeneralLithology, and IGS_Lithology fields of the GeMS format and no additional work is needed. The only situation where additional lithology information should be added is if it is contained in a separate PDF description.

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`lith` | `DescriptionOfMapUnits::IGS_Lithology` and `DescriptionOfMapUnits::Description`| rhyolite; dacite; tonalite
`environ` | `DescriptionOfMapUnits::GeneralLithology and `DescriptionOfMapUnits::Description` | alluvial Fan; marine indet.; glacial indet.

### Unit Descriptions
Unit descriptions for Macrostrat maps must be fully embedded in the attribute tables. There are two potential locations where unit descriptions may be held in NCGMP09 and GeMS geologic maps: 1) in the DescriptionOfMapUnits table or 2) in a separate PDF or text report.

The former should go in the `descrip` field and the latter should go in the `comments` field. If there is no description of units included in the DescriptionOfMapUnits table, but there is a map unit description in a separate PDF or text report, then that information should go into the `descrip` field. 

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`descrip` | `DescriptionOfMapUnits::Description` **OR** from non-gdb text report | Coarse, feldspathic and lithic volcanic allochthonous conglomerate and sandstone, with minor bedded siltstone/mudstone.
`comments` | from non-gdb text report | Basement (Eastern Province) sedimentary rocks. Age based on absolute age calculated from stratigraphic age range

## Lines General Instructions
The final lines table should have the following fields. Most of the information from these fields can be found by making a left-join of the `ContactsAndFaults` and `Glossary` tables.

#### Final Lines Table
name | type | direction | descrip | new_type | new_direction | geom
---- | --- | --- | --- | --- | ---- | ---- 
Abbott Walker Anticline | Plunging Anticline | plunging SSW_NNE | Anticline, upright, plunging | anticline | plunging | WKB or WKT geometry
Acaena Fault | fault | NULL | inactive, location accurate, secondary motion: unknown | fault | NULL | WKB or WKT
Alpine Fault | dextral fault | NULL | active, location concealed; secondary motion: unknown | strike-slip fault | right-lateral | WKB or WKT

### Line Types
Macrostrat uses a similar type system to GeMS and NCGMP09. Each line is assigned a type with a description. Macrostrat also separates out the `direction` of a feature (e.g., the direction of plunge or dip), but there is no direct analogue of this field in the ContactsAndFaults table. 

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`name` | `Glossary::Term` | contact* 
`type` | `Glossary::Term` | contact
`direction` | no analogue | dipping W**
`descrip` | `Glossary::Definition` | Very general concept representing any kind of surface separating two geologic units.
* `name` will be the same as `type`
** `direction` is often expressed as abbreviation - e.g., West = W, East-Southeast = ESE

Macrostrat also uses its own list of simplified line types in the `new_type` and `new_direction` fields. The list of accepted types can be found [here](https://github.com/UW-Macrostrat/burwell-processing/blob/master/lines.md). You will have to manually identify the best Macrostrat analogue to the original type provided in the .gdb. If you cannot find any reasonable equivalents from the available list, then this field should be left blank.

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`new_type` | no analogue | dextral fault -> strike-slip fault 
`new_direction` | no analogue` | right-lateral

## Points General Instructions
Macrostrat and its partners do not currently utilize point data, but Macrostrat does store it for potential use in the future. We recommend submitting point data if you have it. The point table should have the following fields. 

#### Final Points Table
strike | dip | dip_dir | point_type | certainty | comments | geom | orig_id
---- | --- | --- | --- | --- | ---- | ---- | ----
249 | 50 | 339 | axial plane | NULL | isoclinal axial plane of fold - showing strike and dip | WKB or WKT geometry | AA-32
0 | 0 | NULL | bedding | | horizontal bedding | WKB or WKT | 3189

### Point Attributes
The Macrostrat points system is fairly similar to GeMS. The key fields are direct analogues of Glossary and OrientationPoints fields.

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`point_type` | `Glossary::Term` | bedding
`comments` | `Glossary::Definition` | Inclined bedding - Showing strike and dip
`certainty` | `OrientationPoints::IdentityConfidence` | accurate
`strike` | `OrientationPoints::Azimuth` | 110
`dip` | `OrientationPoints::Inclination` | 90
`dip_dir` | no analogue | 243
`orig_id` | `Stations::StationID` or `Stations::FieldSampleID` or `OrientationPoints::StationID`| 1342

## Accepted GIS Formats
Macrostrat can, in principle, work with any OGR compliant vector format (https://www.gdal.org/ogr_formats.html). We are fond of GeoJSON, but can work with any commonly accepted format. Our only caution is that **ESRI Shapefiles have hard-coded character limits** for both field names and cells, which may lead to lost information when text is prematurely truncated.