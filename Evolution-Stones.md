### Available Methods
* [get_evolution_stones](#get_evolution_stones)
* [get_evolution_stone](#get_evolution_stoneslug)

## Methods
### `.get_evolution_stones()`
Returns a dictionary of Pokémon Evolution Stone names discovered in the Pokémon world.

**Returns:** [Dictionary]

**Example:**
```py
evolution_stones = pokedex.get_evolution_stones()
print(evolution_stones)
```

### `.get_evolution_stone(slug)`
Returns a Evolution Stone dictionary containing the details about the evolution stone.

| Parameter | Type | Optional | Default | Description |
| --- | --- | --- | --- | --- |
| slug | `String` | ❌ | *none* | The string used to identify this evolution stone |

**Returns:** [EvolutionStone]

**Example:**
```py
evolution_stone = pokedex.get_evolution_stone('dusk')
print(evolution_stone)
```

[Dictionary]: https://docs.python.org/2/tutorial/datastructures.html#dictionaries
[EvolutionStone]: https://pokedevs.bastionbot.org/resources/evolution-stones/#evolution-stone-object