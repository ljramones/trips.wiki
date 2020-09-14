## Dataset Descriptor 

This table has one entry for each named dataset you have created in TRIPS. 

| name          | type    | description   |
| ------------- | ------- | ------------- |
| dataSetName   | string  | Unique name for this dataset. Relates to the dataSetName in the Stars table. |
| filePath      | string  | Where we got this data set from |
| fileCreator   | string  | Name of file creator |
| fileOriginalDate | long | yyyy-mm-dd date of creation of this dataset |
| fileNotes     | string  | notes about this data set |
| datasetType   | string  | type of file that was imported i.e. CHV, GaiaCsv, etc. |
| numberStars   | long    | Number of stars in this dataset |
| distanceRange | double  | Max radius of this dataset |
| numberRoutes  | integer | Number of routes stored in this dataset |
| themeStr      | string(Blob)  | Theme for this set. (Colors, etc) **Structure not yet documented.** |
| astrographicDataList | string (Blob) | A container holding all the UUIDs of the objects in the stars table that belong to this data set. |
| routesStr | string (blob) | an object describing routes See structure below |
| customDataDefsStr | string (blob) | a set of custom data definitions **Structure not yet documented** |
| customDataValuesStr| string (blob) | a set of custom data values **Structure not yet documented** |

### The Route information stored in the routeStr is saved as a JSON object with the following information: 

#### RouteStr object 
| name          | type       | description   |
| -------------- | --------- | ------------- |
| numberOfRoutes | integer   | how many routes stored in this object 
| routeStr       | ArrayList | An array of Route objects as below |

### Route Object 
| name          | type      | description   |
| ------------- | --------- | ------------- |
| routeName     | string    | Name of this route |
| routeType     | uuid      | Back up in the theme, we made an array of route types.  Each route has to be of some type |
| routeStars    | ArrayList | List of UUID's that are the stars in the route |
| routeNotes    | string    | Notes for this route |
| routeColor    | string    | Hex color of this route |
| startingStar  | string    | starting star for this route | 





