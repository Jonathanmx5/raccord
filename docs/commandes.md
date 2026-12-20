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
| `--voice` | true \| false | facultatif | Musique : le fichier est une voix off ; la musique baisse quand elle parle (voir `set-voice-ducking`). |

### Monter

#### `select`  ·  outil MCP `select`

Sélectionne un élément (comme un toucher sur la timeline), ou rien.

| Argument | Type | | Description |
|---|---|---|---|
| `--kind` | clip \| text \| music \| pip \| none | obligatoire |  |
| `--id` | entier | facultatif |  |

#### `split`  ·  outil MCP `split`

Coupe en deux au temps donné de la timeline : le clip vidéo, ou un son (musique, voix off, bruitage) avec `--kind music` et son id.

| Argument | Type | | Description |
|---|---|---|---|
| `--time` | nombre | obligatoire | Temps de la coupe, en secondes. |
| `--kind` | texte | facultatif | `clip` (par défaut) ou `music`. |
| `--id` | entier | facultatif | Identifiant du son (voir `get-state`), avec `--kind music`. |

```
raccord split --time 4.5
raccord split --time 6 --kind music --id 12
```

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

#### `set-voice-ducking`  ·  outil MCP `set_voice_ducking`

De combien la musique baisse quand une voix off parle. C'est un réglage du projet, appliqué à l'aperçu comme à l'export. Raccord repère les passages parlés dans la voix : entre deux phrases espacées, la musique remonte. Dans `get-state`, les voix off portent `"voice": true` et le réglage s'appelle `voice_ducking`.

| Argument | Type | | Description |
|---|---|---|---|
| `--level` | off \| light \| medium \| strong | obligatoire | `light` −6 dB, `medium` −10 dB (par défaut), `strong` −16 dB. |

```
raccord set-voice-ducking --level strong
```

#### `freeze-frame`  ·  outil MCP `freeze_frame`

Arrêt sur image : l'image du film au temps `at` (sinon au playhead) reste à l'écran `duration` secondes, sans son, puis le film reprend. Le clip est coupé à cet endroit ; l'arrêt devient un clip à part, que l'on peut rogner, déplacer ou supprimer. Dans `get-state`, il porte `freeze_at` (le temps de l'image figée dans sa vidéo).

| Argument | Type | | Description |
|---|---|---|---|
| `--at` | nombre | facultatif | Temps dans le montage, en secondes. |
| `--duration` | nombre | facultatif | Durée de l'arrêt, en secondes (2 par défaut, de 0,1 à 10). |

```
raccord freeze-frame --at 4.5 --duration 1.5
```

#### `reverse-clip`  ·  outil MCP `reverse_clip`

Lit un clip vidéo à l'envers, son compris. Raccord fabrique une copie inversée du clip (cela prend quelques secondes) et la monte à sa place, avec la même vitesse, les mêmes filtres et la même transition. `undo` revient à l'endroit.

| Argument | Type | | Description |
|---|---|---|---|
| `--id` | entier | obligatoire | Identifiant du clip. |

#### `clean-voice`  ·  outil MCP `clean_voice`

Nettoie une voix off : le souffle et le bruit de fond sont retirés, et le volume de la parole est réglé, sans saturation. Tous les extraits de la même prise passent à la version nettoyée ; la prise d'origine est gardée, et `undo` y revient. Fonctionne sur les voix enregistrées dans Raccord et sur les fichiers WAV.

| Argument | Type | | Description |
|---|---|---|---|
| `--id` | entier | obligatoire | Identifiant du son (`music` dans `get-state`). |

#### `auto-captions`  ·  outil MCP `auto_captions`

Sous-titres automatiques : la parole des clips et des voix off est transcrite sur l'ordinateur (rien n'est envoyé en ligne), puis posée en sous-titres calés sur le montage. Les sous-titres existants sont remplacés. La musique n'est pas écoutée.

| Argument | Type | | Description |
|---|---|---|---|
| `--language` | fr \| en \| auto | facultatif | Langue parlée (`fr` par défaut). |

#### `set-transition`  ·  outil MCP `set_transition`

Transition à l'entrée d'un clip vidéo (avec le clip précédent).

| Argument | Type | | Description |
|---|---|---|---|
| `--id` | entier | obligatoire |  |
| `--type` | none \| crossfade \| dipToBlack \| wipe \| slide | obligatoire |  |
| `--duration` | nombre | facultatif | Durée en secondes (0,5 par défaut). |

