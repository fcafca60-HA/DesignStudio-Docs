---
layout: default
permalink: /fr_FR/guide-104.html
title: Réglages des tuiles et des actions
---

# Design Studio · Guide pratique V1.0.4

[Accueil](./) · [Démarrage rapide](./quickstart.html) · [Historique des versions](./changelog.html)

Avant une mise à jour, sauvegardez vos pages et vos ressources personnalisées. Pour essayer un réglage, dupliquez une tuile en mode Conception, puis vérifiez le résultat en consultation et en Kiosque.

## Demander confirmation avant d’éteindre une prise

Exemple avec une prise qui alimente une VMC. Vous souhaitez pouvoir la remettre en marche immédiatement et éviter un arrêt involontaire.

1. Sélectionnez la tuile et vérifiez dans **Données** que les commandes Marche et Arrêt sont affectées.
2. Ouvrez **Style → Sécurité des actions → Confirmation avant exécution**. Cette section concerne les tuiles disposant d’une action compatible.
3. Sélectionnez **Fenêtre de confirmation**, puis **Actions protégées → Au choix**. Cochez uniquement la commande d’arrêt. Si votre équipement utilise une seule commande de bascule, protégez cette commande pour les deux sens.
4. Enregistrez. En consultation, demandez l’arrêt puis choisissez **Annuler**. Vérifiez que l’état reste inchangé.

| Mode | Geste attendu |
|---|---|
| Désactivée | L’action suit son fonctionnement habituel. |
| Fenêtre de confirmation | Lisez l’action annoncée puis confirmez ou annulez. |
| Appui direct de 2 s | Maintenez le bouton puis relâchez. Au clavier ou pour un réglage, utilisez le bouton de la fenêtre. |
| Fenêtre et appui de 2 s | Vérifiez l’action dans la fenêtre puis maintenez le bouton de confirmation. |

Pour couvrir chaque commande, choisissez **Toutes les actions**. La confirmation complète les droits Jeedom et le code PIN éventuel. Vérifiez séparément les commandes des interfaces tierces intégrées.

## Consulter un historique sans déclencher d’action

Sur une lampe, l’ampoule conserve sa fonction de commande. Pour voir quand la lampe était allumée, utilisez l’horloge en haut à droite. La courbe repose sur la commande **INFO** de retour d’état. Vérifiez son affectation et son historisation dans Jeedom si la courbe reste vide.

Sur une petite tuile de température, touchez directement la valeur. Dans **Visibilité → Bouton historique**, choisissez **Auto** pour éviter une horloge redondante, **Afficher** pour garder le raccourci ou **Masquer** pour dégager la valeur. Avant de masquer le bouton, testez l’accès direct.

## Eficia · Comparer plusieurs sites

1. Affectez les données du premier site et choisissez une mesure, par exemple le soutirage électrique. Sélectionnez 7 ou 30 journées terminées.
2. Dupliquez la tuile pour chaque site, changez le site initial et indiquez son nom dans le titre. Dans **Visibilité**, masquez le sélecteur de site si la tuile doit rester dédiée à ce site.
3. Sur toutes les tuiles, sélectionnez la même mesure, la même période et la même palette, **Thermique** ou **Bleue**.
4. Sous **Échelle des couleurs et du graphique**, choisissez **Automatique commune (page)**. Comparez les légendes avant d’interpréter les couleurs.

Les tuiles visibles de la page pour la même mesure partagent alors une échelle horaire et une autre pour les synthèses journalières. Une consommation de 80 kWh prend la même couleur sur chaque grille. Si vous changez les tuiles visibles, les maxima peuvent évoluer.

Pour conserver les mêmes repères d’une semaine à l’autre, choisissez **Fixe personnalisée** et saisissez les mêmes limites sur chaque tuile. En cas de dépassement, la couleur atteint sa limite et la valeur réelle reste consultable. L’échelle individuelle convient pour repérer les variations propres à un site.

Survolez une case pour lire le relevé. Cliquez dessus pour examiner la journée si l’historique est activé. **ND** indique une donnée manquante. Avec une couverture de 144 heures sur 168, le total est partiel. Comparez les heures communes avant de conclure à une économie.

## Production · Lire une tendance horaire

Choisissez la source et l’activité, puis réglez la plage de travail, par exemple de **6 h à 18 h**. Survolez ou touchez une heure pour lire les volumes. Une heure encore en cours peut changer au prochain relevé.

| Source | Volume | Indicateur horaire |
|---|---|---|
| BoxOnLine | Passages OK et KO | Part des KO dans les passages |
| TestForge | Dossiers NFF et autres expertises | Part des NFF dans les dossiers |

Utilisez la vue **Mixte** pour rapprocher barres et courbe, **Volumes** pour comparer les quantités ou la vue du taux pour suivre son évolution. Le taux de la journée tient compte des volumes de chaque heure.

**Exemple BoxOnLine.** Sur 60 passages, 20 KO donnent 33,3 %. Avec un taux journalier de 25,2 %, l’écart affiché est de **+8,1 points**. Consultez les dernières heures terminées pour distinguer une hausse durable d’un pic ponctuel. Si le volume est inférieur au minimum configuré, la courbe ou l’alerte peut manquer. Une heure sans dossier ne permet pas de calculer un pourcentage.

Dans **Visibilité**, conservez les indicateurs utiles au public du tableau, par exemple les volumes et le rendement. Les données de relance et de récupération dépendent de la source. Masquer un champ modifie sa présentation et ne modifie pas les droits Jeedom.

## Cadenceur ATS · Lire le réalisé et l’objectif

Avec **324 / 685**, le premier nombre indique la quantité réalisée et le second l’objectif de la journée. La progression est de **47,3 %**. Si le planning prévoit 282 unités à cet instant, la ligne a **42 unités d’avance**.

- Le cadre d’avance ou de retard est vert à partir de zéro et rouge en dessous.
- Pour une efficience configurée avec un seuil strict de 95 %, 95 % reste rouge et 96 % passe au vert. Distinguez ce réglage des couleurs transmises par ATS.
- Vérifiez l’heure du relevé avant d’interpréter un écart. Si la collecte a lieu toutes les 30 minutes, prévoyez une marge pour le signalement des données anciennes.

Sur les tuiles ATS et Production, choisissez le format **Normal**, **Compact** ou **Mini** selon l’espace disponible. Adaptez la taille des valeurs et les champs visibles. Pour colorer la tuile selon un indicateur, sélectionnez sa **valeur principale** puis réglez ses seuils dans **Style**. Contrôlez le contraste avec le thème actif. Les [animations du tableau de bord](./animations.html) se règlent séparément.

## Linky · Vérifier les heures pleines et creuses

Si la tuile affiche HC pendant les heures pleines, ouvrez **Données** puis l’affectation **Tarif**. Comparez les valeurs des commandes du même compteur dans Jeedom.

- En téléinformation historique, choisissez **PTEC** pour la période en cours. **OPTARIF** décrit l’option du contrat et peut rester sur HC pendant les heures pleines.
- En mode standard, recherchez **LTARF** si votre équipement le fournit.

Validez avec **Terminer**, enregistrez et contrôlez l’affectation après actualisation. Vérifiez aussi que l’index total correspond à une commande de cumul, par exemple EAST en mode standard, et que les index HP et HC restent distincts.
