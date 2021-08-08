# Layout
* MODL
  * MTRL (List)
    * INFO
    * VAR (List)
  * MESH
    * MGRP
      * NODE
      * MESH 
        * IMDG 
          * MESH
            * IMOD 
              * DATA
              * MESH (List)
                * TRIM
                  * BVOL (List)
                  * DATA
  * SKEL
    * INFO
    * BONE (List)
  * MSBP
    * MSD (List)
    * CNBP
  * DTBP
  * MRKS
## Notes
MESH was a long hierarchy; so I may have messed up some names, but it really is that long. I imagine more complicated models have several folders for each part, meaning some of those Chunks are actually Chunk-Lists.