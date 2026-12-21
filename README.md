# Carte des casernes de la London Fire Brigade

Carte interactive des **113 casernes de la London Fire Brigade** : 103 actives (en bleu) et les **10 fermées lors de la réforme de 2014** (en rouge). Chaque point affiche le nom de la caserne, son adresse et son borough.

**[Ouvrir la carte](https://labarth3.github.io/LFB-Map/)**

Ce dépôt fait partie de mon projet [LFB Intelligence](https://github.com/Labarth3/lfb-intelligence) sur les temps de réponse de la LFB (bootcamp Data Analyst DataScientest, 2026). La version croisée avec la densité de population est dans [LFB London Density Heatmap](https://github.com/Labarth3/LFB_London_Density_Heatmap).

## Ce que la carte permet de voir

- Le **maillage des casernes** : très dense dans Inner London, plus lâche en périphérie, ce qui explique en partie l'écart de **48 secondes** de temps de réponse entre Inner et Outer London.
- Les **casernes fermées en 2014** (Belsize, Bow, Clerkenwell, Downham, Kingsland, Knightsbridge, Silvertown, Southwark, Westminster, Woolwich). Dans l'analyse, ces casernes affichaient de meilleurs résultats (5,2 min, 72 % sous les 6 minutes) que celles restées ouvertes (5,9 min, 62 %).

Les deux groupes sont des couches activables dans le panneau en haut à droite.

## Contenu

```
├── index.html             Carte (Leaflet, générée avec folium)
└── data/lfb_stations.csv  Les 113 casernes : nom, adresse, borough, latitude, longitude, statut
```

Le fichier CSV permet de réutiliser les données sans passer par la carte.

## Sources

- Liste et adresses des casernes : London Fire Brigade
- Fermetures 2014 : *Fifth London Safety Plan* (LFEPA)

## Stack

Python · pandas · folium (Leaflet)

---

**Rayan Belharat** · Data Analyst
