# 1. Import
    * Télécharger les données : [OpenData Paris](https://opendata.paris.fr/explore/dataset/comptage-velo-donnees-compteurs/export/?disjunctive.id_compteur&disjunctive.nom_compteur&disjunctive.id&disjunctive.name)
    * Obtenir les données
        ◦ Texte/CSV
        ◦ comptage-velo-données-compteurs
        ◦ Transformer les données

# 2.1 Nettoyage : formatage
    • Formatage (changement de valeurs, de type, fractionnement de données)
    • Tout pour que l'utilisation des données soit facile
    • Colonnes Coordonnée bizarre (caractères spéciaux)  Type de fichier Windows > UTF8
        ◦ Source / Paramètres
        ◦ Origine du fichier : 65001 UTF8
    • Comptage horaire > entier
        ◦ ABC > Nombre entier : erreur
        ◦ Suppression de la dernière action
        ◦ ClicD Remplacer les valeurs ". remplacé par ,"
        ◦ ABC > Nombre entier
    • Date installation > Date
        ◦ ABD > Date
    • Date et heure de comptage > Date / Heure
        ◦ ClicD / Fractionner / Par délimiteur / Personalisé / T
        ◦ Renommage Date de comptage
        ◦ Renommage Heure de comptage
        ◦ Heure de comptage > Entier
        ◦ H > Entier KO
            ▪ Suppression de la dernière action
            ▪ ClicD / Fractionner / Délimiteur / : / Le + à gauche
    • Latitude, Longitude > séparer
        ◦ ClicD / Fractionner / Par délimiteur / , 
        ◦ Renommer Latitude, Longitude
    • Fermer et appliquer

# 2.2 Nettoyage : valeurs aberrantes
    • Présentation écran : 
        ◦ Champs / Visualisations / Filtres / Rapport
        ◦ En haut un menu que nous n'utiliserons pas aujourd'hui
    • Principes de mise en qualité
        ◦ Pour la mise en qualité : utilise les visuels standard : nuage de points
        ◦ Essayer de voir en terme de Date et d'emplacement s'il y a des anomalies
        ◦ Anomalie : écart type est un indicateur qui permet de mesurer la dispersion des données et ainsi d'identifier les valeurs anormales
    • Par date
        ◦ Axe X : Heure de comptage
        ◦ Axe Y : Ecart type de Comptage
        ◦ Légende : Date de comptage
        ◦ Info bulles : Nom du compteur
        ◦ Observation : Avenue Georges Pompidou
    • Par site
        ◦ Axe X : Heure de comptage
        ◦ Axe Y : Ecart type de Comptage
        ◦ Légende : Nom du compteur
        ◦ Info bulles : Date de comptage
        ◦ Observation : 13/14 mars 
    • Nécessite une investigation métier
        ◦ Peut ne pas prendre en compte ces données pour avoir des moyennes fiables
        ◦ Enlever 
        ◦ On a donc un soucis dans les données les 13 et 14 mars voie G. Pompidou
        ◦ Je vous propose de ne pas prendre en compte les données du 13 et 14 mars
        ◦ Filtre dans toutes les pages sur la date de comptage
            ▪ Est avant le 13/03/21
            ▪ Appliquer le filtre
# 3. Exploration
    • Objectifs          
        ◦ Comprendre les grandes tendances
    • Evolution dans le temps
        ◦ Graphique en courbes
        ◦ Date / Comptage
        ◦ Manque une info : jour de la semaine
            ▪ Nouvelle colonne
            ▪ WEEKDAY 2
    • Evolution par jours
        ◦ Graphique en courbes
        ◦ Jour / Comptage
    • Typologie des journées par heure
        ◦ Graphique en courbes
        ◦ Heure / Comptage
        ◦ Légende : Jour
    • Géographiquement
        ◦ Carte Azure
        ◦ Latitude
        ◦ Longitude
        ◦ Comptage horaire
        ◦ Nom du compteur
# 4. Visualisation
    • Méthode
        ◦ Commence par une question a laquelle on veut répondre
        ◦ Circulation vélo : ou et quand réaliser les actions de sensibilisation à la sécurité ?
    • Ou
        ◦ Copie de la carte
    • Quand
        ◦ Mois : Histogramme groupé / Date / Moyenne comptage
        ◦ Jour : Histogramme groupé / Jour / Moyenne comptage
        ◦ Heure : Histogramme groupé / Heure / Moyenne comptage
    • Pour affiner
        ◦ Segment : Comptage
    • Un peu de design
        ◦ Fond gris
    • Titres
