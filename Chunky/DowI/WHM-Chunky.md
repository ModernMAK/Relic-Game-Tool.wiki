Warhammer Model files

# Chunk Hierarchy 
* [[FBIF-Chunk]]
* [[RSGM-Chunk]]
  * [[ANIM-Chunk]] (List)
    * [[ANIM-DATA-Chunk]]
    * [[ANBV-Chunk]]
  * [[CAMS-Chunk]]
  * [[MARK-Chunk]]
  * [[MSGR-Chunk]]
    * [[BVOL-Chunk]]
    * [[MSGR-DATA-Chunk]]
    * [[MSLC-Chunk]] (List)
      * [[BVOL-Chunk]]
      * [[MSLC-DATA-Chunk]]
  * [[SHDR-Chunk]] (List)
    * [[SHDR-INFO-Chunk]]
    * [[CHAN-Chunk]] (LIST)
  * [[SKEL-Chunk]] (Optional)
  * [[SSHR-Chunk]] (List)
  * [[TXTR-Chunk]] (List)
    * [[HEAD-Chunk]]
    * [[IMAG-Chunk]]
      * [[ATTR-Chunk]]
      * [[IMAG-DATA-Chunk]]


# Key Information
A single mesh is stored in each [[MSLC-Chunk]], see that page for more information.<br>
Bones for the mesh are stored in the [[SKEL-Chunk]], if it is present.<br>

## Other information
[[CAMS-Chunk]] likely contains camera information for models used in cutscenes.
[[MARK-Chunk]] seems to contain keywords which could be used for particle systems or other FX.
[[SSHR-Chunk]] contains texture paths?
[[TXTR-Chunk]] contain textures, but may not be present. Usually, mesh textures are fetched from WTP/RSH/RTX Chunkys.

## Keywords Used
List: The chunk can appear multiple times. Lists may be empty, implying the chunk is optional.<br>
Optional: The chunk may not be present in the chunk.<br>
