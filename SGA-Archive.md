The container for most-all Dawn Of War assets.

# Header Layout
| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 0 | 7 | 8 | Magic Word | '_ARCHIVE' | String (ascii)  | |
| 8 | 9 | 2 | Version (Major) | '1/2/3/4/5' | UInt16 | See [Version](#Version) |
| 10 | 11 | 2 | Version (Minor) | '0/1' | UInt16 | See [Version](#Version) |
| 12 | 27 | 16 | Checksum? | N\A | MD5 Hash (Bytes) | See [Checksums](#Checksum) |
| 28 | 155 | 128 | Name | N\A | String (utf-16-le) | Name is limited to 64 (2-byte) characters. |
| 156 | 171 | 16 | Checksum? | N\A | MD5 Hash (Bytes) | See [Checksums](#Checksum) |

### Version
Version follows the format X.Y where X is the major version and Y is the minor version.
| Version | Game(s) |
| :--- | :--- |
| 2.0 | Dawn Of War I |
| 5.0 | Dawn Of War II |

### Checksums
According to Corsix ([See Sources](#Alternative-Sources)), these are MD5 hashes. Unfortunately for me, this isn't an easy thing to check, since I need to know where the checksum begins, if an Initialization Vector was used (and what it was), and the number of bytes used to calculate the checksum.

# Sub Header Layout
## Version 2.0
| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 172 | 175 | 4 | Table Of Contents Size | N\A | UInt32 | This value is always 180 less than 'Data_Pos' |
| 176 | 179 | 4 | Data Position | N\A | UInt32 | For brevity 'Data_Pos' |

TOC_Pose is not explicitly defined in v2, but it's always found immediately after the Sub-Header. In other terms; TOC_Pose is always '180'.

## Version 5.0
| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 172 | 175 | 4 | Table Of Contents Size | N\A | UInt32 |  |
| 176 | 179 | 4 | Data Position | N\A | UInt32 | For brevity 'Data_Pos' |
| 180 | 183 | 4 | Table Of Contents Position | N\A | UInt32 | For brevity 'TOC_Pos' |
| 184 | 187 | 4 | Reserved '1' | '1' | UInt32 | Unknown meaning; always 1 |
| 188 | 191 | 4 | Reserved '0'? | '-' | UInt32 | Unknown meaning; always 0? Untested. |
| 192 | 195 | 4 | ??? | N\A | UInt32 | Typically '0x4d41dXXX'; running ID? May be used to invalidate the MD5 hash when changed? Although that's a stretch, since Data would probably be changed as well, and I expect that would certainly change the MD5 hash. |


# Table-Of-Contents Layout
| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 0 | 1 | 2 | Virtual Drive Offset | N\A | UInt32 | For brevity 'VDrive_Off'|
| 2 | 5 | 4 | Virtual Drive Count | N\A | UInt16 | |
| 6 | 7 | 2 | Folder Offset | N\A | UInt32 | For brevity 'Fold_Off'|
| 8 | 11 | 4 | Folder Count | N\A | UInt16 | |
| 10 | 13 | 2 | File Offset | N\A | UInt32 | For brevity 'File_Off'|
| 14 | 17 | 4 | File Count | N\A | UInt16 | |
| 16 | 19 | 2 | Name Offset | N\A | UInt32 | For brevity 'Name_Off'|
| 20 | 23 | 4 | Name Count | N\A | UInt16 | |


# Virtual Drive Layout
Virtual Drive begin @ TOC_Pos + VDrive_Off.

To get the nth V-Drive, seek to (TOC_Pos + VDrive_Off + n * 138).

This could be described as a 'Root Folder', an 'Access Point', or as I've settle on; a 'Virtual Drive' (due to their syntax in the path algorithmm; 'V-Drive-path:path-to-file'

| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 0 | 63 | 64 | Path | N\A | String (ascii) | I thought that maybe this would describe the description, like a category, but I haven't looked into it enough to say for sure. |
| 64 | 127 | 64 | Name | N\A | String (ascii) | |
| 128 | 129 | 2 | First Folder | N\A | UInt16 | |
| 130 | 131 | 2 | Last Folder | N\A | UInt16 | |
| 132 | 133 | 2 | First File | N\A | UInt16 | |
| 134 | 135 | 2 | Last File | N\A | UInt16 | |
| 136 | 137 | 2 | ??? | ??? | Bytes | |


# Folder Header Layout
Descriptions begin @ TOC_Pose + Fold_Off.

To get the nth description, seek to (180 + Fold_Off + n * 18).

| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 0 | 3 | 4 | Name Offset | N\A | UInt32 | The offset relative to the parent Name Offset. <br/>For Brevity; 'Name_RelOff'|
| 4 | 5 | 2 | Subfolder Start Index | N\A | UInt16 | Inclusive Start |
| 6 | 7 | 2 | Subfolder Stop Index | N\A | UInt16 | Exclusive Stop |
| 8 | 9 | 2 | File Start Index | N\A | UInt16 | Inclusive Start|
| 10 | 11 | 2 | File Stop Index | N\A | UInt16 | Exclusive Stop|

Because the archive is flattened (all folders and files are in a single array), folders use a range to define their files and subfolders. This REQUIRES folders to be read IN ORDER and remain UNSORTED to avoid invalidating the ranges.


# File Header Layout
Descriptions begin @ TOC_Pose + File_Off.


## Version 2
To get the nth description, seek to (TOC_Pose + File_Off + n * 20).

| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 0 | 3 | 4 | Name Offset | N\A | UInt32 | The offset relative to the Archive Header's 'Name Offset'. <br/>For Brevity; 'Name_RelOff'|
| 4 | 7 | 4 | Compression Flag? | '0', '16', or '32' | UInt32 | All I know is that if this is '0', the file is always uncompressed. |
| 8 | 11 | 4 | Data Offset | N\A | UInt32 |  The offset relative to the Archive Header's 'Data Pos'. <br/>For Brevity; 'Data_RelOff' |
| 12 | 15 | 4 | Decompressed Size | N\A | UInt32 | |
| 16 | 19 | 4 | Compressed Size | N\A | UInt32 | |

## Version 5
To get the nth description, seek to (TOC_Pose + File_Off + n * 22).

| Start | Stop | Size (bytes) | Name | Expected Value | Type | Notes |
| ---:  | ---: | ---:         | :--- | :---           | :--- | :--- |
| 0 | 3 | 4 | Name Offset | N\A | UInt32 | The offset relative to the Archive Header's 'Name Offset'. <br/>For Brevity; 'Name_RelOff'|
always uncompressed. |
| 4 | 7 | 4 | Data Offset | N\A | UInt32 | The offset relative to the Archive Header's 'Data Pos'. <br/>For Brevity; 'Data_RelOff' |
| 8 | 11 | 4 | Compressed Size | N\A | UInt32 | |
| 12 | 15 | 4 | Decompressed Size | N\A | UInt32 |
| 16 | 19 | 4 | ??? | N\A | UInt32 | |
| 20 | 21 | 2 | ??? | N\A | UInt16 | |


Because the archive is flattened (all folders and files are in a single array), folders use a range to define their files and subfolders. This REQUIRES files to be read IN ORDER and remain UNSORTED to avoid invalidating the ranges.

# File Name Layout
Names begin @ TOC_Pose + Name_Off.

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

# Footer
## Alternative Sources
[[Xentax|http://wiki.xentax.com/index.php/Dawn_Of_War_SGA]]

[[CORSIX SGA v4->v5 Converter|https://www.corsix.org/content/sga4to5]]

## UInt16-UInt32 Mixups
I apparently mixed up several UInt32/UInt16 definitions. While I think I've fixed them, be aware that Offsets are usually UInt32, counts are usually UInt16, and Ranges (E.G. Folder's First-Last Subfolder) are usually UInt16. When in doubt; check the appropriate class in the SGA module.