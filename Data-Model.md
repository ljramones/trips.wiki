# Astrographic Data model

| Name | Type | Description |
| -------------- | -------- | ----------------------------------------------------------|
| ID | UUID | Unique id of object |
| DataSetName | String | Text name of object guaranteed to be unique |
| displayName | String | name to use for display |
| notes | String | freeform notes field |
| source | String | Catalog or other source for this object |
| catalogIdList | String | List of alternate ID's for object from multiple catalogs |
| - | - | Cartesion position in LY. Heliocentric (Sol at 0,0,0), Epoch J2000.0 |
| x | Double | X position, X axis is a line from Sol to the galactic center at that J Date |
| y | Double | Y position, y axis is perpendicular, through the sun, and oriented so that the X and Y axis define the plane of the earth’s orbit |
| z | Double | Z position,Z axis is through Sol at right angles to the XY plane |
| radius | Double | Radius of the stellar object in Sol diameters |
| ra | Double | Right ascension in decimal degrees | 
| pmra | Double | Proper Motion in RA direction in milli-arcseconds per year | 
| declination | Double | Declination in decimal degrees | 
| pmdec | Double | Proper Motion in Dec direction in  milli-arcseconds per year | 
