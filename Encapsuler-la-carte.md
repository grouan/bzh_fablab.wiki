# // Intégrez
Pour intégrer la Carte à votre site web, copiez le code d'encapsulation (_embed code_) suivant :

```html
<iframe width="800" height="600" src="https://grouan.fr/maplabbzh/fablabs_bretagne.php" name="Carte des FabLabs & Tiers-Lieux de Bretagne - Guillaume Rouan - 2015" style="border:0px;"></iframe>
```

Puis collez-le (en mode HTML) au sein de votre article, de votre template, de votre colonne...

# // Adaptez
Vous avez la main côté personnalisation, en modifiant :
* les dimensions de la carte : `width="800"` et `height="600"` pour une carte en 800 pixels de large sur 600 pixels de haut
* le style CSS : `style="border:0px;"` pour ne pas ajouter de bordure
* le rendu visuel Mapbox en ajoutant à l'URL : `?mapbox=` + `streets`, `light`, `dark`, `satellite`, `streets-satellite`, `wheatpaste`, `streets-basic`, `comic`, `outdoors`, `run-bike-hike`, `pencil`, `pirates`, `emerald`, `high-contrast`
* le zoom via le scroll de la souris en ajoutant à l'URL : `?swz=` + `true` ou `false` (vous pouvez combiner les filtres ainsi : `?mapbox=xxx&swz=xxx`)