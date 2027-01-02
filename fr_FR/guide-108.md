---
layout: default
permalink: /fr_FR/guide-108.html
title: Guide pratique V1.0.8
---

# Design Studio · Guide pratique V1.0.8

[Guide utilisateur](./) · [Changelog](./changelog.html) · [Aide détaillée](./help.html)

Sauvegardez vos designs avant la mise à jour. Les réglages existants sont conservés ; les nouvelles options sont à configurer selon vos besoins.

## OCPP — bornes de recharge

Palette Énergie : sélectionner une borne OCPP puis son connecteur dans Données. Les commandes disponibles sont affectées par identifiant natif. Relancer l’auto-détection après la première charge si nécessaire. Choisir Recharge dynamique, Cockpit, Suivi des recharges ou Minimaliste dans Style. Une mesure inconnue, incompatible ou ancienne reste indisponible. Les limites Smart Charging globales exigent un plafond configuré en A ou W. Les actions respectent les droits Jeedom, la confirmation et les PIN existants ; le démarrage attend un utilisateur autorisé. Les détails de transaction natifs restent réservés aux administrateurs : pour les autres utilisateurs, associer des INFO de session facultatives. En mode Smartphone, la carte adapte sa hauteur sans modifier la géométrie PC. Les données PV, maison hors recharge et réseau sont facultatives et ne pilotent jamais automatiquement la borne.

## OCPP, Virtuels et communications

Un connecteur OCPP natif conserve ses sessions locales automatiques en administrateur, sans nouvelle option. Un Virtuel utilise ses commandes INFO et historiques et ne déclenche aucune requête de transactions natives. Une source de sessions indisponible interrompt les relances jusqu'à la réouverture ou la modification de la configuration.

La supervision BLEA et la tuile Caméra HTTP/JPEG/MJPEG restent identiques à la RC57. Caméra est la seule exception de communication directe avec un équipement déclaré dans un plugin.

## Suivi Universel

Données : sélectionner les jours de semaine, le mode Toute la journée ou Plage personnalisée (début inclus, fin exclue). La plage nocturne appartient au jour de départ. Exclure les dates exceptionnelles au format AAAA-MM-JJ. Les jours et heures hors sélection ne constituent pas des données manquantes.

Style : choisir Auto ou 0 à 4 décimales, un libellé d’unité facultatif sans conversion, inverser les couleurs ou fixer leurs bornes. La valeur source conserve son unité et les calculs, seuils et historiques ne sont pas arrondis.

Les historiques ouverts par clic restent les historiques Jeedom de la journée civile. Les anciennes tuiles conservent leur période existante, 24 h par jour et leur précision automatique sauf modification de leurs réglages.

## Supervision et radar AlarmCom

Créer une tuile dédiée. Dans Données, sélectionner les logs ou les équipements et la mesure principale utilisée par les seuils. Dans Style, choisir l’une des quatre présentations, régler les animations et le halo. Les listes et indicateurs peuvent être masqués dans Visibilité. Les états inconnus ne sont pas assimilés à zéro. Les logs sont limités aux dernières lignes lues ; les historiques exigent une commande historisée. Script et Wake-on-LAN utilisent les protections des actions Jeedom. Les anciennes tuiles conservent leur style jusqu’à un choix explicite. Le radar AlarmCom est proposé sur AlarmPanel (mode communications).

## Assistant Énergie

Cliquer sur + dans la barre des pages, puis Assistant Énergie. Sélectionner les équipements, la présentation et les commandes INFO facultatives. Vérifier l’aperçu puis créer la page. Chaque élément est une tuile ordinaire. Les lignes pilotées par une puissance signée acceptent W, kW et MW ; configurer le sens, la zone morte et la vitesse dans Style. Une valeur inconnue reste fixe. Le bus est une représentation logique ; positionner manuellement les éléments sur un fond personnalisé. Sur smartphone adaptatif, les lignes générées sont masquées par défaut. Le modèle JSON ne contient ni commandes ni image.

## Équipement et Virtuel — commandes natives

Une ACTION Curseur avec bornes Min/Max valides affiche un curseur. L’INFO explicitement liée fournit la valeur réelle. Dans Données, cliquer sur Synchroniser les commandes Jeedom pour actualiser une ancienne tuile ou ajouter les commandes autrefois tronquées. Dans Style, choisir Contrôles Jeedom : disposition, colonnes, regroupement, bornes, saisie numérique et décimales. Le relâchement du curseur ou OK envoie la commande ; le retour INFO de Jeedom confirme la valeur. Les actions Liste, Couleur et Message sont également prises en charge dans les tuiles Équipement. Toutes les protections existantes restent applicables.

## Résolution et défilement

Dans les paramètres de page (⚙), choisir Résolution personnalisée, puis sélectionner Taille réelle (100 %), Ajuster à la largeur ou Ajuster à l’écran. En conception, les pixels restent réels ; en Aperçu, Dashboard et Kiosque, l’ajustement est proportionnel sans agrandissement. Le défilement apparaît seulement en cas de débordement réel. Les pages automatiques et leurs dispositions Smartphone restent inchangées.

## Indicateurs miniatures et flux

Dans Style de la tuile Indicateurs, activer Mode miniature (synoptique), puis régler titre, valeur, marges et police. Les dimensions peuvent être réduites jusqu’à une cellule. Pour la batterie, choisir l’orientation et la valeur au centre ; l’animation de charge utilise une INFO vitesse/débit positive et ne réalise aucune action Jeedom.

Dans Style de la tuile Flux, choisir une forme verticale et une jonction latérale. Chaque branche peut suivre le tronc, être inversée, sortir vers l’équipement ou entrer vers la jonction si le flux est actif. En état zéro, tous les segments restent fixes. Pour un chauffe-eau à droite, choisir Sortie vers l’équipement si actif. Cette branche partage encore l’état du tronc ; pour un état de consommation indépendant, utiliser une tuile Flux distincte associée à SensBallon.
