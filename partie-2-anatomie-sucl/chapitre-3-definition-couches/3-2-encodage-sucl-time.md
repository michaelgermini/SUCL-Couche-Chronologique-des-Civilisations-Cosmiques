# 3.2 Encodage SUCL-TIME - Syntaxe et validation

Le bloc SUCL-TIME est la structure fondamentale pour encoder un evenement dans les quatre couches temporelles. Cette section detaille la syntaxe, les variantes et les processus de validation.

## Bloc minimal obligatoire

Chaque evenement SUCL doit contenir au minimum :

```
SUCL-TIME {
  LOCAL: "2030-07-12 18:22:00";
  SOLAR: "Cycle-S.91";
  GALACTIC: "HEL9.1022";
  STRUCT: "T-STRUCT(04)";
}
```

**Champs obligatoires** :
- `LOCAL` : Date et heure locale (format ISO 8601)
- `SOLAR` : Cycle solaire actif
- `GALACTIC` : Valeur TG en HEL
- `STRUCT` : Reference topologique MULS

## Variantes et extensions

### Format etendu avec RKG et RC

Pour les evenements necessitant un contexte cosmique complet :

```
SUCL-TIME {
  LOCAL: "2030-07-12 18:22:00";
  SOLAR: "Cycle-S.91";
  GALACTIC: "HEL9.1022";
  STRUCT: "T-STRUCT(04)";
  RKG: {
    position: {r: 8.2, theta: 0.15, z: 0.02};
    oscillation_R: {amplitude: 0.1, phase: 0.3};
  };
  RC: {
    amplitude: 0.42;
    phase: "compression";
  };
}
```

### Format avec fragments mythiques

Pour integrer les fragments du Ciel Noir (notation TULC) :

```
SUCL-TIME {
  LOCAL: "2030-07-12 18:22:00";
  SOLAR: "Cycle-S.91";
  GALACTIC: "HEL9.1022";
  STRUCT: "T-STRUCT(04)";
  FRAGMENT: "N*";
  INTERFACE: "I->";
}
```

### Format avec reference archivistique

Pour les archives NNL-G02 :

```
SUCL-TIME {
  LOCAL: "2030-07-12 18:22:00";
  SOLAR: "Cycle-S.91";
  GALACTIC: "HEL9.1022";
  STRUCT: "T-STRUCT(04)";
  ARCHIVAL: "NNL-G02-REF-12345";
}
```

## Syntaxe formelle (BNF)

La grammaire formelle de SUCL-TIME :

```
<sucl-time> ::= "SUCL-TIME" "{" <fields> "}"
<fields> ::= <field> ("," <field>)*
<field> ::= <local> | <solar> | <galactic> | <struct> | <optional>
<local> ::= "LOCAL:" <string>
<solar> ::= "SOLAR:" <cycle-string>
<galactic> ::= "GALACTIC:" <hel-string>
<struct> ::= "STRUCT:" <struct-string>
<optional> ::= <rkg> | <rc> | <fragment> | <archival>
```

Cette BNF permet la creation de validateurs automatiques.

## Processus de validation

### Validation de format

Les validateurs SUCL verifient :

1. **Presence des champs obligatoires** : LOCAL, SOLAR, GALACTIC, STRUCT doivent etre presents
2. **Format des valeurs** :
   - LOCAL : Format ISO 8601 valide
   - SOLAR : Format "Cycle-S.XX" avec XX numerique
   - GALACTIC : Format "HELX.XXXX" avec valeurs numeriques valides
   - STRUCT : Format "T-STRUCT(XX)" avec XX numerique
3. **Coherence des valeurs** : Les valeurs doivent etre compatibles entre elles

### Validation de compatibilite

Les validateurs verifient aussi :

1. **Compatibilite TG** : La valeur GALACTIC doit correspondre a une valeur TG valide
2. **Compatibilite MULS** : La valeur STRUCT doit correspondre a une topologie MULS existante
3. **Compatibilite Solar** : Le cycle solaire doit etre coherent avec la date LOCAL

### Outils de validation

Plusieurs outils sont disponibles :

- **Validateur en ligne** : Interface web pour valider des blocs SUCL-TIME
- **Bibliotheque Python** : Module `sucl-validator` pour validation programmatique
- **Plugin GitHub Actions** : Validation automatique dans les depots GitHub
- **Script CLI** : Outil en ligne de commande pour validation batch

## Exemples d erreurs communes

### Erreur 1 : Champ manquant

```
SUCL-TIME {
  LOCAL: "2030-07-12 18:22:00";
  SOLAR: "Cycle-S.91";
  GALACTIC: "HEL9.1022";
  // STRUCT manquant !
}
```

**Solution** : Ajouter le champ STRUCT obligatoire.

### Erreur 2 : Format invalide

```
SUCL-TIME {
  LOCAL: "12/07/2030 18:22";  // Format incorrect
  SOLAR: "Cycle-S.91";
  GALACTIC: "HEL9.1022";
  STRUCT: "T-STRUCT(04)";
}
```

**Solution** : Utiliser le format ISO 8601 : "2030-07-12 18:22:00"

### Erreur 3 : Incoherence TG

```
SUCL-TIME {
  LOCAL: "2030-07-12 18:22:00";
  SOLAR: "Cycle-S.91";
  GALACTIC: "HEL999.9999";  // Valeur TG invalide
  STRUCT: "T-STRUCT(04)";
}
```

**Solution** : Verifier la valeur TG avec un calculateur officiel.

## Integration dans les outils

Les blocs SUCL-TIME peuvent etre integres dans :

- **Documents MML** : Via balise `#E` (exemple)
- **Fichiers MULS** : Dans les blocs TIME
- **Archives NNL-G02** : Comme reference temporelle
- **Bases de donnees** : Comme colonnes structurees
- **APIs REST** : Comme format JSON

Cette flexibilite garantit que SUCL-TIME peut etre utilise dans tous les contextes techniques.
