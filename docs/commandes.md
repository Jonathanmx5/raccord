# Référence des commandes

Les mêmes commandes servent à la **ligne de commande** (`raccord split --time 4.5`) et aux **IA** (outil MCP `split` avec `{"time": 4.5}`).

- Les temps sont en **secondes** (`4.5` ou `4,5`).
- Les identifiants (`--id`) sont ceux que renvoie `get-state`.
- Les commandes du montage agissent sur le **projet ouvert** dans Raccord : ouvrez-en un d'abord avec `open-project` ou `new-project`.
- Chaque modification peut être annulée avec `undo`, comme dans l'application.

Voir aussi : [ligne de commande](ligne-de-commande.md) · [brancher une IA](ia.md).

### Projets

#### `list-projects`  ·  outil MCP `list_projects`

Liste les projets de Raccord (nom, durée, dernière modification), les plus récents d'abord.

#### `open-project`  ·  outil MCP `open_project`

Ouvre un projet par son nom (nom exact, sinon le premier qui contient ce texte). Le projet ouvert devient celui que pilotent les autres outils.

| Argument | Type | | Description |
|---|---|---|---|
| `--name` | texte | obligatoire |  |

#### `new-project`  ·  outil MCP `new_project`

Crée un projet vide et l'ouvre.

| Argument | Type | | Description |
|---|---|---|---|
| `--name` | texte | facultatif | Nom du projet (facultatif). |

#### `close-project`  ·  outil MCP `close_project`

Ferme le projet ouvert et revient à la liste des projets.

#### `rename-project`  ·  outil MCP `rename_project`

Renomme le projet.

| Argument | Type | | Description |
|---|---|---|---|
| `--name` | texte | obligatoire |  |

### Voir le montage

#### `get-state`  ·  outil MCP `get_state`

Décrit le montage ouvert : durée, playhead, sélection, et la liste des clips vidéo, textes, sons et incrustations avec leurs identifiants et leurs temps (en secondes).

#### `get-preview-image`  ·  outil MCP `get_preview_image`

Renvoie l'image affichée dans l'aperçu (au playhead), pour voir le résultat.

| Argument | Type | | Description |
|---|---|---|---|
| `--time` | nombre | facultatif | Facultatif : se placer d'abord à ce temps (secondes). |

#### `seek`  ·  outil MCP `seek`

Place le playhead au temps donné.

| Argument | Type | | Description |
|---|---|---|---|
| `--time` | nombre | obligatoire | Secondes. |

#### `play`  ·  outil MCP `play`

Lance la lecture dans l'aperçu.

#### `pause`  ·  outil MCP `pause`

Met la lecture en pause.

### Importer

#### `import-media`  ·  outil MCP `import_media`

Ajoute des fichiers de cet ordinateur au montage : des vidéos ou des photos à la fin de la piste vidéo, ou des sons/musiques sur la piste audio (au temps `at`, sinon au playhead).

| Argument | Type | | Description |
|---|---|---|---|
| `--paths` | liste de textes | obligatoire | Chemins complets des fichiers (ex. C:\Users\…\Vidéos\plage.mp4). |
| `--kind` | video \| photo \| music | obligatoire | Nature des fichiers. |
| `--at` | nombre | facultatif | Musique : début sur la timeline, en secondes. |

### Monter

#### `select`  ·  outil MCP `select`

Sélectionne un élément (comme un toucher sur la timeline), ou rien.

| Argument | Type | | Description |
|---|---|---|---|
| `--kind` | clip \| text \| music \| pip \| none | obligatoire |  |
| `--id` | entier | facultatif |  |

#### `split`  ·  outil MCP `split`

Coupe le clip vidéo en deux au temps donné de la timeline.

| Argument | Type | | Description |
|---|---|---|---|
| `--time` | nombre | obligatoire | Temps de la coupe, en secondes. |

#### `delete`  ·  outil MCP `delete`

Supprime un élément du montage.

| Argument | Type | | Description |
|---|---|---|---|
| `--kind` | clip \| text \| music \| pip | obligatoire |  |
| `--id` | entier | obligatoire |  |

#### `trim-clip`  ·  outil MCP `trim_clip`

