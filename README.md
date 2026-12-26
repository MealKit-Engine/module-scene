# module-scene

> **Beta.** MealKit is in beta: interfaces may still change between minor versions.

MealKit engine module `scene` (`module.txt`, `type engine`). The engine repository vendors a locked copy in `modules/<name>/` (`modules.lock`, `tools\module.ps1 engine`); a game adds it to its own `modules/` with the engine's `tools\module.ps1 add <name>[@version]`.

Two fields may stand on an object of any kind without being declared, and both are view only (outside the content hash): `field anim <clip> [seconds offset]` loops a clip of a skinned model, and `field surface <word>` says what the floor is made of (`wood`, `dirt`: the game's own words), for footstep sounds. A child doesn't inherit them; a prefab carries them. A kind that declares its own `surface` field keeps it: it enters the content hash unless it is a view field.

Working on it: clone it beside `MealKit` and build the engine with `tools\module.ps1 engine local on <name>`, then tag a version and `tools\module.ps1 engine bump`. MIT license.
