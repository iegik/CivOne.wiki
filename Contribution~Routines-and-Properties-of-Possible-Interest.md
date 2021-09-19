A list of some routines which might be of interest (no particular order).

* `Player.cs\IsDestroyed()` : has the player been destroyed (no units, no cities).
* `Player.cs\Explore()` : set this map tile as 'explored'; surrounding tiles as 'visible'
* `Player.cs\NewTurn()` : determine if game is over; track anarchy
* `Map.cs\ChangeTileType()` : change a map tile to a new terrain type
* `Map.cs\TileIsSpecial()` : does a tile have 'special' (fish,coal, deer, etc)
* `Map.cs\NearOcean()` : does a tile intersect ocean
* `Game.NewGame.cs\AddStartingUnit()` : determine a tile to place initial settler
* `Game.NewGame.cs\ApplyBonus()` : determine starting tech, extra settler
* `Extensions.cs\GetCityData()` : translate the City object to a CityData object
                              (save internal state to save file)
* `Extensions.cs\GetUnitData()` : translate the Unit object to a UnitData object
                              (save internal state to save file)
* `Common.cs\Distance()` : distance between two map locations
* `BaseUnit.cs\MoveTo()` : move a unit by one tile.
* `BaseUnit.cs\DrawPage()` : civilopedia page drawing for unit
* `BaseUnit.cs\NewTurn()` : reset a unit state for new turn
* `BaseUnit.cs\Pillage()` : perform pillage
* `BaseUnit.cs\MovementTo()` : the stages involved in moving a unit
* `BaseUnit.cs\MoveEnd()` : the results of moving a unit
* `BaseUnit.cs\Confront()`: interaction between units / unit and city
* `BaseUnit.cs\AttackOutcome()` : combat results
* `BaseUnitLand.cs\MovementDone()` : results from moving a unit to a tile
* `BaseUnitLand.cs\TribalHut()` : determine what happens when a hut is visited
* `BaseUnitLand.cs\MenuItems` : valid menu entries for this unit
* `BaseUnitLand.cs\ValidMoveTarget()` : can this unit move to a given tile?
* `BaseUnitLand.cs\NearestCity` : determine the closest city to this unit
* `City.cs\FoodValue()` : food production value of a map tile
* `City.cs\ShieldValue()` : shield production value of a map tile
* `City.cs\TradeValue()` : trade production value of a map tile
* `City.cs\Corruption` : corruption level in city
* `City.cs\Luxuries` : luxury level in city
* `City.cs\Taxes` : tax amount of city
* `City.cs\Science` : science amount from city
* `City.cs\BuyPrice` : cost to buy current production
* `City.cs\Population` : city population
* `City.cs\Citizens` : the citizens of the city (specialists, happy, unhappy)
                   AFTER all units, buildings, wonders have been taken into account
* `City.cs\CityTiles` : the map tiles of the city
* `City.cs\CityRadius` : map area of the city (takes visibility into account)
* `City.cs\NewTurn()` : update state of city at new turn. disorder, party, starvation,
                    can't support unit, production
* `City.cs\Disaster()` : city disasters
* `GetAdvance.cs\Run()` : steps for human acquiring science advance
* `ImprovementBuilt.cs\Run()` : steps for when human city builds an improvement
* `ProcessScience.cs\Run()` : steps for human research progress
* `TechSelect.cs\Run()` : steps for human tech selection
