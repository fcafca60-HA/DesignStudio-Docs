---
layout: default
permalink: /fr_FR/changelog-light.html
title: Résumé des évolutions
---

# Résumé des évolutions

[Historique détaillé](./changelog.html) · [Guide utilisateur](./)

## V1.0.8 Stable — 02/01/2027

- OCPP : quatre styles animés, sessions locales natives en administrateur et prise en charge des Virtuels sans requête de transactions invalide.
- Suivi Universel : choix des jours, plages horaires et exclusions de dates, précision réglable et palette personnalisable.
- Logmanager, Network Center, Script Control et BLE Center : styles animés, supervision et radar AlarmCom.
- Assistant Énergie : génération de pages personnalisables avec tuiles et flux ordinaires, puissance signée et sens de chaque branche configurable.
- Équipements et Virtuels : curseurs ACTION natifs, saisie directe, options Liste/Couleur/Message, regroupement INFO et réglage.
- Pages : ajustement à la largeur ou à l’écran, correction du défilement et conservation des dimensions existantes.
- Indicateurs miniatures : batterie avec pourcentage centré, animation de remplissage et pulsation de charge.
- Caméra HTTP/JPEG/MJPEG et supervision BLEA conservées ; les autres équipements utilisent les mécanismes Jeedom. Aucun changement de design imposé.

[Guide pratique V1.0.8](./guide-108.html)

## V1.0.6 Stable — 28/12/2026

- Date et Heure propose quatre styles, un fuseau horaire et des animations.
- Suivi Universel reprend les tuiles Suivi Énergie et Suivi Conso. Il accepte les commandes numériques historisées, avec une période de 1 à 31 jours et cinq présentations graphiques.
- Enedis dispose de sa propre tuile. Les mesures d’autres équipements, notamment Solplanet, restent utilisables dans Suivi Universel.
- Monitoring ajoute les jauges Glass et la lecture des champs composés. Héliotrope propose un panorama solaire animé.
- Sur smartphone, les graphiques adaptent leur hauteur au contenu. Les actualisations successives ne doivent plus agrandir les tuiles Mini et leurs voisines.

## V1.0.4 Stable — 27/12/2026

- Confirmation facultative des actions et visibilité du bouton historique par tuile.
- Suivi énergétique Eficia avec comparaison multisite.
- Suivi de production BoxOnLine, TestForge et cadenceur ATS.
- Correction du tarif Linky et conservation des affectations manuelles.

[Exemples et réglages de la V1.0.4](./guide-104.html)

## V1.0.2 Stable — 12/12/2026

Version disponible sur le Market Jeedom, issue de la Beta V0.90.100. Installation Stable depuis le Market validée sur Jeedom.

- **Kiosque :** PIN de déverrouillage et d’actions indépendants par token, héritage des PIN globaux, pavé tactile facultatif et navigation inter-Jeedom.
- **Audit :** journal des actions et des refus, horodatage serveur, consultation administrateur et conservation de 30 jours. Aucun PIN ni token complet dans les journaux.
- **Tuiles :** Agenda Jeedom (liste, semaine, mois), MyBin (collectes et alertes), Virtuel en sections avec seuils et styles par sous-tuile.
- **Énergie et animations :** batterie masquée si non configurée ; animations saisonnières dans les Kiosques autorisés.
- **Installation :** frontend principal et distant précompilés ; aucun Node.js nécessaire sur Jeedom. Sauvegardez vos projets avant mise à jour.

## V0.90.100 Beta — 12/12/2026

Beta publiée sur GitHub, issue de la V0.90.97 RC31 File validée. Les évolutions détaillées ci-dessous sont reprises dans la Stable V1.0.2.

### Évolutions antérieures

# Jeedom Design Studio — Changelog Light

**Historique synthétique des évolutions depuis la série 0.70 jusqu’à V0.90.88-beta RC1**  
*Mise à jour : 14 novembre 2026*

Ce document présente les nouveautés et corrections marquantes pour les utilisateurs. Il complète le [changelog détaillé](./changelog.html), qui reste la référence pour les changements techniques. L’historique source disponible commence à **0.71.5** : aucune entrée 0.70.x non documentée n’a été reconstituée.

## V0.90.88-beta RC1 — Animation des lignes de flux
- Nouveau réglage **« Inverser le sens de l’animation »** dans **Propriétés → Style**, à côté des options de halo.
- Sens indépendant pour chaque segment, même si plusieurs segments utilisent la même commande INFO.
- États 0/1/2, couleurs, vitesse et commandes Jeedom inchangés ; option désactivée pour les anciens projets.
- **Statut : RC1 File de test** ; publication GitHub/Market et validation finale à confirmer.

