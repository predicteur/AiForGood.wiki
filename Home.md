# Description des modifications
## Ajout d'un niveau de qualité des mesures

Une mesure sur un pas de temps est calculée à partir de plusieurs mesures instantanées, ce qui permet de calculer un écart-type et un taux d'erreurs sur la base des valeurs hors seuils mini et maxi choisis.
Une mesure contient donc : 
* une valeur,
* un écart-type,
* un taux d'erreur

## Passage en auto-connect pour la connexion wifi

Les identifiants wifi ne sont plus codés en dur dans le code.

## Standardisation de l'affichage LED

Une seule fonction pour l'affichage LED (ajout d'une surbrillance à chaque mesure).

## Page web dynamique

Page stockée dans le SPIFFS, mise à jour dynamique des valeurs de mesure, documentation du ressenti.

## Structuration du code

Utilisation systématique de constantes pour les valeurs numériques, découpage en plusieurs fichiers.