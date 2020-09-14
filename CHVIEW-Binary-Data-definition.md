### the following is derived from the CHV binary file format specification at http://members.nova.org/~sol/chview/chvb.htm 

This document notes differences between the theoretical format and actual data from CHV data sets we have copies of. 

As the internal format of ChView is object based, the data file is comprised of serialised objects. Each fundamental data type has its own representation on disk.

* Integers: are saved as 2 byte bitfields plus 00 (NUL) 
* Booleans are stored as integers... 0 or 1 and so require three bytes.
* Longs: are saved as 4 byte bitfields.
* Strings: are saved a a 1 byte length determinator followed by that many bytes of data. This does not include the null terminator. 
    * If the string is longer than 254 then characters then the length byte contains FF with the two bytes following containing the actual length.
* Floats: are unusual. They are stored as string representations.
    * This is done because most of the floating point numbers we wish to store are nice rounded numbers. It is more efficient to store them as strings than 8-byte floating point values. 
* Colorref: this is a Windows RGB value. It is promoted to a long and saved as that.
* LogFont: a binary representation of the Windows structure.  _NB: I have **no** idea what this means. --RB_

#### File Structure: 
##### Preamble:
This area stores overall information for the data file.

| Field | Type | Description |
| ----- | ---- | ----------- |
| version number | long | This is supposed to be the CHV version and should always be #00000101 stored as 01 01 00 00 |
| Grid |int |Display grid or not 1 or 0 so 01 00  or   00 00 |
| GridSize |double |Granularity of grid BUT floats are stored as strings, so it's one-byte for the string length, then the ascii characters of the grid granularity  Example:  01 35 for 5 LY |
| Link |int |Display Links or not Two byte int so 00 01 00 or 00 00  |
| LinkNumbers |int |Display Link Numbers or not -- another boolean int 01 00 or 00 00 |
| LinkSize1 |double |Size of each link gradation. Ascii float. Number of char, ascii value, example 02 31 30 is "10" | 
| LinkSize2 |double |Size of each link gradation | 
| LinkSize3 |double |Size of each link gradation | 
| LinkSize4 |double |Size of each link gradation | 
| StarName |int |Display Star Names or not
| Radius |double |View Radius |
| Scale |int |Display Scope or not  Binary 1 or 0 |
| GridStyle |int |Style of grid lines solid, dashed, etc. predefined so 0, 1, 2 |
| LinkStyle1 |int |Style of link lines for route 1 should be 0, 1, 2 3 |
| LinkStyle2 |int |Style of link lines for route 2 |
| LinkStyle3 |int |Style of link lines for route 3 | 
| StemStyle |int |Style of stems should be 0, 1, 2, 3 |
| StarOutline |int |Display star outline or not Binary 1 or 0 |
| RouteDisp |int |Display routes or not Binary 1 or 0 |
| Dummy x 8 |long |Reserved 8 "long" fields, should probably be NUL for now for all bytes. |
| OColour | Colorref | Colour of spectral type O stars, whatever a colorref is... |
| BColour |Colorref |
| AColour |Colorref |
| FColour |Colorref |
| GColour |Colorref |
| KColour |Colorref |
| MColour |Colorref |
| XColour |Colorref |
| BackColour |Colorref |Colour of background
| TextColour |Colorref |Colour of text
| LinkNumColour |Colorref |Colour of link numbers
| LinkColour x 3 |Colorref |Colour of link gradations
| GridColour |Colorref |Colour of grid
| StemColour |Colorref |Colour of stems
| ORad |int |Radius of spectral class O stars
| BRad |int |
| ARad |int |
| FRad |int |
| GRad |int |
| KRad |int |
| MRad |int |
| XRad |int |
| DwarfRad |int |
| GiantRad |int |
| SuperGiantRad |int |
| CentreOrds x 3 |double |Galactic coordinates of centre
| theta |double |Rotational position
| phi |double |
| rho |double |
| tscale |double |Angular scales
| pscale |double |
| rscale |double |
| xscale |double |Display scales
| yscale |double |
| GroupLabel x 4 |string |Names of groups
| DisplayGroup x 4 |int |Display each group or not
| RouteLabel \ |string |Name of Route label
| RouteColour x 4 |colorref |Colour of Route
| RouteStyle / |int |Style of Route lines
| LinkF |logfont |Link Number font
| NameF |logfont |StarName font
| UNameF |logfont |Unused font


#### Star Data:

First is a long containing the number of star objects that follow. Each object consists of the following: 

| Field | Type | Description |
| ----- | ---- | ----------- |
| cjcName |string |Proper Name of Place
| starName |string |Official name of star
| dToEarth |double |Distance to earth
| Spectra |string |Spectra
| Mass |double |Collapsed mass
| ActualMass |double |Uncollapsed mass
| ords[0] |double |Galactic coordinates
| ords[1] |double |
| ords[2] |double |
| Constellation |string |Constellation
| Comment |string |Comment
| Selected |int |Selected or not
| index |int |Index in file
| Group |int |Group of star



There is a single byte indicating if there is a subsidiary star orbiting this one. If so this entire data structure repeats (recursively).

Lastly we record the links. First is a integer value indicating the number of following links. Each link is then represented by a integer containing the type of link and a string containing the starName of the destination.

Postamble:

This contains only a string giving general comments on the entire file.
