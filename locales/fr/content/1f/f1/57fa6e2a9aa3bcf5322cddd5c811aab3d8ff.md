# Indices

## Général

- Chaque routine ici renvoie une fraction, donc chacune est déclarée `: FLTD`.
- Les constantes de l'arithmétique doivent avoir le même type : un nombre entier écrit comme un `FLTD` a quand même besoin de son `.0d`.

## 1. Monte d'une octave

- Doubler la fréquence, c'est une multiplication, avec une constante `FLTD`.

## 2. Descends d'une octave

- La moitié s'obtient par une division.
  Contrairement à `/` sur les nombres entiers, `/` sur un `FLTD` conserve la moitié.

## 3. À mi-chemin

- Additionne-les et divise par deux.
  Les parenthèses comptent : `/` est évalué avant `+`, donc sans parenthèses autour de la somme, seule la deuxième fréquence est divisée par deux.

## 4. Quel est l'écart ?

- Soustrais l'un de l'autre, puis `.abs` pour supprimer tout signe moins.
- Encore les parenthèses : `.abs` doit s'appliquer à toute la soustraction, et pas seulement au deuxième nombre.

## 5. Répartis la pratique

- Les deux arguments sont de type `INT`, et la réponse est de type `FLTD`, donc il faut convertir quelque chose.
- Convertis les deux avec `.fltd` **avant** de diviser.
  Diviser d'abord ferait perdre la fraction, et la conversion après coup ne permettrait pas de la récupérer.