#### `add-text`  ·  outil MCP `add_text`

Ajoute un texte sur l'image : titre, sous-titre, commentaire ou légende, dans l'une des 41 polices embarquées, avec contour, ombre, fond, alignement et place au choix, et en 3D (perspective, relief, générique qui défile). Sans option : texte blanc en bas au centre.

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
| `--anim-in` | none \| fade \| zoom \| slide \| edge \| flip \| spin \| depth | facultatif | Apparition. `flip` : bascule 3D (le texte se redresse) ; `spin` : un tour sur lui-même ; `depth` : arrive depuis le fond. |
| `--anim-out` | mêmes valeurs | facultatif | Disparition. |
| `--preset-3d` | plat \| sol \| mur-gauche \| mur-droit \| generique \| bascule \| extrude \| relief-or \| affiche | facultatif | Préréglage 3D (voir [Textes en 3D](#textes-en-3d)). Une place donnée par `--x`, `--y` ou `--position` l'emporte sur la sienne. |
| `--rotate-x` | nombre | facultatif | Bascule en degrés (-180 à 180) : positif, le haut part en arrière (texte posé au sol). |
| `--rotate-y` | nombre | facultatif | Pivot en degrés (-180 à 180) : positif, la droite part en arrière (texte contre un mur à gauche). |
| `--rotate-z` | nombre | facultatif | Rotation à plat en degrés, sens horaire. |
| `--perspective` | nombre | facultatif | Force de la perspective, de 0 (aucune) à 1 (très marquée) ; 0,5 par défaut. |
| `--depth` | nombre | facultatif | Épaisseur du relief (la tranche des lettres), de 0 (aucun) à 1. |
| `--depth-angle` | nombre | facultatif | Direction de la tranche en degrés : 0 à droite, 90 en bas (45 par défaut). |
| `--depth-color` | texte | facultatif | Couleur de la tranche, comme `--color`. |
| `--crawl` | true \| false | facultatif | Défile vers l'horizon pendant toute la durée du texte, comme un générique spatial. |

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

##### Textes en 3D

Raccord dessine la 3D lui-même, image par image : l'aperçu et l'export sont identiques, sur Windows comme sur Android. L'œil est face au centre du cadre : ce qui s'éloigne file vers ce centre.

| `--preset-3d` | Effet |
|---|---|
| `plat` | Sans 3D (retire la 3D d'un texte). |
| `sol` | Couché sur le sol, il fuit vers l'horizon ; placé en bas. |
| `mur-gauche`, `mur-droit` | Plaqué contre un mur, à gauche ou à droite. |
| `generique` | Incliné, il défile vers l'horizon pendant toute sa durée, comme un générique spatial. |
| `bascule` | Légèrement penché vers l'arrière, de trois quarts. |
| `extrude` | Lettres en relief, tranche sombre. |
| `relief-or` | Relief marqué, tranche dorée, de trois quarts. |
| `affiche` | Grand relief vers le bas, comme une affiche de film. |

```
raccord add-text --text "Été 2026" --style titre --preset-3d relief-or
raccord add-text --text "Il y a bien longtemps…" --duration 12 --preset-3d generique --color jaune
raccord edit-text --id 12 --rotate-x 60 --perspective 0.8
raccord edit-text --id 12 --depth 0.6 --depth-color "#B8860B" --anim-in flip
```

`get-state` décrit la 3D d'un texte avec ces mêmes noms (`rotate_x`, `perspective`, `depth`…, et `preset_3d` s'il en suit un).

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

#### `apply-text-style`  ·  outil MCP `apply_text_style`

Applique à tout le film le format d'un texte. Sa position, sa taille, sa police, sa couleur et sa 3D passent sur les autres textes du même style d'usage, ou sur tous les textes. La couleur comprend l'ombre, le contour, le néon et le fond. Le contenu, les horaires et les animations de chaque texte ne changent pas. Une seule annulation (`undo`) défait tout.

| Argument | Type | | Description |
|---|---|---|---|
| `--id` | entier | obligatoire | Le texte modèle. |
| `--scope` | same-style \| all | facultatif | `same-style` (par défaut) : les textes du même style d'usage que le modèle (tous les titres, tous les commentaires…). `all` : tous les textes. Les GIF, les cartes et les bandes ne sont jamais touchés. |
| `--properties` | position \| size \| font \| color \| 3d | facultatif | Ce qu'il faut appliquer, une ou plusieurs valeurs (toutes par défaut). `position` comprend l'alignement ; `size` la taille fine ; `font` les majuscules ; `3d` la rotation, la perspective, le relief et le défilement. |

```
raccord apply-text-style --id 12
raccord apply-text-style --id 12 --scope all --properties font color
raccord apply-text-style --id 12 --properties position
raccord apply-text-style --id 12 --properties 3d
```

Un texte garde le style d'usage qu'il a reçu (`--style`, ou le choix « Usage » dans l'inspecteur), même si on retouche ensuite sa police ou sa couleur ; `get-state` l'indique dans `style`. Dans Raccord, la même action se trouve en bas de l'inspecteur d'un texte : « Appliquer à tout le film ».

#### `set-keyframe`  ·  outil MCP `set_keyframe`

Pose (ou met à jour) une **image clé** sur un texte ou une image, à un instant du film : sa place, sa taille, sa rotation et son opacité à ce moment-là. Entre deux images clés, Raccord fait le mouvement (déplacement, zoom, rotation, fondu), à l'identique dans l'aperçu et dans l'export. Les valeurs non indiquées gardent celles du moment.

| Argument | Type | | Description |
|---|---|---|---|
| `--id` | entier | obligatoire | Le texte ou l'image (voir `get-state`). |
| `--time` | nombre | obligatoire | Instant du film, en secondes, pendant que le calque est à l'écran. |
| `--x` | nombre | facultatif | Place horizontale, 0 (bord gauche) à 1 (bord droit), comme dans `add-text` ; de -1 à 2 pour entrer ou sortir du cadre. |
| `--y` | nombre | facultatif | Place verticale, 0 (haut) à 1 (bas) ; de -1 à 2. |
| `--scale` | nombre | facultatif | Taille : 1 = normale, 2 = deux fois plus grand, 0.5 = moitié. |
| `--rotation` | nombre | facultatif | Rotation en degrés, sens horaire. |
| `--opacity` | nombre | facultatif | Opacité, de 0 (invisible) à 1. |
| `--ease` | linear \| ease-in \| ease-out \| ease-in-out | facultatif | Courbe vers l'image clé suivante : régulière, qui accélère, qui ralentit, ou douce. |

Un titre affiché de 0 à 8 s, qui reste au centre, grossit entre 2 et 4 s, puis sort par la droite :

```
raccord add-text --text "Été 2026" --style titre --at 0 --duration 8
raccord set-keyframe --id 2 --time 2 --scale 1
raccord set-keyframe --id 2 --time 4 --scale 2 --ease ease-out
raccord set-keyframe --id 2 --time 6 --scale 2
raccord set-keyframe --id 2 --time 7.5 --x 1.6
```

`get-state` liste les images clés de chaque calque (`keyframes`, au temps du film). Un texte animé est dessiné à sa plus grande taille : il reste net même très agrandi. Les sous-titres automatiques, les cartes et les bandes ne s'animent pas.

Dans Raccord, la section **Animation** de l'inspecteur d'un texte fait la même chose : placez le playhead, touchez **Image clé ◆**, avancez, puis déplacez ou pincez le texte sur l'aperçu (ou réglez les curseurs) : une nouvelle image clé se pose. Les ◆ se déplacent sur la timeline en les glissant.

#### `remove-keyframes`  ·  outil MCP `remove_keyframes`

Retire l'image clé posée au temps donné ; sans `--time`, retire toutes les images clés du calque, qui redevient immobile.

| Argument | Type | | Description |
|---|---|---|---|
| `--id` | entier | obligatoire | Le texte ou l'image. |
| `--time` | nombre | facultatif | Instant du film, en secondes. |

```
raccord remove-keyframes --id 2 --time 6
raccord remove-keyframes --id 2
```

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
| `--level-audio` | oui/non | facultatif | Volume égalisé à −14 LUFS (le niveau de YouTube et Instagram), sans saturation. Oui par défaut ; `--level-audio false` garde le son tel qu'il est mixé. |
| `--path` | texte | facultatif | Facultatif : chemin complet du fichier .mp4 à créer. |
