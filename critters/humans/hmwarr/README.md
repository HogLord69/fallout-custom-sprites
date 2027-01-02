# A bow for the tribal man

Fallout 2's tribal man (`hmwarr`) with a bow, six facings each. The bow, its arrows and the arrow in flight are in [items/FOC](../../../items/FOC/README.md).

![](preview.gif)

| File | What |
|---|---|
| `hmwarrta` | stand |
| `hmwarrtb` | walk |
| `hmwarrtc` | draw the bow |
| `hmwarrtd` | put it away |
| `hmwarrte` | dodge |
| `hmwarrth` | aim |
| `hmwarrtj` | shoot |
| `hmwarrti` | lower it |

Put the files into your mod's `art/critters`: `hmwarr` is in the game's list already. The bow is weapon letter T, animation code 15 in the weapon's proto, which sfall plays (4.4.1, 3.8.41 or later; an older one with `AdditionalWeaponAnims=1`), and so does a Fallout 2 CE build that knows sfall's weapon letters. It has been tried in our own build of CE only. Nobody else has pictures for it, so don't let the player or another person hold it.
