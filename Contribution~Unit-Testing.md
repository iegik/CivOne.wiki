
When I forked SWY's code, unit testing did not work at all. Since then,
I have established the ability to perform some basic unit tests. 

Unit testing currently cannot perform turns nor deal with GUI actions.
So testing is currently limited to creating a game, making basic 
changes, and examining basic state and logic.

I have found that unit tests run fine individually, but if you attempt
to run _all_ of them, one or more may fail. The steps for setting up
a testable game (see below) are complex and could easily interfere with
another game instance.

## Opportunities

1. Write more tests!
1. Tests with random world
1. Make running all unit tests stable
1. Make it possible to step a turn, sans GUI

## Steps to Set up a Testable Game

The following will establish a game with a known initial state. For
examples, see TestsBase.cs and TestsBase2.cs.

1. Set the random number seed via a `RuntimeSettings` instance.
1. Create a `MockRuntime` instance
1. Instantiate a `Map` instance (i.e. load 'Earth') and wait for it to 
complete.
1. Create the `Game` object: difficulty level, number of players, and
which player is the human.

## Examining State

Once the testable game has been established, you can examine its state
and expect it to be the same from run to run. 

You can use the `Map.Instance` object to examine the map tiles. You
can use the `Game.Instance` object to perform actions such as building
a city or spawning a unit. `Game.Instance.GetUnits()` returns all units
in the game; `Game.Instance.GetCities()` returns all cities.

`IrrigateTest.cs` is an example where I built a city and examined `Map`
state. In `CityHappy.cs`, I was exercising citizen morale: building a
city, setting its size, adding buildings, modifying resource tiles.
