The container for most-all Dawn Of War assets.

# Header Layout
| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 0 | 7 | 8 | Magic Word | '_ARCHIVE' | String (ascii)  | |
| 8 | 11 | 4 | Version | '2'/'5' | UInt32 | All DOW I archives use Version '2' (Tested using Steam's SoulStorm installation)<br/>DOW II - Retribution uses '5'.<br/>According to Corsix there are 5.1 and 4.1 versions? Which means this is actually two UInt16's or that 4/5 have an extra Int32 following this value? My money is on the first case. But I don't have a way of confirming |
| 12 | 27 | 16 | ??? | ??? | Bytes | I suspect this is a block of 4 Int32s but I don't know what they mean. Based on the SGAv4->v5 converter mentioning MD5 hashes. I'm pretty sure that's exactly what these are. |
| 28 | 155 | 128 | Name | N\A | String (utf-16-le) | This means the archive's name is limited to 64 (2-byte) characters. |
| 156 | 171 | 16 | ??? | ???| Bytes | I assume this is another block of 4 Int32s. Likely a second MD5 hash. |
| 172 | 175 | 4 | Data Block Relative Position | N\A | UInt32 | Personally, I feel like this is supposed to be a 'Sub-Header Size' to allow the Sub Header to be read in, but the descriptor layout seems to be static, so ???. Could also be a 'checksum' of sorts; if the Relative and Absolute don't match then the archive shouldn't be valid?<br/> Following a stupid simple test, that wouldn't make sense, as in version 2; this value is always 180 less than the absolute. Meaning it can't represent a size (it would be too much of a coincidence for the size to always be 180 less). But in v5 this value is wildly different, meaning it could be the size? |
| 176 | 179 | 4 | Data Block Absolute Position | N\A | UInt32 | For brevity 'Data_Pos' |


# Sub-Header Layout
| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 180 | 181 | 2 | Description Block Offset | N\A | UInt16 | For brevity 'Desc_Off'|
| 182 | 185 | 4 | Description Count | N\A | UInt32 | |
| 186 | 187 | 2 | Folder Block Offset | N\A | UInt16 | For brevity 'Fold_Off'|
| 188 | 191 | 4 | Folder Count | N\A | UInt32 | |
| 192 | 193 | 2 | File Block Offset | N\A | UInt16 | For brevity 'File_Off'|
| 194 | 197 | 4 | File Count | N\A | UInt32 | |
| 198 | 199 | 2 | Name Block Offset | N\A | UInt16 | For brevity 'Name_Off'|
| 200 | 203 | 4 | Name Count | N\A | UInt32 | |


# Description Layout
Descriptions begin @ 180 + Desc_Off.

To get the nth description, seek to (180 + Desc_Off + n * 138).

Frankly, I don't know why this is here, I assume it's required by the game engine.

| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 0 | 63 | 64 | Category? | N\A | String (ascii) | I thought that maybe this would describe the description, like a category, but I haven't looked into it enough to say for sure. |
| 64 | 127 | 64 | Name | N\A | String (ascii) | |
| 128 | 137 | 10 | ??? | ??? | Bytes | |


# Folder Header Layout
Descriptions begin @ 180 + Fold_Off.

To get the nth description, seek to (180 + Fold_Off + n * 18).

| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 0 | 1 | 2 | Name Offset | N\A | UInt16 | The offset relative to the parent Name Offset. <br/>For Brevity; 'Name_RelOff'|
| 2 | 5 | 4 | Subfolder Start Index | N\A | UInt32 | Inclusive Start |
| 6 | 9 | 4 | Subfolder Stop Index | N\A | UInt32 | Exclusive Stop |
| 10 | 13 | 4 | File Start Index | N\A | UInt32 | Inclusive Start|
| 14 | 17 | 4 | File Stop Index | N\A | UInt32 | Exclusive Stop|

Because the archive is flattened (all folders and files are in a single array), folders use a range to define their files and subfolders. This REQUIRES folders to be read IN ORDER and remain UNSORTED to avoid invalidating the ranges.


# File Header Layout
Descriptions begin @ 180 + File_Off.

To get the nth description, seek to (180 + File_Off + n * 20).

| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 0 | 3 | 4 | Name Offset | N\A | UInt32 | The offset relative to the Archive Header's 'Name Offset'. <br/>For Brevity; 'Name_RelOff'|
| 4 | 7 | 4 | Compression Flag? | '0', '16', or '32' | UInt32 | All I know is that if this is '0', the file is always uncompressed. |
| 8 | 11 | 4 | Data Offset | N\A | UInt32 |  The offset relative to the Archive Header's 'Data Pos'. <br/>For Brevity; 'Data_RelOff' |
| 12 | 15 | 4 | Decompressed Size | N\A | UInt32 | |
| 16 | 19 | 4 | Compressed Size | N\A | UInt32 | |

Because the archive is flattened (all folders and files are in a single array), folders use a range to define their files and subfolders. This REQUIRES files to be read IN ORDER and remain UNSORTED to avoid invalidating the ranges.

# File Name Layout
Names begin @ 180 + Name_Off.

You cannot directly seek to the nth name. You must read all names up to the nth name.

| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 0 | N\A | N\A | File/Folder Name | N\A | String (ascii) | A Null Terminated String ('\0'). |


# File Data Layout
File data begins @ Data_Pos.

You cannot seek to a File Data entry, you must use a File's Data_RelOff value.

| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 0 | N\A | File's Compressed Size | Data | N\A | bytes | |

## Alternative Sources
[[Xentax|http://wiki.xentax.com/index.php/Dawn_Of_War_SGA]]
[[CORSIX SGA v4->v5 Converter|https://www.corsix.org/content/sga4to5]]