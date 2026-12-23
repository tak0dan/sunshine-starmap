[English](README.md) | [Українська](README.uk.md) | [Español](README.es.md) | [Français](README.fr.md)

# SunshineOS Starmap

La Starmap de Calamares permet à l'installateur de choisir un Sun et, pour Betelgeuse, toute combinaison de ses sept lunes (moons). Chaque Sun publié reste un flavor sélectionnable de l'ISO partagée de SunshineOS ; Sirius, Priorus et Eirwen ne sont pas des ISO de publication séparées. Priorus est le Sun Arch en ligne uniquement qui garde la base du système sous pacman et ajoute le flux de paquets distinct `sunshine-portage`. Midra est affiché comme un futur Sun basé sur Gentoo et reste désactivé jusqu'à ce que son installateur natif soit prêt.

Sirius et Eirwen ne sont activés que tant que l'installateur live peut joindre le cache binaire de Nix. Leurs étoiles sont grises et désactivées hors ligne. Les deux proposent deux réglages facultatifs, décochés par défaut : autoriser les logiciels non libres et l'interface en ligne de commande expérimentale de Nix (`nix-command`). Les flakes restent désactivés. Eirwen reste une installation NixOS avec un simple `configuration.nix`.

Le JSON de `flavors/` est la source de vérité partagée de la Starmap pour les descriptions, la palette, la position, le graphe explicite `connected_to`, les options, les lunes, la stabilité et les lots de bureaux par défaut. Les méthodes d'installation sont déclarées séparément dans `install-methods.json` ; la Starmap charge ce fichier pour déterminer quels Suns prennent en charge l'installation hors ligne et en ligne. Eirwen est connecté à Sirius ; les autres soleils actuels se connectent à Sol.

Après Utilisateurs, l'installateur affiche la Starmap, le bureau principal, les lots de bureaux/gestionnaires de fenêtres supplémentaires, puis Apps. Sur les Suns basés sur Arch, les utilisateurs choisissent un DE/WM principal et peuvent installer plusieurs lots supplémentaires. Les valeurs par défaut viennent du Sun et des Moons sélectionnés ; les choix facultatifs peuvent être retirés, et les dépendances requises des applications restent sélectionnées. L'étape Apps ajoute les lots de bureaux sélectionnés au plan de paquets. Polaris démarre avec XFCE, la boîte à outils de pentest et la configuration du dépôt BlackArch sélectionnés. Eirwen et Midra utilisent leurs propres backends système natifs au lieu des lots de bureaux Arch ; Priorus partage le flux de paquets et de bureaux d'Arch.

Le filtre de publication de la Starmap est ordonné Stable → Beta → Alpha → Preview ; chaque niveau inclut les Suns de ce niveau et de tous les niveaux plus stables. La bascule de méthode d'installation filtre les Suns qui s'installent aussi hors ligne ou ceux qui ne s'installent qu'en ligne. Tous les identifiants de Sun doivent figurer dans `install-methods.json`.

## Commandes

```text
sunshine-flavor list
sunshine-flavor current [--root DIR]
sunshine-flavor moons [ID] [--root DIR]
sunshine-flavor estimate ID [--moons a,b,c]
sunshine-flavor apply ID [--root DIR] [--online | --offline] [--moons a,b,c] [--options allow-unfree,experimental-features] [--apps id,id]
sunshine-flavor finish [--root DIR]
```

Calamares écrit `/run/sunshine-flavor` sur trois lignes : l'id du Sun, les ids des lunes sélectionnées, puis les ids des options sélectionnées. Les sélections de l'étape bureau sont enregistrées en JSON appartenant à root et fusionnées dans le plan de paquets d'Apps. L'installateur ne transmet à `sunshine-flavor` que les ID des applications sélectionnées ; les installations manuelles sans page Apps conservent les valeurs par défaut du Sun et des Moons.

Avant qu'une nouvelle installation ne modifie les partitions du disque, `estimate` résout les paquets sélectionnés et budgète à la fois les archives à télécharger et les fichiers installés avec 25 % de marge. Il inclut les dépendances et les paquets sélectionnés par les applications du catalogue. Les installations hors ligne reportent les paquets de l'édition à la première mise à jour ; elles n'ajoutent donc aucun espace de paquets à l'estimation préalable.

## Tests

Exécutez `tests/run.sh` pour les tests unitaires du paquet. Le dépôt SunshineOS teste aussi la configuration de Calamares, la gestion des options Nix, toutes les combinaisons de Sun et de lunes, et le déroulement de l'installateur.


Eirwen récupère ses visuels épinglés depuis sunshineos-wallpapers pendant la vérification préalable en ligne de l'installateur ; il n'installe pas de paquet de visuels Arch dans la cible temporaire.

Priorus est un Sun Beta et ne peut être sélectionné que lorsque l'installateur a accès à internet. Sa configuration de Portage s'exécute dans une étape Calamares distincte, qui s'arrête à la première erreur, après la configuration partagée du flavor, afin qu'un échec de synchronisation de l'arbre Gentoo ou de vérification de propriété ne puisse pas être signalé comme une installation réussie.

Midra est une entrée de la feuille de route pour un système Gentoo Stage 3 avec un interpréteur de commandes de style pacman reposant sur Portage. Elle est volontairement marquée indisponible dans la carte et ne peut pas être sélectionnée par l'installateur. Sa palette jaune soufre toxique, son éclipse à centre noir et ses visuels de flamme du frénésie sont en cours de développement avant une version ultérieure.
