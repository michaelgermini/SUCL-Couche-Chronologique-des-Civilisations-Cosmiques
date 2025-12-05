# 3.1 Les quatre couches SUCL

SUCL 2.0 utilise quatre zones temporelles primaires, chacune alimentee par des sources specifiques et possedant des responsabilites operationnelles distinctes.

## Local Layer - La couche humaine

**Sources de donnees** :
- Calendriers humains (gregorien, revolutionnaire, liturgique, etc.)
- Horloges atomiques locales (serveurs NTP certifies)
- Timestamps des systemes informatiques

**Responsabilite** : Fournir la narration quotidienne, l echelle de temps la plus proche de l experience humaine immediate.

**Synchronisation** : Via serveurs NTP (Network Time Protocol) certifies ou horloges atomiques de proximite.

**Format** : "YYYY-MM-DD HH:MM:SS" (ISO 8601 etendu)

**Usage** : Evenements quotidiens, logs systemes, activites humaines, rendez-vous, archives immediates.

**Exemple** :
```
SUCL-TIME {
  LOCAL: "2025-11-23 14:30:00";
}
```

## Solar Layer - La couche solaire

**Sources de donnees** :
- Cycles solaires (taches solaires, inclinaison, eruptions)
- Observatoires solaires (publications sous forme Cycle-S.xx)
- Metriques HAC (Horloge Atomique Cosmique)

**Responsabilite** : Permettre de correler SUCL avec les metriques HAC et RKG, creant un pont entre dynamique solaire et galactique.

**Format** : "Cycle-S.XX" ou "Cycle-S.XX Phase-Y"

**Synchronisation** : Via observatoires solaires qui publient des paquets `Cycle-S.xx` integrables directement dans SUCL.

**Usage** : Correlations climatiques, cycles biologiques, evenements solaires, activites dependantes de l activite solaire.

**Exemple** :
```
SUCL-TIME {
  LOCAL: "2025-11-23 14:30:00";
  SOLAR: "Cycle-S.91";
}
```

## Galactic Layer - La couche galactique

**Sources de donnees** :
- Valeurs TG (Temps Galactique)
- Helion Unit (HEL)
- COS (Cycle d Orbite Solaire)
- EZG (Epoque Zero Galactique)

**Responsabilite** : Fournir le contexte cosmique absolu, independant de toute planete ou civilisation.

**Format** : "HEL.xxxx" ou "COSxxx" ou reference EZG

**Synchronisation** : Via calculs astronomiques precis de la position du Soleil dans la Voie Lactee.

**Usage** : Archives millenaires, simulations cosmologiques, datation universelle, navigation interstellaire.

**Exemple** :
```
SUCL-TIME {
  LOCAL: "2025-11-23 14:30:00";
  SOLAR: "Cycle-S.91";
  GALACTIC: "HEL8.8021";
}
```

## Structural Layer - La couche structurelle

**Sources de donnees** :
- Signatures MULS (SIG ou SIGT)
- Coordonnees topologiques (T-STRUCT)
- Morphs et liens structurels

**Responsabilite** : Coupler topologie et temps, garantissant que chaque evenement possede une adresse spatiale et temporelle stable.

**Format** : "T-STRUCT(XX)" ou reference a une signature MULS complete

**Synchronisation** : Via les outils MULS qui generent les signatures structurelles.

**Usage** : Univers MULS horodates, simulations structurelles, cartographie cosmique, archives topologiques.

**Exemple complet** :
```
SUCL-TIME {
  LOCAL: "2025-11-23 14:30:00";
  SOLAR: "Cycle-S.91";
  GALACTIC: "HEL8.8021";
  STRUCT: "T-STRUCT(04)";
}
```

## Integration des quatre couches

Ensemble, ces quatre couches garantissent que chaque evenement possede une adresse temporelle complete, depuis l intime (Local) jusqu au cosmique (Galactic), en passant par le solaire (Solar) et le structurel (Structural).

Cette redondance assure :
- La perennite des donnees sur 10^4 a 10^6 ans
- La compatibilite entre systemes differents
- La possibilite de reconversion entre echelles
- La resilience face a la perte d une couche

## Responsabilites metiers

Chaque couche correspond a un role operationnel :

- **Operateur** : Veille sur la couche Local
- **Astronome** : Veille sur la couche Solar
- **Cosmologue** : Veille sur la couche Galactic
- **Architecte MULS** : Veille sur la couche Structural

Cette repartition des responsabilites facilite la gouvernance des projets SUCL et garantit la qualite des donnees a chaque niveau.
