# GareN'Go

Site qui valorise les données ouvertes sur le tourisme ferroviaire en Bretagne : quelles villes rejoindre en train, en combien de temps, et combien de CO₂ on économise par rapport à la voiture.

Projet réalisé dans le cadre de l'**Open Data University** (BUT MMI).

**Site en ligne :** https://ws303d.mmi24f03.mmi-troyes.fr/

![Aperçu du site](img/banner.jpg)

## Fonctionnalités

- **Carte interactive** des gares bretonnes : on choisit une ville de départ et une durée maximale, la carte affiche les destinations accessibles.
- **Fiche de chaque ville** : description, indicateur écoresponsable et lieux à visiter à proximité.
- **Graphiques** comparant les émissions de CO₂ du train et de la voiture selon le trajet.
- **Répartition du tourisme ferroviaire** par département.
- Site **responsive** (mobile, tablette, ordinateur).

## Ce que j'ai réalisé

- Traitement des données ouvertes de la SNCF, de l'ADEME et de transport.data.gouv.fr, converties en fichiers JSON.
- Toute la partie dynamique en JavaScript : filtres, carte, mise à jour des informations selon les choix de l'utilisateur.
- Les graphiques avec Chart.js et la carte avec Leaflet.

## Technologies

HTML · CSS · JavaScript · [Leaflet](https://leafletjs.com/) · [Chart.js](https://www.chartjs.org/) · OpenStreetMap

## Lancer le projet en local

Le site charge ses données depuis des fichiers JSON : il faut l'ouvrir avec un serveur local (un simple double-clic sur `index.html` ne suffit pas).

Par exemple avec l'extension **Live Server** de VS Code, ou avec MAMP en plaçant le dossier dans `htdocs`.

## Structure

```
GareN-go/
├── index.html
├── css/style.css
├── js/app.js
├── data/          # données Open Data au format JSON
└── img/
```

## Sources des données

- SNCF
- ADEME
- transport.data.gouv.fr

---

Mohamed Houroiti — [LinkedIn](https://www.linkedin.com/in/houroiti-mohamed-31a343351/)