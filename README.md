# Où sont les casernes de pompiers de Londres ?

**En bref :** une carte interactive qui montre les **113 casernes** des pompiers de Londres (la *London Fire Brigade*, ou LFB). Les points bleus sont les 103 casernes en service. Les points rouges sont les **10 casernes fermées en 2014** pour faire des économies.

**[Ouvrir la carte](https://labarth3.github.io/LFB-Map/)**

## Comment lire la carte

- **Cliquez sur un point** pour voir le nom de la caserne, son adresse et son arrondissement.
- **Zoomez** avec la molette ou les boutons + et −.
- **Le panneau en haut à droite** permet d'afficher ou de masquer les casernes en service et les casernes fermées.

## Pourquoi cette carte ?

Elle accompagne mon analyse des temps d'intervention des pompiers de Londres, [LFB Intelligence](https://github.com/Labarth3/lfb-intelligence). Les pompiers ont pour objectif d'arriver sur place en moins de 6 minutes, et l'analyse montre que **la distance jusqu'à la caserne la plus proche explique l'essentiel des retards**.

La carte rend ça visible :

- **Au centre**, les casernes sont serrées les unes contre les autres.
- **En périphérie**, elles sont plus espacées. Les camions y mettent en moyenne **48 secondes de plus** à arriver.
- **Les casernes fermées en 2014** (Belsize, Bow, Clerkenwell, Downham, Kingsland, Knightsbridge, Silvertown, Southwark, Westminster, Woolwich) étaient pourtant parmi les plus rapides : 5,2 minutes en moyenne, contre 5,9 minutes pour celles restées ouvertes.

Pour voir les casernes superposées à la densité de population de chaque quartier, voir [LFB London Density Heatmap](https://github.com/Labarth3/LFB_London_Density_Heatmap).

## Contenu du dépôt

| Fichier | Contenu |
| --- | --- |
| `index.html` | La carte. Il suffit de l'ouvrir dans un navigateur. |
| `data/lfb_stations.csv` | La liste des 113 casernes (nom, adresse, arrondissement, coordonnées GPS, en service ou fermée), réutilisable dans Excel ou tout autre outil. |

## Sources

- Liste et adresses des casernes : London Fire Brigade
- Fermetures de 2014 : *Fifth London Safety Plan*, le plan de sécurité de Londres adopté en 2013

## Outils

Python et la bibliothèque folium, qui produit des cartes Leaflet (la technologie de carte interactive utilisée par de nombreux sites).

---

**Rayan Belharat** · Data Analyst
