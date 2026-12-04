# Luciole — le GPS piéton qui t'éclaire

Site de présentation + prototype interactif de **Luciole**, une app de navigation piétonne
qui privilégie les rues éclairées et les signalements des marcheurs plutôt que le trajet
le plus court.

## Contenu

| Fichier | Rôle |
| --- | --- |
| `index.html` | Page de présentation (problème, solution, Lumens, espace villes, Pack Famille, tarifs) |
| `demo.html` | Prototype jouable : carte, itinéraires, signalements, Lumens, espace villes, espace parents |

## Voir la démo

Ouvrir `index.html` puis « Charger la démo », ou aller directement sur `demo.html`.

Dans la démo :

- **Rentrer chez moi** / **Trajet démo** : un trajet comparé entre « le plus court » et « le plus rassurant ».
- **Démo guidée** (Profil → Pour la présentation) : parcours en 7 étapes.
- **Signaler** / **Alerte** : signalement géolocalisé, SafePlace la plus proche, appels 17 / 112.
- **Lumens** : récompenses, défis du jour, boutique, Luciole Wrapped.
- **Espace villes** et **Espace parents** : vues B2B et Pack Famille, avec données fictives.

## Technique

Site statique, sans build ni dépendance installée :

- HTML/CSS/JS seuls, polices Google Fonts (Space Grotesk, DM Sans).
- Démo : Leaflet + tuiles CARTO / OpenStreetMap, géocodage Nominatim, routage OSRM piéton,
  éclairage public via Overpass — uniquement en mode réel. Le mode démo fonctionne sans réseau.
- Préférences stockées en `localStorage`, aucune donnée envoyée.

## Prototype

Aucun service réel n'est en production : paiements, partages et positions sont simulés.
Luciole ne remplace pas les secours — en danger, **17** ou **112**.
