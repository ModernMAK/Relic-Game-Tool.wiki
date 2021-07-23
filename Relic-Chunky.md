A File Format for Game Assets.

# Header Layout
| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 0 | 11 | 12 | Magic Word | 'Relic Chunky' | String (ascii)  | |
| 12 | 15 | 4 | Line End | '\r\n\x1a\0' | String (ascii) | Four different terminal characters. | 
| 16 | 19 | 4 | Major Version? | '1' | UInt32 | An assumption, have yet to check if it's always 1. It may also not be the Major Version, but it would make sense to have a version field somewhere. |
| 20 | 23 | 4 | Minor Version? | '1' | UInt32 | I personally don't think this is a 'Minor' Version, unless its the version of the 'WHM'/'RSH'/etc writer. |

# Chunk
| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 0 | 3 | 4 | Type | 'FOLD' or 'DATA' | String (ascii) | |
| 4 | 7 | 4 | Id | N\A | String (ascii) | AKA The Subtype of the chunk. |
| 8 | 11 | 4 | Version | N\A | String (ascii) | |
| 12 | 15 | 4 | Chunk Size | N\A | Int32 | For Brevity; 'Cx' |
| 16 | 19 | 4 | Name Size | N\A | Int32 | For Brevity; 'Nx' |
| 20 | 19 +Nx | Nx | Name | N\A | String (ascii) | |
| 20 +NX | 19 +Nx + Cx | Cx | Data | N\A | Bytes | |

## Data Chunks
Type is 'DATA'

Data chunks can be read as is

## Folder Chunks 
Type is 'FOLD'

Folder chunks 'Data' contains additional Chunks.
