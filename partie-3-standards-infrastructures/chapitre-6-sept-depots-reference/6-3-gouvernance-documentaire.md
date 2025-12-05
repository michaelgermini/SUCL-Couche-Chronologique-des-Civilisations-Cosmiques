# 6.3 Gouvernance documentaire des depots

La gouvernance documentaire garantit que tous les depots suivent les memes regles, facilitant la maintenance et la contribution. Cette section detaille les regles, les processus et les outils.

## Regles essentielles

### Format des normes

Toutes les normes ISO doivent etre en format Markdown (`.md`) :

- **Avantage** : Lisibilite humaine et automatisation facile
- **Standard** : Markdown avec extensions GitHub (tables, code blocks)
- **Validation** : Scripts automatiques verifient le format

### Format des exemples

Tous les exemples doivent etre en texte simple :

- **Avantage** : Pas de dependance a des outils specifiques
- **Standard** : Texte ASCII avec encodage UTF-8
- **Validation** : Scripts verifient l encodage et la lisibilite

### Reference des modifications critiques

Toutes les modifications critiques doivent etre referencees dans RFC-9999 :

- **RFC-9999** : Index meta des modifications majeures
- **Processus** : Toute modification impactant plusieurs depots doit etre documentee
- **Traçabilite** : Chaque modification critique a un identifiant unique

## Processus de modification

### Branche ISO-YYYY

Chaque modification majeure suit le processus de branche ISO-YYYY :

```
1. CREER_BRANCH("ISO-2026")
2. MODIFIER_NORMES()
3. CREER_RFC_9999_ENTRY()
4. REVUE_CROISEE()
5. VALIDATION()
6. MERGE_TO_MAIN()
7. PUBLICATION_SYNCHRONISEE()
```

**Etapes detaillees** :

1. **Creation de branche** : `git checkout -b ISO-2026`
2. **Modification des normes** : Modifications dans les fichiers `.md`
3. **Entree RFC-9999** : Documentation de la modification dans RFC-9999
4. **Revue croisee** : Revue par au moins deux personnes independantes
5. **Validation** : Tests automatiques et validation manuelle
6. **Merge** : Integration dans la branche principale
7. **Publication** : Publication synchronisee dans tous les depots concernes

### Revue croisee

La revue croisee garantit la qualite :

**Participants** :
- Au moins un ingenieur technique
- Au moins un mediateur/chamane (pour coherence narrative)
- Optionnellement : un utilisateur communautaire

**Checklist** :
- [ ] Format respecte (Markdown, encodage UTF-8)
- [ ] Exemples fonctionnels
- [ ] Compatibilite avec les autres depots
- [ ] Documentation complete
- [ ] RFC-9999 mis a jour

### Publication synchronisee

La publication doit etre synchronisee entre tous les depots concernes :

```
PUBLISH_SYNCHRONIZED(changes) {
  affected_repos = DETECT_AFFECTED_REPOS(changes)
  
  FOR each repo IN affected_repos {
    APPLY_CHANGES(repo, changes)
    RUN_TESTS(repo)
    CREATE_RELEASE(repo, version)
  }
  
  UPDATE_COSMIC_FRAMEWORK(changes)
  ANNOUNCE_PUBLICATION(changes)
}
```

**Garanties** :
- Tous les depots sont mis a jour simultanement
- Les tests passent dans tous les depots
- Les releases sont creees avec la meme version
- Cosmic Framework est mis a jour pour refleter les changements

## Outils de gouvernance

### Scripts de validation

Des scripts automatiques valident :

- **Format Markdown** : Verification de la syntaxe
- **Encodage UTF-8** : Detection des problemes d encodage
- **Liens internes** : Verification que tous les liens fonctionnent
- **References RFC** : Verification que les references RFC existent
- **Exemples** : Execution automatique des exemples de code

### Tableaux de bord

Des tableaux de bord affichent :

- **Statut des depots** : Etat de chaque depot (a jour, en retard, erreur)
- **Dependances** : Graphique des dependances entre depots
- **Modifications recentes** : Liste des modifications recentes
- **Problemes detectes** : Liste des problemes a resoudre

### Automatisation GitHub Actions

GitHub Actions automatise :

- **Validation** : Validation automatique a chaque commit
- **Tests** : Execution des tests automatiques
- **Deploiement** : Deploiement automatique apres validation
- **Notification** : Notification des parties prenantes

## Gestion des versions

### Schema de versionnement

Toutes les normes suivent le schema SemVer (Semantic Versioning) :

- **MAJOR** : Changements incompatibles
- **MINOR** : Nouvelles fonctionnalites compatibles
- **PATCH** : Corrections de bugs compatibles

**Exemple** : `ISO-SUCL-02-2026-v2.1.3`
- `2` : Version majeure (incompatible avec v1.x)
- `1` : Version mineure (nouvelles fonctionnalites)
- `3` : Version patch (corrections)

### Compatibilite retrograde

Les modifications doivent respecter la compatibilite retrograde quand possible :

- **Regle** : Les anciennes versions doivent continuer a fonctionner
- **Exception** : Les versions MAJOR peuvent casser la compatibilite
- **Migration** : Des guides de migration sont fournis pour les versions MAJOR

## Documentation des modifications

### RFC-9999 : Index meta

RFC-9999 maintient un index de toutes les modifications critiques :

```
RFC-9999-ENTRY {
  id: "RFC-9999-2026-001";
  date: "2025-11-23";
  type: "MAJOR";
  affected_repos: ["TG", "SUCL", "MULS"];
  description: "Ajout de la couche STRUCT dans SUCL v2.0";
  migration_guide: "link_to_migration_guide";
}
```

### Changelog par depot

Chaque depot maintient un changelog detaille :

```
CHANGELOG.md
============

## [2.1.3] - 2025-11-23
### Added
- Support pour la couche STRUCT dans SUCL-TIME

### Changed
- Format SIGT enrichi avec TG_DATE

### Fixed
- Correction du bug de conversion TG -> SUCL
```

## Benefices de cette gouvernance

Cette gouvernance garantit :

- **La coherence** : Tous les depots suivent les memes regles
- **La qualite** : Les revues croisees garantissent la qualite
- **La traçabilite** : Toutes les modifications sont documentees
- **La maintenance** : Les processus clairs facilitent la maintenance
- **La contribution** : Les contributeurs savent comment participer

Cette gouvernance transforme les depots d une collection independante en un systeme unifie et maintenable.
