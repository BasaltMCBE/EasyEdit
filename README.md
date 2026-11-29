# EasyEdit

Édition du monde en volume pour [Basalt](https://github.com/BasaltMCBE/basalt), le serveur Minecraft Bedrock en Rust : sélection à la baguette, remplissage, remplacement, formes, copier-coller, annulation. Les opérations de plusieurs millions de blocs se font par tranches, sans bloquer le serveur.

## Installer

1. Téléchargez la dernière version sur [le catalogue de plugins de Basalt](https://basalt-mcbe.net/plugins.html?nom=EasyEdit).
2. Décompressez-la dans le dossier `plugins/` de votre serveur (vous obtenez `plugins/EasyEdit/`).
3. Tapez `reload` dans la console.

Réservé aux opérateurs par défaut (permission `easyedit.use`). Les réglages sont dans `plugin_data/EasyEdit/config.yml`, créé au premier lancement.

## Commandes

| Commande | Ce qu'elle fait |
|---|---|
| `/wand` | Donne la baguette de sélection (hache en bois) |
| `/pos1` | Premier coin de la sélection, là où vous êtes |
| `/pos2` | Second coin de la sélection, là où vous êtes |
| `/size` | Affiche la sélection en cours |
| `/set` | Remplit la sélection |
| `/replace` | Remplace un bloc par un autre dans la sélection |
| `/walls` | Construit les quatre murs de la sélection |
| `/sphere` | Sphère pleine autour de vous |
| `/hsphere` | Sphère creuse autour de vous |
| `/cyl` | Cylindre plein sous vos pieds |
| `/hcyl` | Cylindre creux sous vos pieds |
| `/copy` | Copie la sélection, par rapport à votre position |
| `/cut` | Copie la sélection puis la vide |
| `/paste` | Colle ce qui a été copié, par rapport à votre position |
| `/stack` | Répète la sélection dans une direction |
| `/move` | Déplace la sélection dans une direction |
| `/count` | Compte les blocs de la sélection |
| `/undo` | Annule votre dernière opération |
| `/redo` | Refait l'opération annulée |
| `/easyedit` | Liste les commandes d'EasyEdit |

## Publier une nouvelle version

Changez `version` dans `plugin.yml`, publiez une release GitHub (par exemple `v1.0.1`), puis
soumettez-la sur la page « Publier un plugin » du site.

## Licence

MIT, comme Basalt.
