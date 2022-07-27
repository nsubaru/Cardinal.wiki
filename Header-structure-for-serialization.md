Header structure:
|     Field name     	| Size  	| Type                       | Mandatory 	| Value     	| Remarks                                                 	|
|:-----------------:	|---------	|----------------------	     |----------------	|--------------	|----------------------------------------------------------	|
| Format label     	| 24      	| Char(UTF16LE)        	     | +              	| CARDINAL_RAW_DATA 	| Necessarily at the beginning                                   	|
| Type class         	| 1       	| Enum SerilizableType 	     | +              	|              	| Type class                                                	|
| Type name size 	| 8       	| SizeT                	     | +              	|              	| In the number of characters without zero terminator                	|
| Data size      	| 8       	| SizeT                	     | +              	|              	| Data size with header                                	|
| Type ID         	| 16            | UniversalTypeIdentificator | +              	|              	| Text name of **unmangled** type, including null terminator 	|
| Data              	| N/A     	| N/A                  	     | +              	|              	| Binary data                                             	|