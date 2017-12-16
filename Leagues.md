### Available Methods
* [get_leagues](#get_leagues)
* [get_league](#get_leagueslug)

## Methods
### `.get_leagues()`
Returns a dictionary of Pokémon League names known to us.

**Returns:** [Dictionary]

**Example:**
```py
leagues = pokedex.get_leagues()
print(leagues)
```

### `.get_league(slug)`
Returns a Pokémon League dictionary containing the details about the league.

| Parameter | Type | Optional | Default | Description |
| --- | --- | --- | --- | --- |
| slug | `String` | ❌ | *none* | The string used to identify this league |

**Returns:** [PokemonLeague]

**Example:**
```py
league = pokedex.get_league('kalos')
print(league)
```

[Dictionary]: https://docs.python.org/2/tutorial/datastructures.html#dictionaries
[PokemonLeague]: https://pokedevs.bastionbot.org/resources/leagues/#pokemon-league-object