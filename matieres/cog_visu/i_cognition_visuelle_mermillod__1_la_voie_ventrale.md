---
id: i_cognition_visuelle_mermillod__1_la_voie_ventrale
aliases:
  - i_cognition_visuelle_mermillod__1_la_voie_ventrale
tags: []
class: cog_visu
---

# 1. La voie ventrale — révision 1

## 1. La voie ventrale

1 - _Où trouve-t-on des neurones sensibles à des formes spécifiques ?_

Dans IT

2 - _Qu'est-ce qu'un neurone category-specific ?_

Un neurone qui répond à une catégorie de stimulus spécifique

3 - _Quel processus rend ces neurones indépendants de la position ?_

Convolution-pooling

4 - _À quelles autres variations ces neurones sont-ils invariants ?_

De taille et position etc

5 - _Que conclut-on sur les cellules qui répondent à des formes ou catégories ?_

Qu'elels sont catégorie-spécifique et donc il n'y a pas de cellule grandm-mère

6 - _Quelle organisation de ces aires est similaire au deep learning ?_

Convolution-pooling / champ récépteur

7 - _Comment les CNN produisent-ils une catégorisation ?_

Par hiéarchie de convolution pooilng à partir d'une sc`ene visuelle`

8 - _À quoi les CNN sont-ils vulnérables ?_

Aux attaques adverses

9 - _Qu'est-ce qu'une attaque adverse ?_

Manipuler l'output de l'ia

10 - _Quelle première hypothèse permet de résister aux attaques adverses ?_

Se baser sur les BFS limite les attaques adverses

11 - _Quelle seconde hypothèse permet de résister aux attaques adverses ?_

Faire des prédictions par des rétroinjections sur des séries temporelles permet
d'éviter les attaques adverses

12 - _Sur quoi est fondée l'hypothèse du cerveau prédictif ?_

Qu'on a plus de connexions descendantes

13 - _Comment fonctionne un CNN, de l'entrée à la sortie ?_

Un CNN fonctionne par convoultion-poolin

14 - _Quel type de fonctions le CNN trouve-t-il ?_

Non-linéaires

15 - _Que peut-on dire de l'interprétabilité des CNN ?_

Ce ne sont pas des boîtes noires

16 - _Qu'est-ce qui est commun entre IA et humains pour catégoriser les visages
?_

On utilise les mêmes cartes de saillance

17 - _Quelles données IRM utilise-t-on pour le brain decoding ?_

18 - _Que met-on en entrée et en sortie du brain decoding ?_

19 - _Que fait le brain decoding ?_

20 - _Que cherche-t-on à déterminer avec les zones cérébrales ?_

21 - _Qu'utilisent les transformeurs à la place des couches convolution-pooling
?_

22 - _Comment les transformeurs encodent-ils l'information ?_

## Réponses

1 - Dans le cortex inféro-temporal.

2 - Un neurone spécifique à une catégorie de stimulus, comme un neurone « chaise
».

3 - Le processus de convolution-pooling, qui augmente l'abstraction.

4 - À la taille (quelle que soit la distance) et aux caractéristiques de
surface.

5 - Il n'y a pas de cellules grand-mère.

6 - Une organisation en champs récepteurs/pooling.

7 - Par une hiérarchie de convolution-pooling à partir d'une scène naturelle.

8 - Aux attaques adverses.

9 - Une manipulation des IA (blackbox ou whitebox) pour fausser la
catégorisation.

10 - Les BFS sont meilleures pour résister aux attaques adverses.

11 - Reproduire les connexions top-down des aires visuelles pour guider la
cognition.

12 - Sur les basses fréquences spatiales.

13 - Un vecteur de données en entrée, des couches convolution-pooling extraient
les features, puis catégorisation.

14 - Des fonctions complexes de relations non linéaires.

15 - Ce ne sont pas des boîtes noires.

16 - Les cartes de saillance utilisées sont les mêmes.

17 - Des IRM au cours du temps, donc des données 4D (tenseurs).

18 - Volumes cérébraux en entrée, fonctions cognitives en sortie.

19 - À partir des données IRM, indiquer ce à quoi la personne est en train de
penser.

20 - Quelles zones cérébrales ont permis de connaître les activités cognitives
des participants.

21 - Des matrices attentionnelles (attention multitéte).

22 - Piles de mots en matrices, vecteurs décomposés en série query-key-value ;
toujours des CNN.
