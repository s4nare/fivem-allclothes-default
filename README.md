# fivem-allclothes-default

Miniatures PNG transparentes (256×256) de tous les vêtements GTA V par défaut, homme et femme, toutes variantes de texture.
Générées avec [S4 Clothes Renderer](https://github.com/s4nare/S4-Clothes-Renderer), numéros relevés en jeu avec `clothes_refs`.

**Gamebuild : 3889** (`sv_enforceGameBuild 3889`). Les numéros de drawable correspondent à ce build ; sur un autre build, les DLC ajoutés ou retirés décalent les numéros.

## Arborescence

```
<sexe>/<catégorie>/<drawable>_<texture>.png
male/torso2/42_0.png
female/hair/17_2.png
```

| Dossier | Composant | ID |
|---|---|---|
| mask | Masques | 1 |
| hair | Cheveux | 2 |
| torso | Bras | 3 |
| leg | Pantalons | 4 |
| bag | Sacs et parachutes | 5 |
| shoes | Chaussures | 6 |
| accessory | Chaînes et accessoires | 7 |
| undershirt | Sous-hauts | 8 |
| kevlar | Gilets pare-balles | 9 |
| decals | Décalcomanies | 10 |
| torso2 | Hauts | 11 |
| hat | Chapeaux | prop 0 |
| glasses | Lunettes | prop 1 |
| ear | Boucles d'oreilles | prop 2 |
| watch | Montres | prop 6 |
| bracelet | Bracelets | prop 7 |

`<drawable>` est le numéro global utilisé par `SetPedComponentVariation` / `SetPedPropIndex`, `<texture>` l'index de texture (0 = première couleur).

## Utilisation

```
https://raw.githubusercontent.com/s4nare/fivem-allclothes-default/main/male/torso2/42_0.png
```

---

Transparent PNG thumbnails (256×256) of every default GTA V clothing item, male and female, every texture variant. **Gamebuild 3889.** Path: `<sex>/<category>/<drawable>_<texture>.png`.
