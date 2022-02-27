# Chunk Header 
| Start | Stop | Size (bytes) | Name             | Expected Value            | Type           |
|------:|-----:|-------------:|:-----------------|:--------------------------|:---------------|
|     0 |    3 |            4 | Type             | 'FOLD'&nbsp;/&nbsp;'DATA' | String (ascii) |
|     4 |    7 |            4 | ID               | -                         | String (ascii) | 
|     8 |   11 |            4 | Version          | -                         | UInt32         |
|    12 |   15 |            4 | Size (bytes)     | -                         | UInt32         |
|    16 |   19 |            4 | Name Size        | -                         | UInt32         |
|    20 |    - |            - | Name             | -                         | String (ascii) |
