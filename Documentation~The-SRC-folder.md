
Notes on the contents of the SRC folder. "POCO" means "Plain Old C# Objects".

## Folders

* Advances - POCOs for civilization advances. The guts are in `BaseAdvance.cs`
* Buildings - POCOs for city buildings (not wonders). The guts are in `BaseBuilding.cs`
* Civilizations - POCOs for civilizations
* Concepts - 
* Enums - self explanatory
* Events - GUI event support
* Governments - POCOs for Government types.
* Graphics -
* IO - File I/O support
* Leaders - POCOs for civilization leaders
* Properties - `assemblyinfo.cs`
* Screens - screens, dialogs, reports, sub-panels, etc
* Tasks - GameTask classes
* Tiles - POCOS for terrain tiles. Guts are in `BaseTile.cs` and `TileExtensions.cs`
* Units  - POCOs for units. The guts are in `BaseUnit.cs`, `BaseUnitLand.cs`, `BaseUnitSea.cs`, `BaseUnitAir.cs` (except `Diplomat.cs` and `Caravan.cs` which each have special logic).
* UserInterface - menu related classes
* Wonders  - POCOs for Wonders. The guts are in `BaseWonder.cs`

## Files

* AI.Barbarians.cs - AI logic for barbarians
* AI.cs - AI logic for non-player civilizations
* AStar.cs - [Enock Nitti's](https://github.com/EnockNitti/CivOne) A* movement logic
* BaseInstance.cs
* City.cs - object for a city instance
* Common.cs - assorted helper functions, game data
* Extensions.cs - assorted helper extensions
* Game.cs - game data and related
* Game.LoadSave.cs
* Game.NewGame.cs - set up a new game
* GameTask.cs - a task to be performed, and the management thereof (see Tasks folder above)
* ICivilopedia.cs
* IProduction.cs
* IRuntime.cs
* ITurn.cs
* Map.cs - the game map (array of tiles) and related functions
* Map.Generate.cs - random world generation
* Map.LoadSave.cs
* Player.cs - a game player (both human and AI)
* Plugin.cs
* Random.cs - the Microprose conformant random number generator
* Reflect.cs
* RuntimeHandler.cs
* RuntimeSettings.cs
* SaveDataAdapter.cs
* SaveDataAdapter.Get.cs
* SaveDataAdapter.Set.cs
* Settings.cs - game options
