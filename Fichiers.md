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

Si vous souhaitez adapter cette carte à votre sauce, pensez à modifier les paramètres de compte **<a href="http://www.mapbox.com/" target="_blank">Mapbox</a>** avant usage :

* <code>ACCESS_TOKEN = 'XXX';</code> : remplacer XXX par l'Access Token de votre compte perso Mapbox,
* <code>L.tileLayer(MB_URL, {attribution: MB_ATTR, id: 'YYY' }).addTo(map);</code> : remplacer YYY par l'identifiant du fond de carte Mapbox que vous souhaitez utiliser.