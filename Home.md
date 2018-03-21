Welcome to the `pokedex.py` wiki! Getting started with this library is a piece of cake.

# Pokedex
## Constructor
```py
from pokedex import pokedex

pokedex = pokedex.Pokedex(version, user_agent)
```
| Parameter | Type | Optional | Default | Description |
| --- | --- | --- | --- | --- |
| version | `String` | ✔ | *latest* | The version of the Pokedex API |
| user_agent | `String` | ✔ | *none* | The User-Agent header for the HTTP request |

#### Example
```py
from pokedex import pokedex

pokedex = pokedex.Pokedex(version='v1', user_agent='ExampleApp (https://example.com, v2.0.1)')
```

### Available Endpoints
Click on the endpoint to see available methods and it's usage and examples.

* [Categories](Categories)
* [Egg Groups](Egg-Groups)
* [Evolution Stones](Evolution-Stones)
* [Leagues](Leagues)
* [Pokémon](Pok%C3%A9mon)
* [Types](Types)
