# Gestion optimale d'une retenue d'eau en période de sécheresse

Projet de Master 1 – Ingénierie Mathématique appliquée à l'Environnement, Avignon Université (2026).

## Objectif

Modéliser et optimiser la gestion d'une retenue d'eau en période de sécheresse sur un horizon annuel de 36 périodes, en tenant compte des besoins en eau potable, de l'irrigation agricole, du débit écologique et de la production hydroélectrique.

## Méthodologie

- Modélisation mathématique à 144 variables de décision.
- Optimisation non linéaire sous contraintes.
- Étude de convexité et calcul des matrices hessiennes.
- Démonstration théorique et numérique de la non-convexité du problème.
- Résolution numérique sous Julia avec JuMP et Ipopt.
- Vérification numérique des contraintes.
- Visualisation et interprétation des résultats.
- Analyse de sensibilité et influence des points initiaux.

## Principaux résultats

- Satisfaction de 100 % de la demande en eau potable dans le scénario de référence.
- Identification des périodes critiques de sécheresse.
- Mise en évidence des limitations liées à la capacité de la turbine.
- Comparaison de différents scénarios hydriques, économiques et environnementaux.

La solution obtenue est admissible, mais son optimalité globale n'est pas garantie.

## Technologies utilisées

- Julia
- JuMP
- Ipopt
- Google Colab
- LaTeX

## Compétences mobilisées

Modélisation mathématique, optimisation numérique, analyse de données, programmation scientifique et aide à la décision environnementale.

## Auteur

Lucie Gonçalves