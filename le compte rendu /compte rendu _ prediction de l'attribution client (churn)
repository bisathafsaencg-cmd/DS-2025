1. Contexte et objectif du projet

Dans un contexte de forte concurrence, les entreprises de télécommunications font face à un problème majeur : la perte de clients, appelée attrition (churn).
L’objectif de ce projet est de prédire le churn des clients à partir de données historiques afin d’aider l’entreprise à anticiper les départs et à mettre en place des stratégies de rétention ciblées.

Ce projet s’inscrit dans une démarche complète de Data Science, allant de l’exploration des données jusqu’à la construction et l’évaluation de modèles de Machine Learning.

⸻

2. Description du dataset

Le jeu de données utilisé est le Telco Customer Churn Dataset, contenant 7 043 clients et 21 variables.

Types de variables :
	•	Données démographiques : genre, seniorité, situation familiale
	•	Informations contractuelles : type de contrat, durée d’abonnement (tenure), méthode de paiement
	•	Services souscrits : Internet, sécurité en ligne, streaming, support technique
	•	Variables financières : charges mensuelles (MonthlyCharges), charges totales (TotalCharges)
	•	Variable cible :
	•	Churn :
	•	0 → client fidèle
	•	1 → client ayant quitté l’entreprise

⸻

3. Prétraitement des données

Plusieurs étapes de nettoyage et de préparation ont été appliquées :
	•	Conversion de la variable TotalCharges en format numérique
	•	Imputation des valeurs manquantes par la moyenne
	•	Encodage des variables catégorielles à l’aide de Label Encoding
	•	Suppression de la variable customerID (identifiant non pertinent pour la prédiction)

Ces étapes garantissent la compatibilité des données avec les algorithmes de Machine Learning.

4. Analyse Exploratoire des Données (EDA)

L’analyse exploratoire a permis de dégager plusieurs observations importantes :
	•	Les clients ayant une faible ancienneté (tenure) sont plus susceptibles de quitter l’entreprise
	•	Les clients avec des charges mensuelles élevées présentent un taux de churn plus important
	•	Les contrats mensuels sont associés à plus d’attrition que les contrats longue durée
	•	Une corrélation négative est observée entre tenure et Churn

Les visualisations (histogrammes, boxplots et matrice de corrélation) ont facilité l’interprétation de ces tendances.

5. Modélisation Machine Learning

Trois modèles de classification supervisée ont été testés :
	•	Régression Logistique
	•	Random Forest
	•	XGBoost

Les données ont été divisées en :
	•	80 % pour l’entraînement
	•	20 % pour le test

Les performances ont été évaluées à l’aide des métriques suivantes :
	•	Accuracy
	•	Precision
	•	Recall
	•	F1-score
	•	Matrice de confusion


6. Résultats et interprétation

Le modèle Random Forest s’est révélé le plus performant globalement :
	•	Bonne capacité à prédire les clients fidèles
	•	Performances correctes sur la détection du churn
	•	Bon compromis entre précision et rappel

Les matrices de confusion montrent que le modèle identifie correctement la majorité des clients restant, tout en détectant une partie significative des clients à risque de départ.

Une optimisation des hyperparamètres via GridSearchCV a permis d’améliorer légèrement les performances sans augmenter excessivement le temps de calcul.


7. Limites et pistes d’amélioration

Malgré de bons résultats, certaines limites subsistent :
	•	Déséquilibre entre les classes (moins de clients churn)
	•	Rappel perfectible sur la classe des clients quittant l’entreprise

Améliorations possibles :
	•	Utilisation de techniques de rééquilibrage (SMOTE)
	•	Feature engineering plus avancé
	•	Test de modèles supplémentaires (LightGBM, CatBoost)


8. Conclusion

Ce projet démontre l’efficacité des méthodes de Machine Learning pour anticiper l’attrition client.
Grâce à une analyse approfondie des données et à l’évaluation de plusieurs modèles, il est possible d’identifier les clients à risque et de fournir une valeur métier concrète à l’entreprise.

Ce travail illustre l’ensemble du cycle de vie d’un projet Data Science, depuis la compréhension du problème jusqu’à l’interprétation des résultats.
