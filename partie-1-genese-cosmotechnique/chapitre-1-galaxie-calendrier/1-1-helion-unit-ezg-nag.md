# 1.1 Helion Unit, EZG et Nouvel An galactique

## Helion Unit (HEL) - Definition technique

Helion Unit traduit un segment de l orbite solaire autour de Sagittarius A* en une unite temporelle stable et mesurable. Cette unite permet de quantifier la position du Soleil dans sa trajectoire galactique.

**Valeur physique** : 1 HEL = 230 ans terrestres (approximativement)

**Base de calcul** : L orbite galactique complete dure environ 230 millions d annees terrestres. En divisant cette orbite en un milliard d unites HEL, on obtient une granularite adaptee aux echelles humaines.

## Epoque Zero Galactique (EZG)

L Epoque Zero Galactique definit l origine absolue de la datation cosmique. C est le point de reference temporelle initiale utilisee pour :

- La datation TG (Temps Galactique)
- Les simulations cosmologiques
- Les archives millenaires (NNL)
- Les structures MULS (RFC-0002)

**Proprietes** :
- Repere universel independant du calendrier humain
- Compatible avec SUCL
- Invariant structurel

**Notation** : TG = 0 EZG

**Utilisation** : Archivage longue duree, datation multi-civilisationnelle, geodynamique cosmique, reconstruction temporelle SUCL

## Nouvel An Galactique (NAG)

L ISO TG-HEL/2026 fixe le Nouvel An Galactique au **1er janvier, 00:00 UTC** (calendrier gregorien). Ce choix strategique :

- Aligne une convention humaine sur un increment HEL
- Permet aux collectifs de celebrer une bascule cosmique sans recalcul constant
- Cree un point de synchronisation annuel entre temporalite humaine et galactique

**Notation** : NAG-2026, format TG : TG(HEL + 1)

**Domaine d application** :
- Archives civilisationnelles
- Systemes de datation scientifique
- Protocoles SUCL
- Normes MULS RFC-0002
- Bases de donnees cosmographiques

## Role pour SUCL

SUCL consomme directement les couples {EZG, HEL} pour remplir le champ `SUCL-TIME.GALACTIC`. Ainsi, tout evenement stocke dans une archive NNL peut etre reconverti en annees humaines ou galactiques sans perte.

**Exemple d encodage** :
```
SUCL-TIME {
  LOCAL: "2025-11-23 12:00";
  GALACTIC: "HEL8.8021";
}
```

Ce pont apaise l angoisse de l echelle en offrant des reperes simples : une date gregorienne continue a exister, mais elle porte desormais une empreinte galactique.

## Unites derivees du TG

Pour faciliter l usage quotidien, le systeme TG propose des subdivisions en base 10 :

- **COS** (Cycle d Orbite Solaire) : 1 HEL = 1000 COS, donc 1 COS ≈ 84 jours terrestres
- **G** (Galace) : 1 COS = 100 G, donc 1 G ≈ 20 heures terrestres
- **sG** (subgalace) : 1 G = 100 sG, donc 1 sG ≈ 12 minutes
- **µG** (microgalace) : 1 sG = 100 µG, donc 1 µG ≈ 7 secondes

Ces unites permettent de travailler avec des echelles digestes tout en restant connectees a la trajectoire galactique.
