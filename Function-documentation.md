### tts_emission_fnc_startRandomEmissions  
Will start emissions randomly throughout the emission until the variable `tts_emission_randomEmissions` is set to false. This needs to be executed on the server and will not do anything if it is not.

```
Parameters:  
  0: NUMBER (OPTIONAL) - Minimum number of minutes after an emission a new one can start. Default: 30m
  1: NUMBER (OPTIONAL) - Maximum number of minutes after an emission a new one can start. Default: 45m
  2: NUMBER (OPTIONAL) - Minimum speed of the emission wave in m/s. Default: 125m/s
  3: NUMBER (OPTIONAL) - Maximum speed of the emission wave in m/s. Default: 125m/s
  4: BOOL (OPTIONAL) - If true, a random approach direction will be selected for each emission. Default: false
Returns:  
  NOTHING
```
Example:
```sqf
// start random emissions for 2hrs then stop
[30, 45, 125, 300, false] call tts_emission_fnc_startRandomEmissions;

sleep 120*60;

tts_emission_randomEmissions = false;
publicVariable "tts_emission_randomEmissions";
```
___
### tts_emission_fnc_hasProtection 
Used to check if the given unit is wearing protection equipment defined in `tts_emission_protectionEquipment`.
```
Parameters:  
  0: OBJECT - Unit to check for protection equipment 
Returns:  
  BOOL - True if unit is wearing protection, false if not
```
Example:
```sqf
[_unit] call tts_emission_fnc_hasProtection;
```
___
### tts_emission_fnc_isSafe  
Tests if the given unit is 'sheltered' from the emission. 'Safe shelter objects' are considered to be anything that inherits from the classes defined in `tts_emission_shelterTypes`. By default these are 'Building', 'Car', 'Tank', 'Air' or 'Ship'.  
Players and AI are considered 'sheltered' if one or more of the following conditions are met:
- There is a safe shelter object over their head within 30m.
- They are more than 2m underwater.
- Their variable name or unit type is in `tts_emission_immuneUnits`.  

This function will always return false if 'Knockout all' or 'Kill all' is the selected effect for that unit type.  
E.g. If the unit is a player and `tts_emission_playerEffect` is set to 'Kill all' it will return false.

```
Parameters:  
  0: OBJECT - Unit to check
Returns:  
  BOOL - True if unit is safe from the emission, false if not
```
Example:
```sqf
private _isSafe = [_unit] call tts_emission_fnc_isSafe;
```
___
### tts_emission_fnc_isImmune  
Tests if the given unit is immune from the emission. Runs a check of the unit's variable name and type against the `tts_emission_immuneUnits` array then checks if they inherit from any classes in the array.
```
Parameters:  
  0: OBJECT - Unit to check
Returns:  
  BOOL - True if unit is immune from the emission
```
Example:
```sqf
private _isImmune = [_unit] call tts_emission_fnc_isImmune;
```
___
### tts_emission_fnc_isZombie
Tests if the given unit is a zombie from Ryan's Zombies or Ravage. This function checks to see if the unit inherits from the classes 'zombie' (Ravage), 'RyanZombieCivilian_F' (Civilian Zombies) or 'RyanZombieB_Soldier_base_F' (Military Zombies).
```
Parameters:  
  0: OBJECT - Unit to check
Returns:  
  BOOL - True if unit is a zombie, false if not
```
Example:
```sqf
private _isZombie = [_unit] call tts_emission_fnc_isZombie;
```
___
### tts_emission_fnc_psyEffect 
Typo in the function name that I may fix in the future. Plays a 'psi' style effect on the player's screen. This can be quite nauseating since the effect is quite intense, use in moderation. Used internally when a player is knocked out by the emission. Must be executed locally on the player's machine you want the effect to play on.
```
Parameters:  
  NONE
Returns:  
  NOTHING
```
Example:
```sqf
// remoteExec used to execute where '_playerUnit' is local
[] remoteExec ["tts_emission_fnc_psyEffect", _playerUnit, false];
```