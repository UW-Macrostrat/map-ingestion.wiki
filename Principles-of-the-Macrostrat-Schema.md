# Macrostrat Geologic Map Schema

[Introduction](#introduction)  
[Motivation](#motivation)  
[Vocabularies](#vocabularies)  
[Data formats and storage](#data-formats-and-storage)  
[Data Specification](#gis-data-spec)
  + [Summmary](#gis-data-spec)
  + [Units](#units)
  + [Lines](#lines)  
  + [Points]()  

[In Defense of More Rigid Standards](#in-defense-of-more-rigid-standards)  
[Example Implementation](#example-implementation)
[References](#refernces)

## Introduction
Geologic maps are produced for diverse purposes by diverse organizations and individuals all over the world. The following schema, however, identifies the common attributes shared by all geologic maps, and proposes a standardized method of integrating heterogenous map products into a single, unified database. It does not seek to fully capture the intricacies and needs of every geologic mapper - instead the MGMS defines a common ground and allows individual implementations to add ancillary attributes as desired.

The primary goal of the Macrostrat Geologic Map Schema is to be a common and minimally-prescriptive method of describing bedrock and surficial geology that relies on modern entity matching procedures to allow interrogation of the surface across multiples scales and providers. This approach has only recently become feasible and cost effective with the growth of affordable on-demand computing resources, major advancements in the stability and usability of open-source Geographic Information Systems (GIS) and relational database software, and a cultural shift towards the use of techniques pioneered in data science. The reliance on algorithmic entity matching allows geologic mappers and GIS analysts to focus on the creation of high quality primary data instead of learning unfamiliar vocabularies and data formats in order to fulfill agency or federal guidelines for GIS data. **Although geologic maps have been produced with GIS for over 20 years, the focus has remained on the creation of a product suitable for consumption on paper as opposed to the native GIS environment.**

A simple example of this is the separation of GIS data from the corresponding descriptions and attributes for map units. The GIS data of geologic maps commonly contain a single attribute for each polygon, a map unit code, or the multi-letter symbol used to match a polygon to an entry in a legend. When published as a PDF or poster-sized map, this is completely sufficient, but for use as a digital product it makes it cumbersome to consume. The linking of any sort of data, whether it be an age, lithology, or verbose description of a map unit involves paging through a large PDF file to find the appropriate attributes. Doing this for up to hundreds of attributes is a time consuming task and severely limits the potential for any type of modern, machine-aided analysis of the data (e.g., geoprocessing, searching).

The Macrostrat Geologic Map Schema seeks to encourage linkages, and preservation of linkages, between GIS data and all other information known about the map units and associated geological data. This will allow algorithmic processing and interrogation of geologic maps. Individual geologic maps have limited utility, but conceiving of them as data products that can be readily linked to other maps or related datasets that share a common vocabulary has the potential to vastly expand their usefulness and return on investment.

## Motivation  
The quantification and analysis of the Earth's upper crust is fundamental to myriad questions in the geological, geographic, and biological sciences, yet any analysis that requires a broad spatial extent, high-resolution data, or a study area that crosses political boundaries will be prohibitively difficult because of the heterogenous nature of bedrock and surficial geologic maps. While the data may be heterogenous in its format, quality, and detail, nearly every geologic map shares a set of attributes that are intrinsic to geologic maps, namely age and lithology. Without these key attributes, it is difficult to call one of these maps a geologic map.  

The main difficulty lies in the delivery of these key attributes. Problems associated with heterogenous vocabularies and semantics are easily overcome with techniques ranging from simple regular expressions to sophisticated algorithms that leverage joint inference. However, these techniques cannot be applied to the data if it is cumbersome or impractical to extract it from the primary data. By thinking of the prose produced by geologic mappers as "data" and maintaining its connection to the GIS data throughout the publishing process, the doors to programmatic parsing and analysis of geologic maps is left open.

Community buy-in is a perpetual problem when it comes to the development of standards, and the geologic mapping community is no exception. Numerous standards for geologic maps have been established, and many readily admit the difficulty of such an undertaking. The introduction of the United States Geological Survey's (USGS) National National Cooperative Geologic Mapping Program 2009 (NCGMP09) geologic map standard sums it up as so:

> "In our years of work prior to defining NCGMP09, we learned that a single database design cannot (yet?) suit all purposes. This lesson has been underscored by our colleagues’ evaluations of this design. A database most suited to the needs of a field geologist will likely not address the content and cartographic requirements of a single-map database that is intended to be published and then used by geologists and nongeologists, nor the requirements of a multi-map database maintained in perpetuity by a mapping agency. We further recognize that even for one of these purposes a single design may be contentious, in part owing to varying requirements (e.g., for field systems, requirements imposed by local geology or particular hardware). We have pragmatically developed a design that should prove generally useful, recognizing that many will not find it their first and best choice. Compromise in design, without sacrificing the flexibility necessary for science-driven information management, is the path we have sought during development of this standard." - NCGMP09 p2

While NCGMP09 focuses on a common data structure and formatting for geologic maps, other formats such as the National Park Service's (NPS) GRI Geology-GIS data model include standard encodings for feature types and cartographic protocols. There are certainly large efficiencies to be gained by adopting these standards, especially within large organizations like USGS and NPS. It allows for a set of common tooling, including validation and visualization, as well as common vocabularies. Using these formats for new maps is simple once the specification is known, but the majority of available map data predates the development of these standards. By focusing only on the essential attributes of a geologic map, the Macrostrat Geologic Map Schema can act as an intermediate step that can accelerate the implementation of additional standards.

## Vocabularies
The Macrostrat Geologic Map schema does not have a controlled vocabulary. Instead, it relies on the natural language used by geologists, domain-curated repositories, and user end goals.

The allure of controlled vocabularies is obvious - if universally adopted massive amounts of manual labor and cognitive overhead would be eliminated. However, it is nearly impossible to anticipate the needs of all potential users across time and space. Instead, relying on domain-curated databases and natural language processing can help overcome these issues with a similar level of precision. For instance, if an end user is only interested in the mineral composition of stratigraphic units in a map, they could leverage a database such as Mindat (https://mindat.org) to produce a list of minerals and their variants, and search the attributes of the geologic map for these terms. Similarly, databases such as the Paleobiology Database (https://paleobiodb.org) provide an Application Programming Interface (API) that allows for the programmatic acquisition of taxonomic names and hierarchy that could be used to search geologic unit descriptions. Domain databases run by hundreds of expert volunteers such as these are much better equipped to deal with evolving vocabularies than any standards working group could home to.

Macrostrat itself attempts to aggregate similar vocabularies of varying provenances and expose them via an API for text and data mining activities, including the processing of geologic maps [Peters et al 2018]. As of writing, Macrostrat has ingested stratigraphic name lexicons from the USGS, the Geological Survey of Canada, the British Geologic Survey, the Federal Institute for Geosciences and Natural Resources of Germany, and Geoscience Australia, totally more than 45,000 individual names. Each name from each lexicon has an age and a spatial footprint that can be used to aid in entity matching and identification. For example, when a geologic map mentions the "Booker Formation", we can use Macrostrat's lexicon to identify all entities that spatially and temporally intersect the map polygon with this name. By doing so, implicit connections, such as to a nomenclatural hierarchy, are made. It also allows for easier linking linking of related data. If this connection made us aware that the "Booker Formation" is used in Colorado, but in Utah it is mapped as the "Booker Group", this relationship can be used to link an Ar40/Ar39 measurement linked to the "Booker Group" to the geologic map polygon identified by "Booker Formation". The benefit of using these sort of resources is that they more closely resemble the messy, bifurcating, and hierarchical nature of mapping and geology. There is no demand that all mappers adopt the same nomenclature, and no reason to constraint vocabulary - these can and should evolve, and a standard should not get in the way.

## Data formats and storage
The Macrostrat Geologic Map Schema is agnostic in regard to data formats so long as they are able to accurately express the original data and are interoperable with a wide range of software and systems. As such, certain formats are more appropriate than others. For example, the Shapefile [[shapefile](#shapefile)] limits text fields to 255 characters which is commonly insufficient for the verbose field descriptions associated with map units. Likewise, formats that are stored as binary data (JPEG, Microsoft Word Document) and require proprietary software or operating systems to access (Personal GeoDatabase) have a limited life in the fast moving world of software. In no scenario is it necessary to use one of these formats for geologic map data, as it can be fully expressed in even the most simple of file formats, such as Comma-Separated Values (CSV).

Anecdote about Microsoft help file???

The formats optimally suited for geologic map data are the GeoPackage [[Geopackage](#geopackage)] and the File GeoDatabase [[File Geodatabase](#file-geodatabase)] because of their ability to efficiently store and represent linked data, handle multiple geometry type layers in a single file, and are open-source and widely supported by a range of commercial and open-source software.

GeoPackage, while a relatively new file format, is based on SQLite, an SQL database that operates as a single file, which has been under active development for 18 years and is used extensively across different applications and industries. Tools are widely available, and this history and adoption suggests it will be for the foreseeable future. Additionally, it has been chosen as the default file format for QGIS 3.0, the most popular open-source desktop GIS.

Almost all geologic maps made for public consumption are produced by government agencies such as state survey's or the USGS. These agencies are deeply engrained with the Esri ecosystem of GIS products, and have massive amounts of institutional knowledge and financial investment in it. The file geodatabase is an open-source GIS data format that is able to handle relational data and multiple geometry types and is widely supported by Esri products. It is also accessible by many open-source GIS tools like QGIS and GDAL, making it an excellent choice for geologic maps.

Depending on the needs, knowledge, and available infrastructure of a geologic map-producing agency PostgreSQL is an excellent, and in some ways preferred, method of storing and distributing geologic maps. When combined with the PostGIS extension it becomes a very powerful GIS in itself, allowing for rapid on-demand analysis and processing. Data is exported from PostgreSQL as a plain text file that can be read into any other PostgreSQL database and exported to any file format supported by GDAL.

The abundance and quality of open software and standards obviates the need for distributing proprietary data, and should always be used in order to maintain compatibility and democratic access.  


## GIS data spec
The GIS data requirements for the Macrostrat Geologic Map Schema are minimal and rarely require additional processing to meet.

#### Projections and Coordinate Reference Systems
The data may come in any projection or coordinate reference system so long as it is explicitly defined.

#### Layers
The Macrostrat Geologic Map Schema declares only three layers, each corresponding to its natural geometry type:

`units` stores all geological units as Polygons or MultiPolygons. Features may intersect but may not overlap, self-overlap, or self-intersect. The layer must be topologically consistent. In the event the geologic map makes a distinction between bedrock and surficial units in a way that results in the two types intersecting, multiple `units` layers should be specified.

`lines` stores all faults, anticlines, folds, and all other non-cartographic line features as LineStrings or MultiLineStrings. It does **not** include unit contacts, cartographic boundaries, or non-geologic natural features  

`points` stores all point measurements, such as strike/dip and bedding as Points  

#### Attribute data
Attribute data for each GIS feature may be stored in a GIS layer or as a related table. For example, if the `units` layer contains 50 features with the key `Kr`, those 50 features may also include identical `age`, `lithology`, `description`, and `strat_name` attributes, or those attributes may be stored as a related table within the GeoPackage or file geodatabase. It is suggested to name attribute tables `<layer type>_attributes`, such as `units_attributes` or `lines_attributes`.


## Data types and formats
The following field names are merely suggestions for the sake of consistency, but the precise field names are unimportant so long as it is obvious what the field contains. For example, the statement of age could be in a field named `geol_age`, `age`, or any other name that contains the word `age`.   

The values of each field must be consistent. For example, if an `age` is given as "Cambrian - Ordovician", all entries in this field must follow the same convention of `<early age><space><hyphen><space><late age>`.

The attributes in geologic maps can be grouped into two main categories - **presentational** and **entity**.

**Presentational** attributes are those that are displayed to the user of the map, where as **entity** attributes are those that are used by for algorithmic entity matching. **Entity** attributes are occasionally displayed to the user, but exist primarily for internal use.


## Units
Must be valid `Polygon` or `MultiPolygon` and topologically valid (no overlaps, no self-interesections, no self-overlaps).

#### `age`
**Required**: yes  
**Data**: text  
**Type**: presentational  
**Description**: Describes the age of the unit  
**Examples**: `Silurian - (Wenlock - Ludlow)`, `Devonian`, `Mississippian (Tournaisian)`

#### `early_age`
**Required**: optional if only a single age is present in the `age` field  
**Data**: text  
**Type**: entity
Description: The maxiumum, or bottom age of a unit  
Examples: `Wenlock`, `Devonian`, `Sakmarian`  

#### `late_age`
**Required**: optional if only a single age is present in the `age` field  
**Data**: text  
**Type**: entity  
**Description**: The minimum, or top age of a unit  
**Examples**: `Ludlow`, `Devonian`, `Kugurian`  

#### `strat_name`
**Required**: yes, when available  
**Data**: text, semi-colon delimited  
**Type**: entity  
**Description**: Only the most specific stratigraphic name(s) that can be applied to a unit. The name must include a rank. For example, if a member name is known, the `strat_name` field should not include the parent formation or group name.
**Examples**: `Wonewoc Formation`, `Lone Rock Formation; Mazomanie Formation`, `Tunnel City Group`

#### `name`
**Required**: yes  
**Data**: text  
**Type**: presentational  
**Description**: A short, general descriptor of the map unit. Commonly a summary of the lithology or stratigraphic names of the unit.  
**Examples**: `Anvil Points Member of the Green River Formation`, `Offshore deposits of the Bonneville lake cycle`, `Porphyritic biotite monzogranite`, `Rhyolite of Rainbow Mountain`, `San Francisquito Formation`

#### `lithology`
**Required**: yes  
**Data**: text  
**Type**: entity  
**Description**: A list of lithologies applicable to the unit. If a major and minor lithologies are known they can be specified in the format below.  
**Examples**: `Major:: {quartzite}; Minor:: {argillite, carbonate}`, `sandstone, siltstone, mudstone, claystone, limestone`


#### `descrip`
**Required**: optional  
**Data**: text  
**Type**: presentational  
**Description**: A description of the map unit. Can be a simple description to multiple paragraphs of text. The content of this field is usually what one would find on the legend of a geologic map.  
**Examples**: `Middle calc-alkaline lava flows; 100m thick; lava flows; basalt; mixed lithologies`, `Shale, siltstone, and sandstone: Shale, light-gray to light-brown, silty, thinly to obscurely bedded; weathers to irregular pencil-like fragments.  Siltstone is similar to shale, but present in 2- to 6-inch beds; weathers to slabs.  Sandstone, light gray to white, very fine to fine-grained; in irregular beds 1 to 12 inches thick; separately mapped where 10 feet or more thick.  Contains very sparse plant fossils.  Poorly exposed, forms rounded mountaintops with sparse sandstone float.  Basal contact, generally covered, is erosional unconformity. \nSandstone, grayish-orange to light-gray to white, very fine to medium-grained, well sorted and well rounded; consists of quartz, minor muscovite, and rare accessory minerals, matrix absent, poorly cemented with silica.  Weathers yellowish orange, yellowish brown, pale brown, and grayish red purple; crumbles to loose sand.  Bedding locally even and horizontal with beds 1/4 to 6 inches thick, locally obscure with beds several feet thick.  Locally crossbedded, crossbeds 1/8 to 1 inch thick in sets 6 to 12 inches thick, dip as much as 30 degrees.  Rare conglomeratic layers contain well rounded quartz pebbles 1/8 to 1/2 inch in diameter.  Ribbed surfaces on weathered outcrop emphasize bedding, limonitic layers also appear in positive relief.  Contains very sparse plant fossils.  Lenses of sandstone and minor conglomeratic sandstone pinch out laterally into undifferentiated shale, siltstone and sandstone described above.  Well exposed, forms low cliffs and caprocks on mountaintops.  Basal contact, generally covered, is erosional unconformity.`


#### `comments`
**Required**: optional  
**Data**: text  
**Type**: presentational  
**Description**: Extended information about the map unit, or any type of relevant information that does not fit in one of the above categories. This field will often hold descriptions of map units that are common to a grouping of map units as indicated on a legend or in supplementary materials. Additionally, it can be a great place to put a URL to the original data provider's description of this unit.  
**Examples**: `Part of Baseline Sandstone (Upper? to Lower Cretaceous). White to red, fine- to medium-grained sandstone with minor lenses of conglomerate. Along with underlying Willow Tank Formation (Kw), comprises foreland basin deposits of the Sevier thrust belt in southeast Nevada. For more complete discussions, see Bohannon (1984) and Fillmore (1993). Discontinuously exposed in central part of quadrangle and in Wechech Basin beneath Tertiary deposits. Bohannon (1983) divided formation into the following members, all of which are exposed in the Lake Mead 30’ x 60’ quadrangle: (1) upper red sandstone member (Kbr) which intertongues northward with (2) Overton ConglomerateMember (Kbo) in Valley of Fire, both of which are underlain by (3) white sandstone member (Kbw), and (4) conglomerate (Kbc) at base of section in Gale Hills that underlies Kbw. K-Ar ages obtained by Carpenter and Carpenter (1987) on tuff include 96.9 ± 3.6 Ma and 95.8 ± 3.5 Ma from the white member and 93.1 ± 3.4 Ma from the red member, indicating a Cenomanian age. Baseline Sandstone is equivalent in age to Iron Springs Formation in southern Utah (Fillmore, 1993), and possibly the conglomerate of Brownstone Basin in the Muddy Mountains (Axen, 1985, Page and others, 2005).`, `Pca; Hadley Quadrangle (GQ-237) | http://kgs.uky.edu/kgsweb/PubsSearching/MoreInfo.asp?titleInput=574 | Map description and column: http://kgs.uky.edu/kgsmap/kgsgeoserver/geolDescID.asp?idType=pointID&fmcode=327CSVL&gq_num=237&map_level=24K`




## Lines
Must be valid `LineString` or `MultiLineString` and topologically valid.  

#### `name`
**Required**: optional    
**Data**: text    
**Type**: presentational  
**Description**: The name of the line, if available. Usually only used for named faults  
**Examples**: `San Andreas Fault`, `Pocky Mountain Trench Fault`  

#### `type`
**Required**: yes   
**Data**: text  
**Type**: entity  
**Description**: The type of line feature. The following values are suggested:

+ anticline
+ bed
+ dike
+ fault
+ fault zone
+ flow
+ fold
+ fracture
+ growth fault
+ landslide
+ lineament
+ marker bed
+ monocline
+ moraine
+ normal fault
+ scarp
+ shear zone
+ shoreline
+ sill
+ slide
+ slump
+ strike-slip fault
+ suture
+ syncline
+ thrust fault
+ vein
+ volcanogenic crater
+ zone

**Examples**: `normal fault`, `moraine`


#### `direction`
**Required**: optional  
**Data**: text  
**Type**: presentational  
**Description**: The direction of the fault  
**Examples**:  


#### `descrip`
**Required**: optional  
**Data**: text  
**Type**: presentational  
**Description**: A description of the line. Commonly indicates certainty, accuracy, and/or age.  
**Examples**: `Dike--Identity and existence certain, location accurate; syenite; Eocene`, `Thrust or reverse fault--Concealed`



## Points
Geologic maps are often accompanied by point data that contains measurements made in the field during map creation


#### `point_type`
**Required**: yes  
**Data**: text  
**Type**: entity  
**Description**: The type of point or measurement. The following values are suggested:

+ bedding
+ foliation
+ fault surface
+ fold axis
+ joint

**Examples**: `bedding`, `joint`


#### `strike`
**Required**: optional  
**Data**: numeric  
**Type**: presentational  
**Description**: A number between 0 and 360 that indicates the strike  
**Examples**: `353`, `47`

#### `dip`
**Required**: optional  
**Data**: numeric  
**Type**: presentational  
**Description**: A number between 0 and 90 that indicates the dip  
**Examples**: `45`, `16`

#### `certainty`
**Required**: optional  
**Data**: text   
**Type**: presentational  
**Description**: A statement about the certainty of the measurement.  
**Examples**: `dip direction non specified`

#### `comments`
**Required**: optional  
**Data**: text  
**Type**: presentational  
**Description**: Any addtional information relevant to the point that does not fit in one of the above categories  
**Examples**: `crenulation cleavage`, `foliation, vertical`



## In Defense of More Rigid Standards
It may appear as if the Macrostrat Geologic Map Schema is an anti-standard, and in some ways it is. The purpose is to recognize the reality that developing consensuses across disciplines and borders is an incredibly time-consuming and challenging issue, and a focus on fundamentals has the potential to accelerate this process. It is also a recognition that language and techniques are in a constant state of flux and attempting to freeze it at a given time is challenging at best, impractical at worst. Focusing on precision of nomenclature is an action geologic mappers and GIS analysts can take today, but it becomes almost impossible to continually revise prior work to reflect modern standards, especially given tight budget constraints. What map producers can do is ensure that all data associated with a map is machine parseable and explicitly linked in order to ensure that future users will be able to make use of it.

By ensuring the absolute minimum criteria are always met, formats and schemas for particular applications are easier to develop. Specific formats of data are of little importance so long as they are predictable, consistent, and machine readable. More rigid standards work very well on local scales such as within state or provincial geological surveys that are relatively homogenous in their mission, knowledge, and even geology. Indeed, they are very useful at such scales for end users as well, as a common data model enables more rapid aggregation and analysis.

However, this sort of wide-spread development and adaptation of standards only happens when it is required by law and funding is available for training and production, such as the Federal Geographic Data Committee (FGDC) which was established by law in the US in 1994. In the absence of such a governing body, clever methods for working with heterogenous data are needed.


## Example Implementation
Macrostrat's geologic map database is an example of what is enabled by the Macrostrat Geologic Map Schema.


## Definitions  
##### feature
A feature is a single polygon, line, or point on a geologic map  

##### layer
A layer is a set of features that share a common geometry type  

##### Map unit
A map unit is one or more features that share attributes.   

##### Scale
Scale is the ratio of the distance on a map to a distance on Earth. When discussing scale, size is meant the cartographic sense, that is in the strict fractional sense. Therefore 1:24,000 is large scale, and 1:5,000,000 is small scale.  


## References

##### NCGMP09  
https://ngmdb.usgs.gov/Info/standards/NCGMP09/  

##### NGMDB-Lite https://pubs.usgs.gov/of/2010/1335/pdf/usgs_of2010-1335_Richard.pdf  

##### NPS GRI Geology-GIS Data Model https://science.nature.nps.gov/im/inventory/geology/GeologyGISDataModel.cfm  

##### Shapefile  
https://www.esri.com/library/whitepapers/pdfs/shapefile.pdf  

##### File Geodatabase  
http://desktop.arcgis.com/en/arcmap/10.3/manage-data/administer-file-gdbs/file-geodatabases.htm  

##### GeoPackage  
http://www.opengeospatial.org/standards/geopackage    

##### Peters et al
https://eartharxiv.org/ynaxw/    
