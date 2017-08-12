Les fichiers se trouvent ici :octocat: https://github.com/grouan/bzh_fablab<br />
Détail des fichiers :

## // img
Dossier contenant les images nécessaires à l'affichage des informations de chaque Pôle sur la carte. Le sous-dossier `wiki` est utilisé pour les visuels du présent wiki et n'est donc pas indispensable.

## // map_bzh_fablab.geojson
Données `GeoJSON` des [FabLabs, MakerSpaces, HackerSpaces, Tiers-Lieux, Asso Usages numériques (...)](/grouan/bzh_fablab/wiki/Nomenclature) de Bretagne. Elles détaillent notamment :
* le nom du Pôle
* le type
* l'adresse précise, avec CP et ville
* le site web
* le profil Twitter
* le profil Facebook
* le courriel
* le flux RSS
* les coordonnées GPS précises

:warning: _Les Espaces Publics Numériques (EPN) ne sont pas recensés, car des listings existent déjà et de longue date._

## // fablabs_bzh_liste.php
Fichier permettant l'affichage sous forme de liste. Il utilise le fichier `GeoJSON` directement depuis le repository :octocat:Github pour afficher les informations en temps réel. Chaque modification est instantanément mise à jour. L'affichage vous permet ainsi de <b>trier</b> les différents éléments (par noms, par ville, par type...).

## // fablabs_bretagne.php
Fichier permettant l'affichage de la carte. Il utilise également le fichier `GeoJSON` sur :octocat:Github pour un affichage temps réel.

+ Package <code>img</code> comprenant les images PNG des différents marqueurs et icones des réseaux sociaux.

+ Mêmes paramétrages que pour la v.1, et toujours fonctionnel sous CMS.