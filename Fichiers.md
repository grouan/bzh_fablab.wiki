Ce projet comprend un ensemble de fichiers dont voici le détail :

## // img
Dossier contenant les images nécessaires à l'affichage des informations de chaque Pôle sur la carte. Le sous-dossier `wiki` est utilisé pour les visuels du présent wiki et n'est donc pas indispensable.

## // map_bzh_fablab.geojson
Données **GeoJSON** des [FabLabs, MakerSpaces, HackerSpaces, Tiers-Lieux, Asso Usages numériques (...)](/grouan/bzh_fablab/wiki/Nomenclature) de Bretagne. Elles détaillent notamment :
* le nom du Pôle
* le type
* l'adresse précise, avec CP et ville
* le site web
* le profil Twitter
* le profil Facebook
* le courriel
* le flux RSS
* les coordonnées GPS précises

:warning: Les Espaces Publics Numériques (EPN) ne sont pas resencés, car des listings existent déjà et de longue date.

## // fablabs_bzh_liste.php
Vous pouvez accéder à l'ensemble de ces références sous forme de liste. L'affichage vous permet ainsi de <b>trier</b> les différents éléments (par noms, par ville, par type...). Les sources sont les mêmes que pour la carte, ce qui garanti une mise à jour en temps réel !

## // fablabs_bretagne.php
+ Lien direct : le fichier <code>fablabs_bretagne.php</code> récupère automatiquement les sources et les images depuis le dépôt Github

+ Package <code>img</code> comprenant les images PNG des différents marqueurs et icones des réseaux sociaux.

+ Mêmes paramétrages que pour la v.1, et toujours fonctionnel sous CMS.