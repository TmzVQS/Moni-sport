# Moni-sport

**Le sport au GPS pour Android, sans Google et sans compte.** Enregistrez vos sorties (course, trail, rando, vélo, VTT, roller, ski, kayak…), explorez les itinéraires et les lieux de sport autour de vous, importez les parcours des sites de randonnée : vos traces restent sur votre téléphone.

Moni-sport est l'appli sport de [Moni-vie](https://github.com/TmzVQS/Monivie), qui ne garde que la santé. Les deux sont séparées pour que l'appli qui suit votre santé n'ait jamais accès à votre position ni à un classement public. Le code source est dans le dépôt de Moni-vie ; ce dépôt-ci publie les versions de Moni-sport.

[![Dernière version](https://img.shields.io/github/v/release/TmzVQS/Moni-sport?label=version&color=ff8a3d)](../../releases/latest)
![Android 9+](https://img.shields.io/badge/Android-9%2B-3ddc84?logo=android&logoColor=white)

<img src="docs/13-enregistrement.png" width="200" alt="Enregistrement GPS en direct" />
<img src="docs/14-activite.png" width="200" alt="Une activité : carte et chiffres" />
<img src="docs/16-explorer.png" width="200" alt="Explorer : lieux de sport et itinéraires" />
<img src="docs/17-parcours.png" width="200" alt="Un itinéraire avec son profil" />

## Ce que fait Moni-sport

- **Enregistrer une activité au GPS** : carte en direct, chrono, distance, allure ou vitesse, dénivelé, pause automatique, écran éteint. Ensuite : carte, profil d'altitude, chaque kilomètre, **meilleurs efforts** et **records**.
- **Capteurs Bluetooth** : cardio, cadence et vitesse vélo, puissance, foulée (Polar, Garmin, Wahoo, Decathlon…). **Zones cardio** de chaque sortie.
- **Explorer** : itinéraires balisés (GR, PR, VTT, véloroutes) et lieux de sport (salles, street workout, skateparks, piscines, escalade…) d'OpenStreetMap. Les catégories se cochent dans une liste, et **Autour de moi** cherche dans un rayon de 1 à 100 km, même appli fermée ou écran verrouillé (une notification dit quand c'est fini).
- **Débuter** : se lancer selon son niveau (jamais fait, un peu, régulier) : comment ça se passe, ce qu'il faut prévoir, quatre semaines pour progresser, sécurité, et où pratiquer près de soi.
- **Sauvegarde** chiffrée, envoyée et lue par [DomoTech](https://github.com/TmzVQS/DomoTech) (statistiques sport sur le téléphone et l'ordinateur).
- **Parcours** : importez les fichiers GPX, KML, KMZ, TCX, FIT ou GeoJSON de Visorando, AllTrails, Komoot, Wikiloc, Strava, Garmin…, suivez-les pendant la sortie, ou laissez Moni-sport **proposer trois boucles** depuis là où vous êtes.
- **Cartes hors ligne** pour les zones sans réseau.
- **Séances** : celles de votre montre (par Health Connect) et de l'**Apple Watch** (par l'appli iPhone, tracé GPS compris), avec les calories mesurées ou estimées.
- **Classement** facultatif ([Podium](https://github.com/TmzVQS/Podium)) : des totaux par jour sous un pseudo, jamais de tracé.

Vos sorties enregistrées sont aussi écrites dans Health Connect : elles apparaissent dans Moni-vie, sans leur trace GPS.

## Venir de Moni-vie

Si vous enregistriez vos sorties dans Moni-vie 1.7 ou avant : installez Moni-sport, il propose de **reprendre vos sorties GPS, parcours, capteurs et réglages du classement**. Moni-vie vous propose ensuite d'effacer ses copies des traces. Les cartes hors ligne sont à télécharger à nouveau.

## Installation

Téléchargez `Moni-sport-x.y.z.apk` dans les [releases](../../releases/latest) et ouvrez-le. L'appli se met ensuite à jour elle-même (désactivable).

## Confidentialité

Pas de compte, pas de publicité, pas de statistiques. Le GPS ne sert que pendant un enregistrement ou sur la carte Explorer. Connexions : cartes [OpenFreeMap](https://openfreemap.org), lieux et itinéraires [OpenStreetMap](https://www.openstreetmap.org) (Overpass), altitude [Open-Meteo](https://open-meteo.com), boucles [BRouter](https://brouter.de) (point de départ et distance seulement), GitHub pour les mises à jour, et Podium si vous le choisissez.

Cartes © [OpenMapTiles](https://openmaptiles.org) · données © contributeurs [OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL).

## Licence

[GPL-3.0](https://github.com/TmzVQS/Monivie/blob/main/LICENSE)
