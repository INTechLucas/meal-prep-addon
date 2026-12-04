# Changelog

## 0.2.8
- Liste envoyée vers Home Assistant (widget téléphone) découpée par rayon, dans l'ordre de l'onglet
  Courses : une ligne de titre « ── RAYON ── » avant les articles de chaque rayon, articles libres sous
  « Divers ». Les titres sont remplacés avec le reste à chaque envoi.
- Erreur d'envoi plus explicite : le message de Home Assistant est repris (ex. liste qui n'accepte pas
  de description, comme la « Shopping list » native ; utiliser une liste Local To-do).

## 0.2.7
- Repas hors plan : choix de qui l'a mangé (les deux, Anaïs ou Lucas).
- Repas fait : bouton « Modifier » pour corriger après coup les quantités, ajouter ou retirer un
  ingrédient et changer qui l'a mangé ; le stock est rectifié de la différence (événement `repas_modifie`).
- Recherche de produit (sans accents, plusieurs mots) pour ajouter un ingrédient à un repas et dans
  « + Ajouter » du stock ; le filtre du stock ignore aussi les accents.
- Outil MCP `modifier_repas_fait`.

## 0.2.6
- La liseuse peut aussi gérer la liste de courses (cocher, quantités, articles libres, rangement) et le
  stock (ajuster, ajouter un produit).

## 0.2.5
- La liseuse (add-on « Liseuse ») peut valider un repas (fait, pas fait, quantités utilisées) et annuler
  une validation, via le réseau interne de Home Assistant.

## 0.2.4
- Fiches recettes : sous chaque ingrédient, la part de chaque personne selon les portions du repas
  (ex. « Lucas 120 g · Anaïs 90 g »), le total à droite. Arrondi pratique : 5 g/ml au-delà de 50 g.
- Outil MCP `supprimer_liste` : retire un article libre de la liste de courses.

## 0.2.3
- Lecture des repas, du plan de la semaine et des recettes ouverte aux autres add-ons (réseau interne
  de Home Assistant, lecture seule), pour l'add-on « Liseuse ».

## 0.2.2
- Le panneau Cuisine est visible par les utilisateurs non administrateurs.

## 0.2.1
- Validation d'un repas : bouton « + Ajouter un ingrédient » pour indiquer un remplacement
  (mettre 0 à l'ingrédient remplacé, ajouter celui utilisé). Le stock et Claude en tiennent compte.
- Repas hors plan : saisie des ingrédients utilisés, qui sortent du stock.

## 0.2.0
- Liste de courses : n'achète que ce qui manque vraiment pour les repas prévus. Le minimum des basiques
  n'impose plus un achat pour un écart minime (réassort seulement si le stock prévu en fin de semaine
  tombe sous la moitié du minimum).
- Chaque ligne de la liste affiche la quantité prévue et ce qu'il restera au jour des courses.
- Panneau : fiche produit complète (rayon obligatoire, conservation, paquet, prix, prix au kg, au poids,
  nutrition, basique + minimum, libellé ticket), en création comme en modification (bouton « Fiche produit »
  dans le stock, « Modifier sa fiche » dans l'ajout).

## 0.1.0
- Première version : catalogue Lidl (22 produits du ticket du 20/11/2026), stock, recettes, plan de repas,
  batch cooking, liste de courses arrondie aux conditionnements, envoi vers une liste « À faire » HA.
- Panneau Cuisine (Jour, Semaine, Batch, Stock, Courses) et serveur MCP (23 outils).
