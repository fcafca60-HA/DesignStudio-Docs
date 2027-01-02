---
layout: default
permalink: /fr_FR/tutoriels.html
title: Tutoriels et vidéos
---

# Tutoriels et vidéos

Cette page centralise les guides rapides Design Studio. Les vidéos officielles du projet seront ajoutées ici après publication. Aucun lien vers une vidéo non vérifiée n'est présenté comme tutoriel du plugin.

## Guides disponibles

- [Installer Design Studio depuis le Market Stable ou Beta](./quickstart.html)
- [Importer tout le Dashboard Jeedom](./quickstart.html)
- [Modifier le style et les données des tuiles](./)
- [Publier une réplique sur un site distant PHP/React](./remote.html)
- [Télécharger le QuickStart PDF](./QuickStart_DesignStudio.pdf)

## Ajouter ses propres tutoriels YouTube

Pour publier une vidéo, ajoutez simplement dans ce fichier Markdown un lien explicite tel que `- [Importer un Dashboard Jeedom](https://www.youtube.com/watch?v=IDENTIFIANT_REEL)` une fois l'URL vérifiée. Publiez la modification sur `main` pour actualiser GitHub Pages.

## Animations festives de la V0.90.57

- [Activer les animations et choisir leur niveau](./animations.html)
- [Tester un thème sans changer la variable Jeedom](./animations.html)
- [Diffuser les mêmes effets sur un site PHP/React distant](./remote.html)

## PIN spécifiques par Kiosque

Dans **Configuration → Tokens Kiosque**, créez ou modifiez un token. Renseignez facultativement le PIN de déverrouillage et celui des actions (4 à 12 chiffres). Sans PIN spécifique, les codes globaux restent utilisés. Enregistrez les accès avec le bouton prévu. Ne partagez jamais les tokens ou PIN. Le PIN ne rend pas obligatoire une authentification avant affichage.

## Journal d’audit Kiosque

Dans **Configuration → Journal d’audit Kiosque**, un administrateur peut filtrer les actions par Kiosque et résultat. Le journal dédié `designstudio_kiosk_audit` est également accessible dans **Analyse → Logs**. Les lectures INFO périodiques ne sont pas journalisées. Conservation prévue : 30 jours. Une demande d’ouverture de lien externe ne prouve pas l’exécution d’une action distante.

## Agenda, MyBin et Virtuel

Dans **Import Jeedom → Agenda**, sélectionnez un calendrier ; choisissez Liste, Semaine ou Mois dans les propriétés. **Import Jeedom → MyBin** crée une tuile regroupant les collectes actives. Les onglets Données et Style séparent les sources et la présentation. Pour le Virtuel, utilisez le mode Sections et personnalisez les sous-tuiles.

## Navigation entre Kiosques

Configurez un bouton HTTP(S), choisissez le même onglet ou un nouvel onglet et, si nécessaire, la confirmation ou le PIN. Le paramètre `?page=` permet de cibler une page autorisée du Kiosque de destination. Les permissions du token restent applicables.

[Consulter l’aide détaillée](./help.html)


## Pour aller plus loin

[Guide pratique V1.0.4 · Protéger une action, personnaliser les tuiles et lire les graphiques](./guide-104.html)


[Guide pratique V1.0.8 — nouvelles tuiles et réglages](./guide-108.html)
