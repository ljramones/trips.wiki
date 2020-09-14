# Star Data Table
### The following table describes the available fields in the primary database holding stellar objects. It is possible that at some future date there may be other tables available to hold user-defined data, but that is NOT guaranteed, nor is there an expected data for availability. 

#### This model is correct as of version 0.53

| Name          | Type     | Description |
| ------------- | -------- | ----------------------------------------------------------|
| ID            | UUID *   | Unique id of object |
| dataSetName   | String * | Text name of this dataset. Field relates to dataSetName in the [Dataset table](https://github.com/ljramones/trips/wiki/Dataset-table). |
| displayName   | String * | name to use for display. Should be unique. |
| notes         | String   | freeform notes field |
| source        | String   | Catalog or other source for this object |
| catalogIdList | String   | List of alternate ID's for object from multiple catalogs |
|               |          | **Cartesion position in LY. Heliocentric (Sol at 0,0,0), Epoch J2000.0** |
| x             | Double*  | X position, X axis is a line from Sol to the galactic center at that J Date |
| y             | Double*  | Y position, Y axis is perpendicular, through sol, and oriented so that the X and Y axis define the plane of the earth’s orbit |
| z             | Double*  | Z position, Z axis is through Sol at right angles to the XY plane |
| radius        | Double   | Radius of the stellar object in Sol diameters |
| ra            | Double   | Right ascension in HHMMSSS | 
| pmra          | Double   | Proper Motion in RA direction in milli-arcseconds per year | 
| declination   | Double   | Declination in DDMMSS | 
| pmdec         | Double   | Proper Motion in Dec direction in  milli-arcseconds per year | 
| dec_deg       | Double   | Declination in decimal degrees | 
| rs_cdeg       | Double   | Right ascension in decimal degrees | 
| parallax      | Double   | Parallax in milli-arc-seconds |
| distance      | Double   | Distance from Sol in LY |
| radialVelocity | Double  | Radial velocity from Sol in km/year | 
| spectralClass | String * | Should start with one of OBAFGKMLTY*.  Some sources put lower case letter in front. We want to strip those. Entrys like G3v are acceptable, dM1.5 for a red dwarf are not. Some catalogs may provide only the character * to indicate it's a star, nothing more known. |
| orthoSpectralClass | String | One character field, the "main" spectral class. Used for query, auto derived from Spectral Class Must be one of OBAFGKMLTY*. |
| temperature   | Double   | Surface temperature of star in Kelvin |
| realStar      | Boolean* | Is this a real star? or is it fictional? | 
| bprp          | Double   | Gaia magnitude in the bprp band - crudely "red" |
| bpg           | Double   | Gaia magnitude in the bpg band - crudely "blue" | 
| grp           | Double   | Gaia magnitude in the grp band - crudely "green" |
| luminosity    | Double   | Visual Luminosity in watts/meter^2 |
| magu          | Double   | Magnitude in the astronomic "U" band |
| magb          | Double   | Magnitude in the astronomic "B" band |
| magv          | Double   | Magnitude in the astronomic "V" band |
| magr          | Double   | Magnitude in the astronomic "R" band |
| magi          | Double   | Magnitude in the astronomic "I" band |
|               |          | **The following fields are to support fiction writing or gaming and are not part of real world astrographic data**. |
| other         | Boolean  | arbitrary yes/no for whatever user wants "other" to mean | 
| anomaly       | Boolean  | arbitrary yes/no for whatever user wants "anomaly" to mean | 
| polity        | String   | Polity this system belongs to. Defined by user |
| worldType     | String   | Type of world -- defined by user |
| fuelType      | String   | Type of fuel available -- defined by user |
| portType      | String   | Type of port -- defined by user |
| populationType | String  | System population  -- defined by user, not nessesarily numberic, could be "Large, Small, etc. |
| techType      | String   | Type of tech -- defined by user, assumed to be Mech, Bio, Ag, etc. |
| productType   | String   | Type of product produced by system -- defined by user |
| milSpaceType  | String   | Type of spaceborn military -- defined by user |
| milPlanType   | String   | Type of planet born military -- defined by user |
| miscText1     | String   | for user custom use in future versions |
| miscText2     | String   | for user custom use in future versions |
| miscText3     | String   | for user custom use in future versions |
| miscText4     | String   | for user custom use in future versions |
| miscText5     | String   | for user custom use in future versions |
| miscNum1      | Double   | for user custom use in future versions | 
| miscNum2      | Double   | for user custom use in future versions | 
| miscNum3      | Double   | for user custom use in future versions | 
| miscNum4      | Double   | for user custom use in future versions | 
| miscNum5      | Double   | for user custom use in future versions | 

**Note:** Not all objects have entries in every field.  Fields with a * in the type column are required for the program to work.  Anything else can be null. 

The following fields were dropped in the version shown.

| version | name | Type | Description | Reason | 
| ------- | ---- | ---- | ----------- | ------ |
| 0.53 | redColor      | Double   | red portion of the star color  | Was used for display, not looked up at display time. |
| 0.53 | greenColor    | Double   | green portion of the star color  | Was used for display, not looked up at display time. | 
| 0.53 | blueColor     | Double   | blue portion of the star color  |  Was used for display, not looked up at display time. |





