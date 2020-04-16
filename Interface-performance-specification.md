#  Subsystems identified:
###  1. Cutting
###  2. Mixing
###  3. Indication

|Cutting|Mixing|Indication|
|-------|------|----------|
|Material Interaction|Yes|No|
|Data Interaction|Yes|No|
|Spatial Interaction|Yes|No|

|Mixing|Cutting|Indication|
|------|-------|----------|
|Material Interaction|Yes|No|
|Data Interaction|Yes|Yes|
|Spatial Interaction|Yes|Yes|

|Indication|Mixing|Cutting|
|-------|------|----------|
|Material Interaction|No|No|
|Data Interaction|Yes|No|
|Spatial Interaction|Yes|No|

|Cutting|Mixing|Indication|
|-------|------|----------|
|Material Interaction|Specification:The waste which is cut is passed to the mixing box.|-|
|Data Interaction|Specification:Receives data of stopping of cutting process to open door(digital).|-|
|Spatial Interaction|Specification:Subsystems are connected with 3 degrees of freedom(1 for rotating cutting blades and 2 for opening and closing doors.)|-|

|Mixing|Cutting|Indication|
|------|-------|----------|
|Material Interaction|Specification:The waste which is cut is passed to the mixing box.|-|
|Data Interaction|Specification:Receives data of stopping of cutting process to open door(digital).|Specification: Receives data of stopping of mixing blades(digital)|
|Spatial Interaction|Specification:Subsystems are connected with 3 degrees of freedom(1 for rotating cutting blades and 2 for opening and closing doors.)|Specification:Subsystems are connected with 3 degrees of freedom(1 for rotating mixing blades and 2 for opening and closing dispensing doors.)|

|Indication|Mixing|Cutting|
|----------|------|-------|
|Material Interaction|-|Specification:The waste which is cut is passed to the mixing box.|
|Data Interaction|Specification: Receives data of stopping of mixing blades(digital)|-|
|Spatial Interaction|Specification:Subsystems are connected with 3 degrees of freedom(1 for rotating mixing blades and 2 for opening and closing dispensing doors.)|-|