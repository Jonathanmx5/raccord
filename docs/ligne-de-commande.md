# Raccord en ligne de commande

La commande `raccord` pilote Raccord pour PC depuis un terminal (PowerShell, Invite de commandes, Windows Terminal) ou un script : créer un projet, importer des rushes, couper, titrer, exporter. Elle est pratique pour automatiser des montages répétitifs, et pour les IA qui travaillent dans un terminal.

## Installer

La commande est fournie avec Raccord pour PC (`Raccord-Setup-x.y.z.exe`). Pendant l'installation, laissez cochée la case **Commande « raccord » dans les terminaux** : le dossier de l'outil est ajouté à votre PATH. Ouvrez ensuite un **nouveau** terminal :

```powershell
raccord --version
```

L'outil est installé dans `%LOCALAPPDATA%\Programs\Raccord\bin\raccord.exe`, et la désinstallation de Raccord le retire du PATH.

## Activer le pilotage

Par sécurité, rien ne peut piloter Raccord tant que vous ne l'avez pas autorisé :

1. Ouvrez Raccord, puis **Réglages** (l'engrenage de l'accueil).
2. Dans **Intelligence artificielle**, activez **Autoriser les IA à piloter Raccord**.

C'est tout : la commande lit elle-même le jeton secret dans les réglages de Raccord, rien n'est à copier. Vérifiez :

```powershell
raccord status
```

```
Pilotage autorisé : oui
Raccord joignable : oui (http://127.0.0.1:47800/mcp)
Projet ouvert : aucun
```

Raccord doit être **ouvert** pendant que vous l'utilisez : `raccord start` le lance si besoin et attend qu'il soit prêt. Vous voyez chaque modification en direct dans sa fenêtre.

## Utilisation

```
raccord <commande> [--argument valeur …] [--json] [--out FICHIER]
```

| Commande | Rôle |
|---|---|
| `raccord start` | Ouvre Raccord et attend qu'il soit prêt. |
| `raccord status` | Indique si Raccord répond, et quel projet est ouvert. |
| `raccord tools` | Liste toutes les commandes. |
| `raccord help <commande>` | Détaille les arguments d'une commande. |
| `raccord <commande> …` | Exécute une commande de montage (voir la [référence](commandes.md)). |

- Les noms s'écrivent avec des tirets ou des soulignés : `import-media` et `import_media` sont équivalents.
- Les arguments s'écrivent `--nom valeur` ou `--nom=valeur`. Plusieurs valeurs à la suite forment une liste : `--paths a.mp4 b.mp4`.
- Les nombres acceptent le point ou la virgule : `--time 4.5` ou `--time 4,5`.
- `--json` affiche la réponse brute (pratique dans un script) ; `--out` choisit où enregistrer l'image de `get-preview-image`.

### Codes de sortie

| Code | Signification |
|---|---|
| `0` | Réussi. |
| `1` | Refusé par Raccord (par exemple : rien à couper à ce temps). Le message dit pourquoi. |
| `2` | Commande mal écrite. |
| `3` | Raccord injoignable : pas ouvert, ou pilotage non autorisé. |

## Exemple : un montage complet

```powershell
raccord start
raccord new-project --name "Week-end à Annecy"
raccord import-media --kind video --paths "D:\Rushes\lac.mp4" "D:\Rushes\vieille-ville.mp4" "D:\Rushes\coucher.mp4"
raccord import-media --kind music --paths "D:\Musique\ete.mp3" --at 0
raccord get-state
raccord split --time 6
raccord set-transition --id 2 --type crossfade --duration 0.5
raccord add-text --text "Annecy, juillet 2026" --at 0 --duration 3 --style titre --font "Playfair Display"
raccord get-preview-image --time 1 --out apercu.png
raccord export-video --height 1080 --fps 30
```

`get-state` affiche le montage en JSON : vous y trouvez les identifiants (`id`) des clips, des textes et des sons, utiles pour `trim-clip`, `set-speed`, `delete`, etc.

Le fichier exporté va dans **Vidéos › Raccord** ; `--path` choisit un autre emplacement (un fichier `.mp4` qui n'existe pas encore : Raccord n'écrase jamais un fichier) :

```powershell
raccord export-video --height 720 --path "D:\Exports\annecy-720p.mp4"
```

## Exemple : script PowerShell

Monter chaque dossier de rushes en un film :

```powershell
foreach ($dossier in Get-ChildItem "D:\Rushes" -Directory) {
    $videos = (Get-ChildItem $dossier.FullName -Filter *.mp4 | Sort-Object Name).FullName
    raccord new-project --name $dossier.Name
    raccord import-media --kind video --paths @videos
    raccord add-text --text $dossier.Name --at 0 --duration 3
    raccord export-video --height 1080 --path "D:\Films\$($dossier.Name).mp4"
    if ($LASTEXITCODE -ne 0) { Write-Warning "Échec pour $($dossier.Name)" }
}
```

## En cas de problème

| Message | Que faire |
|---|---|
| « Le pilotage de Raccord n'est pas activé » | Activez l'option dans **Réglages › Intelligence artificielle**. |
| « Raccord n'est pas ouvert » | Lancez Raccord, ou `raccord start`. |
| « Aucun projet n'est ouvert » | `raccord list-projects`, puis `raccord open-project --name …` ou `raccord new-project`. |
| « Raccord refuse le jeton » | Les réglages de Raccord ont changé : fermez et rouvrez Raccord, puis réessayez. |
| `raccord` n'est pas reconnu | Ouvrez un nouveau terminal après l'installation, ou réinstallez en cochant la case de la ligne de commande. |

## Sécurité

- Le serveur de Raccord n'écoute que sur **votre ordinateur** (127.0.0.1) : il est inaccessible depuis le réseau et Internet.
- Chaque requête doit présenter le **jeton secret** stocké dans `%LOCALAPPDATA%\Raccord\ia.json`, lisible seulement par votre compte Windows.
- Les pages web ne peuvent pas l'utiliser : toute requête venant d'un navigateur est refusée.
- **Réglages › Intelligence artificielle › Changer le jeton** invalide l'ancien jeton ; désactiver l'option arrête le serveur.

Voir aussi : [référence des commandes](commandes.md) · [brancher une IA](ia.md).