Rogne un clip vidéo : `in` et `out` sont les temps de début et de fin dans la vidéo d'origine, en secondes.

| Argument | Type | | Description |
|---|---|---|---|
| `--id` | entier | obligatoire |  |
| `--in` | nombre | obligatoire |  |
| `--out` | nombre | obligatoire |  |

#### `move-clip`  ·  outil MCP `move_clip`

Déplace un clip vidéo à une autre place dans l'ordre du montage (0 = premier).

| Argument | Type | | Description |
|---|---|---|---|
| `--id` | entier | obligatoire |  |
| `--index` | entier | obligatoire |  |

#### `set-speed`  ·  outil MCP `set_speed`

Vitesse d'un clip vidéo (0,25 à 4 ; 1 = normale).

| Argument | Type | | Description |
|---|---|---|---|
| `--id` | entier | obligatoire |  |
| `--speed` | nombre | obligatoire |  |

#### `set-volume`  ·  outil MCP `set_volume`

Volume d'un clip vidéo, d'un son ou d'une incrustation (0 = muet, 1 = normal, jusqu'à 2).

| Argument | Type | | Description |
|---|---|---|---|
| `--kind` | clip \| music \| pip | obligatoire |  |
| `--id` | entier | obligatoire |  |
| `--volume` | nombre | obligatoire |  |

#### `set-transition`  ·  outil MCP `set_transition`

Transition à l'entrée d'un clip vidéo (avec le clip précédent).

| Argument | Type | | Description |
|---|---|---|---|
| `--id` | entier | obligatoire |  |
| `--type` | none \| crossfade \| dipToBlack \| wipe \| slide | obligatoire |  |
| `--duration` | nombre | facultatif | Durée en secondes (0,5 par défaut). |

#### `add-text`  ·  outil MCP `add_text`

Ajoute un texte sur l'image : titre, sous-titre, commentaire ou légende, dans l'une des 41 polices embarquées, avec contour, ombre, fond, alignement et place au choix. Sans option : texte blanc en bas au centre.

