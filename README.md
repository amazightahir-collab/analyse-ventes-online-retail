# Analyse des ventes d'un e-commerce : ANOVA, régression et segmentation clients

> **En une phrase :** sur 390 000+ lignes de ventes d'un e-commerce de cadeaux, j'identifie les pays et les clients qui portent le chiffre d'affaires, puis je segmente 4 338 clients en 4 groupes, avec une action marketing pour chacun.

> 📓 **[Voir le notebook complet](https://nbviewer.org/github/amazightahir-collab/analyse-ventes-online-retail/blob/main/analyse_ventes_online_retail.ipynb)** (si l'aperçu GitHub ne s'affiche pas)

## 1. Contexte et question métier
Un e-commerce britannique de cadeaux vend en ligne à des particuliers et à des grossistes dans près de 40 pays. Questions :
- D'où vient le chiffre d'affaires (pays, produits, saisonnalité) ?
- Le montant moyen des commandes varie-t-il vraiment selon le pays ?
- Quels profils de clients faut-il traiter différemment ?

## 2. Données
- **Online Retail** (UCI Machine Learning Repository) : transactions de décembre 2010 à décembre 2011. Fichier à placer dans `data/Online Retail.xlsx` (non inclus).
- Nettoyage : suppression de 5 225 doublons, des lignes sans identifiant client (135 080), des commandes annulées et des quantités ou prix négatifs (retours).
- Après nettoyage : **18 532 commandes, 4 338 clients, 3 665 produits**.

## 3. Méthode
1. **Analyse exploratoire** : chiffre d'affaires par mois, par pays et par produit, heatmap mois × jour de la semaine.
2. **Statistiques descriptives** et matrice de corrélation.
3. **ANOVA** : le montant des lignes de commande diffère-t-il selon le pays (10 premiers pays) ?
4. **Régression linéaire multiple** sur le montant (statsmodels).
5. **Segmentation K-Means** sur des indicateurs clients (montant dépensé, nombre d'achats, quantités, récence), avec choix de k par la méthode du coude.

Outils : Python (Pandas, NumPy, Matplotlib, Seaborn, statsmodels, scikit-learn).

## 4. Résultats clés
- **Le Royaume-Uni représente l'essentiel du chiffre d'affaires** (7,3 M£), loin devant les Pays-Bas (285 k£) et l'Irlande (265 k£).
- **Forte saisonnalité** : le chiffre d'affaires mensuel passe d'environ 0,65 M£ en août à plus de 1,1 M£ en novembre 2011, pic des achats de fin d'année.
- **ANOVA** : le montant moyen diffère significativement selon le pays (F = 40,8, p < 0,001). Pays-Bas (121 £) et Australie (117 £) ont des montants par ligne près de 6 fois supérieurs au Royaume-Uni (21 £), signe probable d'achats en gros.
- **Segmentation en 4 groupes de clients :**

| Segment | Dépense moyenne | Achats moyens | Action recommandée |
|---|---|---|---|
| Petits clients | 564 £ | 27 | Réactivation : relances, offres de bienvenue |
| Clients moyens | 1 945 £ | 101 | Upsell : packs, offres « 2+1 », recommandations |
| Très gros clients (grossistes) | 121 183 £ | 916 | Programme VIP, tarifs dégressifs |
| Clients ultra-fréquents | 70 612 £ | 5 717 | Contrats récurrents, livraison prioritaire |

![Chiffre d'affaires par mois](images/fig1.png)
![Montant dépensé par segment](images/fig11.png)

## 5. Limites
- La régression explique 84 % de la variance du montant, mais le montant est construit à partir de la quantité et du prix : ce score reflète surtout cette relation mécanique, pas un vrai pouvoir prédictif.
- Les deux segments « gros clients » regroupent très peu de clients : à consolider avec une segmentation RFM classique.

## 6. Structure du dépôt
```
├── analyse_ventes_online_retail.ipynb   # analyse complète
├── images/                              # graphiques
└── README.md
```

---
Amazigh TAHIR · [Portfolio](https://amazightahir-collab.github.io) · [LinkedIn](https://www.linkedin.com/in/amazigh-tahir)
