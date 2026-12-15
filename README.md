# Luciole — démo

Démo interactive de **Luciole**, le GPS piéton qui privilégie les rues éclairées plutôt
que le trajet le plus court. C'est l'application elle-même : pas de site vitrine.

**En ligne :** https://mnbsjnr.github.io/Luciole-/

## Utiliser la démo

1. **Trajet démo** ou **Rentrer chez moi** : même trajet, le vrai parcours rouennais du
   lycée Jeanne d'Arc au 42 rue Mustel. L'app s'ouvre sur la carte de France, y dessine
   le trajet, puis zoome sur Rouen ; le bouton **France** ramène à la vue du pays.
2. **Démo guidée** : parcours en 7 étapes, à suivre avec « Suivant ».
3. **Démarrer** : la marche simulée dure 45 secondes, le temps que Luciole
   déroule toutes ses phrases (éclairage, commerce ouvert, « tout va bien ? »).
4. **Signaler** / **Alerte** : signalement géolocalisé, SafePlace la plus proche, appels 17 / 112,
   SMS de position aux proches qui ont un numéro (l'appli SMS s'ouvre avec le message prêt).
5. **Lumens** : récompenses, défis du jour, boutique, compteur de trajets du mois
   (5 en gratuit ; illimités avec Luciole+ à 12,99 €/mois ou le Pack Famille à 24,99 €/mois pour 5 comptes),
   Luciole Wrapped. Abonnés : Lumens des trajets doublés, plafond de 80 par jour au lieu de 40.
6. **Profil** : espace villes, espace parents, mode démo, données.
7. **Interface cartoon** (Profil) : une interface ludique pensée pour les enfants, proposée
   seulement avec le Pack Famille. Sans lui, l'app garde son interface simple.

Le scénario de démonstration se passe à Rouen : du lycée Jeanne d'Arc au 42 rue Mustel,
avec deux itinéraires piétons réels (3,4 km direct mais mal éclairé et signalé, 3,9 km
plus long mais sans signalement). Les signalements, eux, sont simulés.

## Carte

La carte s'ouvre sur la France métropolitaine et y reste bornée (bouton
« Recentrer sur la France » dans la feuille des thèmes).

Quatre thèmes de fond, tous gratuits : Nuit et Néon (Esri Dark Gray colorisé par
filtre CSS), Rétro et Pastel (OpenStreetMap filtré). On les choisit depuis le
bouton « Thèmes » de l'écran trajet, l'onglet Ma carte ou la boutique. Si un
fournisseur de tuiles ne répond pas, l'app bascule seule sur l'autre.

## Mode diagnostic

Un badge discret affiche le zoom courant et l'écart en pixels entre chaque point
affiché et la position que la carte lui donne. Il s'active avec `?diag=1` dans l'URL
ou la case « Mode diagnostic » du profil, et se place sous la barre de recherche.

Un écart qui reste à 0 px pendant le zoom veut dire que les points suivent bien le
tracé ; une valeur qui monte signale un décalage de rendu.

## Aucune clé API

La carte est volontairement sans clé :

| Besoin | Service | Clé |
| --- | --- | --- |
| Fond de carte nuit / néon | Esri Dark Gray, colorisé par filtre CSS (repli : OSM) | non |
| Fond de carte rétro / pastel | OpenStreetMap, filtré sepia / désaturé | non |
| Recherche d'adresse | Nominatim (OpenStreetMap) | non |
| Itinéraires piétons | OSRM (routing.openstreetmap.de) | non |
| Éclairage public | Overpass API (tags `lit=yes` d'OSM) | non |

Leaflet est embarqué dans `assets/`, donc rien ne dépend d'un CDN.

## Compagnon

La luciole du compagnon est dessinée en SVG avec des dégradés radiaux (corps
chitineux, lanterne émissive, ailes translucides). Elle reste animée : ailes,
clignement, bouche quand elle parle, anneaux quand elle s'inquiète.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `index.html` | l'application (HTML/CSS/JS, sans build) |
| `assets/leaflet.js`, `assets/leaflet.css` | moteur de carte local |

## Prototype

Paiements, partages et positions sont simulés ; les préférences restent en `localStorage`.
Luciole ne remplace pas les secours — en danger, **17** ou **112**.
