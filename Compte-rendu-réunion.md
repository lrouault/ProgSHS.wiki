# 24 / 10 / 2016
## But:
- Quelle pourcentage de grains pour que la réaction se propage sans que la température dépasse la température max que peuvent atteindre les fibres.

## Physique:
- Réaction: 3Si + 2N2 -> Si3N4 + DrH
- Réactif: poudre organisée en CFC ?
- Gaz (N2) à 300 bar
- Fibre anisotrope...

# 20 / 10 / 2016
## Matériau:
- 2 Matériaux avant et après le front
- Propriétés qui varient en fct de la température

## Modèle:
- Implicite 
- Volume finie
- Conditions aux bords
-> Dans la matrice / vecteur conditions aux bords

## Parallèlisation:
- Pk pas partager en ligne pour équilibrer les charges

## AMR:
- AMR front tracking (lien:...)
- Remailler de 2 niveaux (plus devient compliqué)

## Idée de planning:
- Base de code propre
- Séparer le travail (un qui cherche à //, autre recherche sur AMR)

## A Faire:
- (TOUS) Base de code propre (implicite / VF) + Validation
- (TOUS) Trouver les lois d'évolution des propriétés des matériaux OU valeurs en différentes température et fonction interpolation
- (TOUS) Calcul des condition limites
- (TOUS) Réfléchir si on préfère se pencher "plus" sur AMR ou //
- (LAURENT) Température adiabatique


