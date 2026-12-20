# Brancher une IA sur Raccord

Raccord pour PC peut être piloté par une IA : vous lui demandez « monte mes vidéos de vacances avec un titre et exporte en 1080p », et elle le fait dans Raccord, sous vos yeux. Raccord utilise pour cela le **Model Context Protocol (MCP)**, le standard ouvert que comprennent Claude et de nombreux autres assistants.

Sur Android comme sur PC, l'éditeur est aussi **lisible par les lecteurs d'écran et les assistants qui voient l'écran** : chaque clip de la timeline, l'aperçu, les outils et les curseurs portent un nom (« Clip 2 sur 5 : plage.mp4, 3,0 s, de 3,0 s à 6,0 s ») et peuvent être actionnés.

## 1. Autoriser le pilotage

1. Ouvrez Raccord sur votre PC, puis **Réglages**.
2. Dans **Intelligence artificielle**, activez **Autoriser les IA à piloter Raccord**.
3. Deux boutons apparaissent :
   - **Copier la commande Claude Code** ;
   - **Copier la configuration MCP**, pour les autres applications.

Laissez Raccord ouvert pendant que l'IA travaille.

## 2. Brancher l'IA

### Claude Code

Collez dans un terminal la commande copiée. Elle a cette forme :

```powershell
claude mcp add --transport http raccord http://127.0.0.1:47800/mcp --header "Authorization: Bearer VOTRE_JETON"
```

Puis demandez simplement, dans Claude Code : *« Avec Raccord, crée un projet "Annecy", importe les vidéos de D:\Rushes\Annecy, ajoute un titre et exporte en 1080p. »*

Claude Code peut aussi utiliser la [ligne de commande](ligne-de-commande.md) `raccord`, sans configuration.

### Autres applications compatibles MCP

Collez la configuration copiée dans le fichier de configuration MCP de l'application. Elle a cette forme :

```json
{
  "mcpServers": {
    "raccord": {
      "type": "http",
      "url": "http://127.0.0.1:47800/mcp",
      "headers": { "Authorization": "Bearer VOTRE_JETON" }
    }
  }
}
```

Le serveur suit la spécification MCP « Streamable HTTP » (versions 2024-11-05, 2025-03-26 et 2025-06-18) et répond en JSON.

## 3. Ce que l'IA peut faire

32 outils, décrits dans la [référence des commandes](commandes.md) :

- **Projets** : lister, ouvrir, créer, fermer, renommer.
- **Voir** : l'état complet du montage en JSON (`get_state`), l'image de l'aperçu à n'importe quel temps (`get_preview_image`, en PNG), lecture et pause.
- **Importer** : vidéos, photos, musiques et sons de l'ordinateur.
- **Monter** : sélectionner, couper, supprimer, rogner, déplacer, vitesse, volume, arrêt sur image, lecture à l'envers, transitions, textes (polices, styles, 3D, « appliquer à tout le film »), mouvements et zooms par images clés, sous-titres automatiques, annuler et rétablir.
- **Son** : voix off nettoyée, musique qui baisse quand la voix parle.
- **Exporter** : MP4 en taille d'origine, 1080p, 720p ou 480p, à 24, 25, 30 ou 60 images par seconde, au volume égalisé.

L'IA voit le résultat grâce à `get_preview_image` : elle peut vérifier un cadrage ou un titre avant d'exporter. Vous gardez la main : tout se voit dans la fenêtre de Raccord, et chaque modification s'annule avec **Annuler**.

Pas encore accessibles aux IA : les filtres et la couleur, les thèmes et modèles, les incrustations, la carte de voyage, les sous-titres automatiques.

## Sécurité et vie privée

- **Désactivé par défaut.** Rien ne peut piloter Raccord sans votre autorisation, et désactiver l'option arrête le serveur.
- **Local uniquement.** Le serveur n'écoute que sur votre ordinateur (127.0.0.1). Vos vidéos ne sont pas envoyées par Raccord : c'est l'IA que vous branchez qui décide de ce qu'elle transmet à son propre service. Une IA en ligne reçoit par exemple les images de l'aperçu qu'elle demande.
- **Jeton secret.** Chaque requête doit présenter le jeton ; **Changer le jeton** invalide l'ancien.
- **Pas de pages web.** Les requêtes venant d'un navigateur sont refusées : un site ne peut pas piloter Raccord à votre insu.
- **Fichiers.** L'IA peut importer les médias dont elle connaît le chemin, et exporter dans un **nouveau** fichier `.mp4` : Raccord refuse d'écraser un fichier existant, et n'offre aucune commande pour effacer ou lire vos autres fichiers.

Voir aussi : [ligne de commande](ligne-de-commande.md) · [référence des commandes](commandes.md).
