# File Format Descriptions
##  [[SGA Archive]]
Files with an '.sga' extension. A Z-Lib compressed archive. We need to dump these before we can do anything else.

##  [[Relic Chunky]]
These files use many extensions. These files are dumped from the SGA.

##  [[AIFF-C (Relic)]]
An AIFF-C file, but using the relic compression format. I haven't looked at the binary of the Compression/Decompression library, so to convert the generated file to wav, the dll\decomp.exe must be run.

# Chunky Format Descriptions:
## [[WHM|WHM Chunky]]
A Warhammer model file. Contains several sub meshes to represent a single model. Contains other information.

## [[RSH]]
A texture file. Contains the default texture for a model.

## [[WTP]]
A texture file. Contains a desaturated default texture (the same texture found in RSH, but desaturated). And up to 6 'layer' textures. 

Less of a fact, but Dirt (layer 5) 'should probably' always be present. It seems to act as a mask for the other layers.

## [[FDA]]
Contains an audio file; AIFF-C compressed using Relic's personal lossy compression algorithm.

# Format References
## DXTn (DDS)
Direct Draw Surface; we use the DXT1, DXT3, DXT5.

[[Risky Link To Specification| http://doc.51windows.net/directx9_sdk/graphics/reference/DDSFileReference/ddsfileformat.htm]]

## [[Targa (TGA)|https://en.wikipedia.org/wiki/Truevision_TGA]]
Targa image container.

## [[AIFF-C|http://www-mmsp.ece.mcgill.ca/Documents/AudioFormats/AIFF/Docs/AIFF-C.9.26.91.pdf]]
An old audio format from Apple, which supports decompression.

## [[AIFF|http://www-mmsp.ece.mcgill.ca/Documents/AudioFormats/AIFF/Docs/AIFF-1.3.pdf]]
An old audio format from Apple.

# Sources
* [[Xentax | http://wiki.xentax.com/index.php/Dawn_Of_War_SGA]]
* [[Scratchpad | https://scratchpad.fandom.com/wiki/Relic_Chunky_files]]
* [[Relic Audio Tool | https://www.moddb.com/mods/ultimate-apocalypse-mod/tutorials/extracting-the-music-from-dawn-of-war-mods]]