## Converting an NCGMP09 or GeMS map to a Macrostrat compatible format

### Introduction
The USGS GeMS and NCGMP09 formats are distributed as ESRI File Geodatabases that contain a variety of tables. Macrostrat is principally interested (i.e., required) in the information within the `MapUnitPolys` and `DescriptionOfMapUnits` tables, with secondary interest (i.e., optional) in the `ContactsAndFault`, `OrientationPoints`, `Stations`, and `Glossary` tables.

A geologic map in Macrostrat requires the following information
+ [Unit Names](#unit-names)
+ Geologic Ages


### Unit Names
Macrostrat has two separate conceptions of a unit name: `name` and `strat_name`.

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`name` | `DescriptionOfMapUnits::Name` | "Chemehuevi Formation, gravel unit, sand facies"; Pleistocene Alluvium"

The 'name' field is a relatively unrestricted field with almost no limitations or standards attached. This is by design to give geologists the freedom to describe/name their units according to their own conscience. The only limitation has to do with age information. Age information should only be incorporated into the name of unit if that unit is a generic unit types - e.g., Pleistocene Alluvium, Holocene River Deposits. Named units should NOT have the age attached - e.g., Lexington Limestone ~~(Ordovician)~~, ~~Lower Silurian~~Crab Orchard Group.

Macrostrat field | GeMS analogue | Examples
----- | ----- | -----
`strat_name` | `DescriptionOfMapUnits::Name` | "Chemehuevi Formation, gravel unit, sand facies" -> Chemehuevi Formation"

The `strat_name` field is a formal field that is validated against the lexicon of recognized unit names in the Macrostrat Database. This lexicon comes from a variety of sources - e.g., the [U.S.G.S. Lexicon](https://ngmdb.usgs.gov/Geolex/search). You can find the list of recognized Macrostrat names at https://macrostrat.org/api/v2/defs/strat_names?all.

**The Macrostrat database will algorithmically populate this field, and you can leave it blank**. However, you may wish to check to see if all names used in your geologic map are recognized by Macrostrat. If you have a name that is not currenlty validated, you can submit a new unit name [here]().