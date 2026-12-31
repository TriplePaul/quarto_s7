---
id: ii_cognition_visuelle_mermillod__1_la_voie_ventrale
aliases:
  - ii_cognition_visuelle_mermillod__1_la_voie_ventrale
tags: []
class: cog_visu
---

# 1. La voie ventrale — révision 2

## 1. La voie ventrale

1 - _Quelle proportion du cortex la vision occupe-t-elle ?_

40%

2 - _Où se trouvent les neurones sensibles à des formes spécifiques ?_

AIT

3 - _Qu'est-ce qu'un neurone category-specific ?_

sensible à une catégorie de stimuli spécifque indépendament de la position etc

4 - _Quel processus rend ces neurones indépendants de la position ?_

Le processus de convolution-pooling

5 - _À quoi ces neurones sont-ils invariants en plus de la position ?_

Taille, rotation

6 - _Que conclut-on sur les cellules qui répondent à des formes ou catégories ?_

On conclut que y'a des neurones spécifiques aux catégories, et pas de neurone
grandm-,ère

Qu'elles répondent aux formes et catégories mais pas neurones grand-mère (le
neurone grand mère c'est dans l'hippocampe plus tard)

7 - _Quelle organisation des aires visuelles rappelle le deep learning ?_

convolution pooling

8 - _Comment un CNN catégorise-t-il une scène naturelle ?_

par convolution pooling

9 - _À quel type de manipulation les CNN sont-ils vulnérables ?_

attaques adverses, c'est-à-dire manipuer leur output par whitebox ou blackbox

10 - _Quelle hypothèse fait des BFS un moyen de résister aux attaques
adverses ?_

Qu'elles sont plus utiles à la catégorisation et moins manipulables

11 - _Quelles connexions sont plus nombreuses dans les aires visuelles ?_

Top-down

12 - _Sur quoi repose l'hypothèse du cerveau prédictif ?_

Que le cerveau prédit à partir des BFS la forme du stimulus qu'il va voir pour
optimiser sa détection avec les HFS par rétro injection

Que notre perception fait des prédictions à partir de séries temporelles pour
meiux catégoriser, en se basant sur les BFS et rétro-injection top down pour
guider la perception

13 - _Quelles étapes décrivent le fonctionnement d'un CNN ?_

convolution-pooling

14 - _Quel type de fonctions un CNN apprend-il ?_

complexes, non linéaires

15 - _Quel est le statut des CNN du point de vue de l'interprétabilité ?_

on peut pas trop

16 - _Que partagent les IA et les humains pour catégoriser les visages ?_

les mêmes cartes de saillance

17 - _Qu'est-ce que le brain decoding ?_

Uitilisation de l'ia pour décoder les tenseurs issus des IRM pour identifier les
capacités cognitives utilisées par des participants

18 - _Quelles données cérébrales sont utilisées pour le brain decoding ?_

tenseurs

19 - _Qu'utilisent les transformeurs à la place des couches
convolution-pooling ?_

multiplications de matrices

20 - _Comment l'information est-elle encodée dans un transformeur ?_

différamment

## Réponses

1 - Un quart du cortex.

2 - Dans le cortex inféro-temporal (IT).

3 - Un neurone spécifique à une catégorie de stimulus, comme un neurone
« chaise ».

4 - Le processus de convolution-pooling, qui augmente l'abstraction.

5 - À la taille, quelle que soit la distance, et aux caractéristiques de
surface.

6 - Elles répondent aux formes et catégories, mais il n'y a pas de cellules
grand-mère.

7 - Une organisation en champs récepteurs et pooling.

8 - Par une hiérarchie de convolution-pooling jusqu'à un neurone de haut niveau.

9 - Aux attaques adverses, des manipulations blackbox ou whitebox qui faussent
la catégorisation.

10 - Les BFS seraient meilleures pour résister aux attaques adverses.

11 - Les connexions top-down sont plus nombreuses que les connexions bottom-up.

12 - Sur les basses fréquences spatiales et les connexions top-down.

13 - Un vecteur d'entrée, des couches convolution-pooling qui extraient les
features, puis la catégorisation.

14 - Des fonctions complexes de relations non linéaires.

15 - Ce ne sont pas des boîtes noires.

16 - Les mêmes cartes de saillance.

17 - Déduire à quoi une personne pense à partir de données cérébrales.

18 - Des IRM au cours du temps, donc des données 4D (tenseurs).

19 - Des matrices attentionnelles, ou attention multi-têtes.

20 - Chaque vecteur est décomposé en une série query-key-value.