## V0.90.87-beta — Consolidation de la RC6
- Regroupement des corrections de widgets Jeedom natifs validées visuellement dans **V0.90.85 RC6**.
- Alignement des versions et mise à jour de la documentation et des sources pour les distributions File et GitHub.
- Pas de changement voulu du fonctionnement des tuiles, projets et commandes Jeedom par rapport à RC6.

## V0.90.80 à V0.90.85 RC6 — Symboles, flux et widgets natifs
- **Bibliothèque graphique SVG** : modes Classique, Symbole et Hybride ; 45 symboles préinstallés, import de SVG personnels et animations selon l’état.
- **Visibilité conditionnelle** : affichage des tuiles selon des commandes INFO, variables Jeedom et conditions ET/OU.
- **Widgets Jeedom natifs** : intégration des widgets existants, ajustement des tailles et amélioration du rendu Dashboard (météo, héliotrope, graphiques et boussoles) jusqu’à la RC6.
- **Capteur de pression** : nouvelle tuile avec seuils, alertes, mesures secondaires et historiques.
- **Lignes de flux** : tracés droits/coudés, raccordement à la grille, états 0/1/2, couleurs et animation configurables.

## V0.90.58 à V0.90.71 — Nouvelles tuiles et ergonomie
- **Caméras Jeedom** : tuile dédiée et prise en charge améliorée des flux/captures, notamment MJPEG.
- **WLED** : tuile de commande ON/OFF, couleur, luminosité, effets, presets et retour d’état INFO.
- **Éditeur** : grille Desktop 12/24/48 colonnes, texte enrichi, copie de style/visibilité/tuiles et réglages de présentation rationalisés.
- **Interface et déploiement** : améliorations de l’installation File/Market, contrôle des versions et compatibilité des projets.
- **Smart Layout** : meilleure adaptation des petites tuiles, capteurs et Virtuals.

## V0.90.1 à V0.90.17 — Énergie, mobilité et fiabilité
- **Linky / ZLinky TIC** : détection plus précise, flux réseau/maison animés, modes Mini/Standard/Expert et données supplémentaires.
- **Smartphone** : conception tactile, adaptation automatique des hauteurs, sans modifier les positions Desktop.
- **Sauvegarde** : autosauvegarde plus robuste, protection contre les conflits et exclusion des simples changements de valeurs LIVE.
- **Autoconsommation** : nouvelles vues et tuiles de suivi énergétique, ballon et chauffages soufflants.

## V0.81 à V0.82 — Réglages par tuile et suivi énergétique
- **Visibilité** : choix précis des valeurs, icônes, boutons et informations affichées dans les tuiles.
- **Alertes** : règles par page fondées sur des commandes INFO, avec animations visuelles des onglets et tuiles.
- **Interactions** : commandes d’éclairage et relais directement depuis les éléments graphiques ; inversion d’informations booléennes si nécessaire.
- **Énergie et températures** : synthèse de températures, statistiques d’autoconsommation et d’autonomie, nouveaux indicateurs pour PowerMeter et Virtuals.

## V0.76.xx — Widgets et personnalisation
- **Linky et énergie** : compteurs animés, seuils de consommation/injection et meilleure reconnaissance des données TIC.
- **Zigbee** : répéteurs avec LQI, courbes et alertes ; surveillance de la dernière communication.
- **Virtual** : synchronisation des commandes et nouveau rendu Cockpit personnalisable.
- **Tableau de bord** : backup/restauration PC, alarmes de communication, journaux plus lisibles, historiques configurables et présentations compactes.

## V0.71 à V0.75 — Premières évolutions de la série 0.70
- **Thermostat** : import fondé sur le plugin Jeedom officiel, actions Confort/Éco/Off et affichage compact.
- **Météo** : animations de conditions météo, prévisions J+1 à J+5, informations de vent et boussole.
- **Historique** : accès étendu aux commandes INFO et zoom dans les graphiques.
- **Tuiles** : états ON/OFF plus lisibles, animations d’état et confirmation avant suppression.

---

**Compatibilité :** les évolutions sont conçues pour préserver les projets existants et les associations Jeedom. La mention d’une fonctionnalité ne constitue pas une garantie de fonctionnement sur tous les plugins tiers. Pour connaître les correctifs exacts et leurs limitations, consulter le changelog détaillé.