| Argument | Type | | Description |
|---|---|---|---|
| `--text` | texte | obligatoire |  |
| `--at` | nombre | facultatif | Début, en secondes (playhead par défaut). |
| `--duration` | nombre | facultatif | Durée en secondes (3 par défaut). |
| `--style` | titre \| sous-titre \| commentaire \| legende | facultatif | Style d'usage : fixe l'apparence et la place (voir ci-dessous). Les autres options s'appliquent ensuite. |
| `--look` | classique \| surligne \| contour \| youtube \| neon_rose \| neon_bleu \| etiquette \| alerte \| retro \| bande \| machine \| elegant \| cine \| manuscrit \| dore \| bonbon \| affiche \| pixel \| generique \| carnet \| bd \| signature | facultatif | Habillage tout fait (police, couleurs, effet), sans changer la place. |
| `--font` | texte | facultatif | Police, par son nom : `--font Pacifico`, `--font "Bebas Neue"` (voir [Polices](#polices)). |
| `--size` | small \| medium \| large | facultatif | Taille : petit, moyen, grand. |
| `--scale` | nombre | facultatif | Taille fine, en multiple de `--size` (0,3 à 4 ; 1 par défaut). |
| `--color` | texte | facultatif | Couleur du texte : `#RRGGBB` ou un nom (blanc, noir, jaune, rouge, vert, bleu, violet, rose, orange, cyan, gris, or). |
| `--effect` | none \| shadow \| outline \| neon \| tag \| retro | facultatif | Habillage : aucun, ombre, contour, néon, étiquette, ombre 3D. |
| `--accent` | texte | facultatif | Couleur de l'habillage (contour, halo, étiquette, ombre 3D), comme `--color`. |
| `--background` | true \| false | facultatif | Fond (bandeau) derrière le texte. |
| `--background-color` | texte | facultatif | Couleur du fond, comme `--color` ; `#AARRGGBB` pour la transparence. Active le fond. |
| `--align` | left \| center \| right | facultatif | Alignement : le texte se cale à gauche, au centre ou à droite du cadre. |
| `--position` | haut-gauche \| haut \| haut-droite \| gauche \| centre \| droite \| bas-gauche \| bas \| bas-droite | facultatif | Place toute faite (fixe aussi l'alignement). |
| `--x` | nombre | facultatif | Place horizontale, de 0 (bord gauche) à 1 (bord droit) : le centre du texte, ou son bord gauche/droit s'il est aligné à gauche/droite. |
| `--y` | nombre | facultatif | Place verticale du centre, de 0 (haut) à 1 (bas). |
| `--caps` | true \| false | facultatif | Afficher en majuscules. |
| `--anim-in` | none \| fade \| zoom \| slide \| edge | facultatif | Apparition. |
| `--anim-out` | none \| fade \| zoom \| slide \| edge | facultatif | Disparition. |

```
raccord add-text --text "Été 2026" --at 0 --style titre --font Pacifico
raccord add-text --text "Plage de l'Espiguette" --style legende --at 4
raccord add-text --text "Regardez !" --style commentaire --position haut-droite --color rose
```

#### `edit-text`  ·  outil MCP `edit_text`

Modifie un texte existant : contenu, début, durée, et toute son apparence. Mêmes options que `add-text` ; une option absente ne change rien.

| Argument | Type | | Description |
|---|---|---|---|
| `--id` | entier | obligatoire |  |
| `--text` | texte | facultatif |  |
| `--at` | nombre | facultatif |  |
| `--duration` | nombre | facultatif |  |
| `--style`, `--look`, `--font`… | | facultatif | Comme pour `add-text`. |

```
raccord edit-text --id 12 --font "Bebas Neue" --effect outline --accent noir
raccord edit-text --id 12 --background-color "#CC0A84FF" --align left
```

`get-state` décrit l'apparence de chaque texte avec ces mêmes noms (`font`, `size`, `color`, `effect`, `align`, `x`, `y`…).

##### Styles d'usage

| `--style` | Apparence |
|---|---|
| `titre` | Grand, Montserrat, au centre, apparaît en zoom. |
| `sous-titre` | Petit, Roboto, en bas, sur un fond sombre. |
| `commentaire` | Moyen, Permanent Marker jaune, en haut. |
| `legende` | Petit, Lato, en bas à gauche, aligné à gauche : un lieu, une date. |

##### Polices

Toutes les polices sont dans Raccord : elles marchent hors ligne et l'export montre exactement ce que montre l'aperçu, sur Android comme sur Windows. Le nom se donne tel quel, sans tenir compte des majuscules ni des espaces (`"Great Vibes"`, `greatvibes`).

| Catégorie | Polices |
|---|---|
| Sans-serif | Roboto, Montserrat, Poppins, Open Sans, Lato, Nunito, Oswald, Raleway |
| Serif | Noto Serif, Playfair Display, Merriweather, Lora, EB Garamond, Cinzel, DM Serif Display |
| Manuscrite | Dancing Script, Pacifico, Caveat, Great Vibes, Satisfy, Permanent Marker, Indie Flower, Shadows Into Light |
| Display | Bebas Neue, Anton, Lobster, Bangers, Righteous, Abril Fatface, Luckiest Guy, Alfa Slab One |
| Rétro | Monoton, Press Start 2P, VT323, Audiowide, Orbitron, Bungee |
| Machine à écrire | Courier Prime, Special Elite, Space Mono, Roboto Mono |

#### `undo`  ·  outil MCP `undo`

Annule la dernière modification.

#### `redo`  ·  outil MCP `redo`

Rétablit la modification annulée.

### Exporter

#### `export-video`  ·  outil MCP `export_video`

Exporte le montage en MP4 (H.264 + AAC) et attend la fin. Par défaut dans Vidéos\Raccord. Renvoie le chemin du fichier.

| Argument | Type | | Description |
|---|---|---|---|
| `--height` | entier | facultatif | Définition : 2160, 1080, 720 ou 480 (côté court). Par défaut : taille d'origine. |
| `--fps` | 24 \| 25 \| 30 \| 60 | facultatif | Images par seconde (30 par défaut). |
| `--high-quality` | oui/non | facultatif |  |
| `--path` | texte | facultatif | Facultatif : chemin complet du fichier .mp4 à créer. |
