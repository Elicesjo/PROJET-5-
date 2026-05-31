# Audit de données e-commerce — Bottleneck

> Détecter et corriger les anomalies de données (doublons, valeurs manquantes, incohérences) dans les fichiers ERP, web et liaison d'une boutique de vins en ligne.

**Stack** · Python · Pandas · Matplotlib · Seaborn · Jupyter

---

## Contexte

Bottleneck est une boutique de vins en ligne dont les données de vente sont réparties sur 3 fichiers sources (ERP, web, liaison). Le projet consiste à auditer la qualité de ces données, les nettoyer, les consolider et produire une analyse des ventes exploitable par les équipes métier.

## Méthodologie

1. **Audit qualité** — identification des doublons, valeurs manquantes et incohérences dans les 3 tables
2. **Nettoyage** — correction des anomalies, standardisation des formats, jointures entre tables
3. **Consolidation** — constitution d'un dataset unique prêt à l'analyse
4. **Analyse des ventes** — CA par produit, par catégorie et par période

## Résultats clés

- Dataset consolidé nettoyé sur les 3 sources (ERP / web / liaison)
- Identification des principales anomalies et de leur impact sur le chiffre d'affaires reporté
- Analyse des ventes par produit et par période restituée en visualisations

## Contenu du repo

| Fichier | Description |
|---------|-------------|
| `analyse_bottleneck.ipynb` | Notebook complet — nettoyage, consolidation, analyse |
| `presentation.pptx` | Présentation des résultats |

> **Note** : les fichiers de données sources (ERP, web, liaison) ne sont pas inclus pour des raisons de confidentialité.

---

*Formation Data Analyst — OpenClassrooms × ENSAE · Projet 5*
