
## Default settings
```sqf
tts_emission_playerEffect = 0; // Kill unsheltered
tts_emission_aiEffect = 1; // Knockout unsheltered
tts_emission_vehicleEffect = 3; // Disable engine (if engine is on)
tts_emission_aircraftEffect = 0; // Lightning bolt
tts_emission_sirenType = 0; // Classic
tts_emission_useSirenObject = false;
tts_emission_protectionEquipment = []; // Nothing can protect you outside of shelter
tts_emission_shelterTypes = ["Building", "Car", "Tank", "Air", "Ship"];
tts_emission_immuneUnits = []; // No units are immune to the emission
tts_emission_waveSpeed = 125;
tts_emission_approachDirection = "N"; // Can be 'N', 'E', 'S' or 'W'
tts_emission_showEmissionOnMap = false;
tts_emission_disableRain = false;
```
## Settings
### tts_emission_emissionType
Must be 0 or 1. 0 means use the 'Map Sweep' emission type, 1 means use the 'Fixed Distance' emission type. Default value is 0.

### tts_emission_playerEffect/tts_emission_aiEffect 
Can be any number 0-4. Default value is 0 for player and 1 for AI.  
0 = Kill unsheltered  
1 = Knockout unsheltered  
2 = Kill all  
3 = Knockout all  
4 = No effect  

A player unit is considered 'unsheltered' if they do not have a valid roof within 30m above their head and do not have any protection equipment equipped. AI units are considered 'unsheltered' if they are more than 20m from any safe shelter types and do not have protection equipment equipped.

Units outside during a 'Kill unsheltered' emission will be knocked out instead if they are wearing protection equipment. 'Kill all' and 'Knockout all' will ALWAYS kill/knockout units when the wave passes, regardless of whether or not they are wearing protection equipment.

### tts_emission_vehicleEffect
Can be any number 0-4. Default value is 3.  
0 = Lightning bolt  
1 = Disable engine  
2 = Lightning bolt (if engine is on)  
3 = Disable engine (if engine is on)  
4 = No effect  

Currently only vehicles that have a player/AI in them are affected. If options 2 or 3 are used, the vehicle will only be affected by the wave if the engine is turned on as the wave passes over.

### tts_emission_aircraftEffect
Can be any number 0-2. Default value is 0.  
0 = Lightning bolt  
1 = Disable engine  
2 = No effect  

This setting applies to any vehicles that are more than 10m above ground/sea level and not 'grounded' (touching the floor).

### tts_emission_sirenType
Can be any number 0-2. Default value is 0.  
0 = Classic  
1 = Dramatic  
2 = None  
There are two types of siren sound effects that can be played, the original sound effect from the STALKER games and a newer more modern sounding siren.

### tts_emission_useSirenObject
If this is true, the script will try to find an object in the mission with the variable name `tts_emission_sirenObj` and will play the siren sound in 3D space from that object instead of just playing the sound. If the object cannot be found, the behaviour is the same as if this setting is set to false. Default value is false.

### tts_emission_protectionEquipment
An array of equipment classnames that player and AI units can equip to protect themselves from the emission outside of shelter. The unit only needs to be wearing one of the items in the array to be considered protected. Valid equipment can be headgear, facewear, NVGs, uniforms, vests or backpacks. Default value is an empty array.

### tts_emission_shelterTypes
An array that contains classnames of objects that provide shelter from emissions. Anything that inherits from these classes will also provide shelter. Default value is `["Building", "Car", "Tank", "Air", "Ship"]`.

### tts_emission_immuneUnits
Similar to `tts_emission_shelterTypes`, this is an array containing unit types and variable names that are immune to the emission. Like `tts_emission_shelterTypes`, any units that inherit from the classes in this array are also considered immune. Default value is an empty array.
e.g.  
```sqf
// Protected units:
// - NATO rifleman
// - Unit with variable name 'immune_1'
// - Any unit that inherits from the 'B_Soldier_base_F' class
tts_emission_immuneUnits = ["B_Soldier_F", "immune_1", "B_Soldier_base_F"];
```

### tts_emission_waveSpeed  
The speed the wave moves at in m/s. This setting only applies when using the 'Map Sweep' emission type. Must be > 0. The kill trigger for the map sweep wave is 80m wide and updates every 0.1 seconds, so setting this higher than 800m/s may cause units to be missed by the trigger. Default value is 125.

### tts_emission_approachDirection
The direction the 'Map Sweep' emission aproaches from. Can be 'N', 'E', 'S', or 'W'. Default value is 'N'.
N = North (Emission moves North-South)
E = East (Emission moves East-West)
S = South (Emission moves South-North)
W = West (Emission moves West-East)

### tts_emission_showEmissionOnMap
If this is true, the emission's progress across the map will be shown via map markers. This setting only applies to the 'Map Sweep' emission type. Default value is false.

### tts_emission_disableRain
If this is true, the rain effects following the emission wave will be disabled. This can be disabled to prevent interference if you are running some kind of weather script in your mission. Default value is false.