# 4.1 RFC-0000, grammaire MML et balises

## RFC-0000 - La constitution du systeme Germini

Le RFC-0000 definit la structure officielle de tous les RFC du systeme Germini. Il impose un format uniforme garantissant la lisibilite, la tracabilite et l automatisation.

### En-tete minimal obligatoire

Chaque RFC doit commencer par un en-tete contenant :

- `#T` : Titre principal du RFC
- `#M Statut:` : Statut officiel (Officiel, Projet, Deprecie)
- `#M Version:` : Numero de version (ex: 1.0, 2.0)
- `#M Date:` : Date de publication (format YYYY-MM-DD)
- `#M Auteur:` : Auteur ou entite responsable
- `#M Famille:` : Famille thematique (0XXX, 01XX, etc.)
- `#M Couche-Germini:` : Couche impactee (CORE, TUHC, DFL, EML, MULS, SYMBOL, EXO)
- `#M Langages-Utilises:` : Liste des langages utilises (MML, TULC, DFL, etc.)

### Corps structure

Le corps du RFC utilise les balises MML suivantes :

- `#O` : Objectifs du RFC
- `#D` : Definitions formelles
- `#R` : Regles et specifications
- `#E` : Exemples concrets
- `#C` : Compatibilite avec autres RFC ou standards
- `#X` : Annexes optionnelles

### Bloc historique

Chaque RFC se termine par un bloc historique listant les versions successives avec leurs dates et modifications principales.

## Balises MML officielles

MML (Minimal Markup Language) propose 12 balises canoniques suffisantes pour 95% des usages :

| Balise | Usage |
|--------|-------|
| `#T` | Titre principal |
| `#ST` | Sous-titre |
| `#D` | Definition |
| `#E` | Exemple |
| `#R` | Regle / specification |
| `#O` | Objectif |
| `#C` | Concept |
| `#P` | Paragraphe |
| `#L` | Liste |
| `#K` | Cle / valeur |
| `#X` | Extension externe |
| `#M` | Metadonnees |

**Principe** : Les balises ne se ferment pas. MML est lineaire comme Markdown, facilitant la lecture humaine et l automatisation.

## Grammaire formelle (BNF)

La grammaire MML peut etre decrite formellement :

```
<mml-document> ::= <mml-line>*
<mml-line> ::= <tag> <space> <content>
<tag> ::= "#" <letter> | "#" <letter><letter>
<letter> ::= A-Z | Φ
<content> ::= <char>*
```

Cette BNF permet :
- La creation d interpretateurs automatiques
- La conversion vers HTML/MD/PDF
- L integration dans GitHub Actions
- La validation syntaxique

## Exemple de RFC conforme

```
#T RFC-0001 - TUHC : Theorie Unifiee du Hors-Champ
#M Statut: Officiel
#M Version: 1.0
#M Date: 2025-11-23
#M Auteur: Germini
#M Famille: 0XXX
#M Couche-Germini: TUHC
#M Langages-Utilises: MML, TULC

#O Definir le hors-champ comme espace implicite porteur des morphs

#D Hors-champ : Espace invisible operant sur les structures visibles

#R Tout morph TUHC doit etre encode avec sa signature implicite

#E Exemple de morph : Morph-B (ordre structurant)

#M Historique:
v1.0 (2025-11-23) : Creation
```

## Benefices de cette structure

Les balises courtes facilitent :
- **Les revues** : Les lecteurs reconnaissent instantanement la structure
- **L automatisation** : Transformation MML -> Markdown -> PDF sans perte
- **La validation** : Scripts peuvent verifier la presence des champs obligatoires
- **La navigation** : Outils peuvent generer des index automatiques

Cette simplicite reduit la charge cognitive et accelere l adoption du systeme Germini.
