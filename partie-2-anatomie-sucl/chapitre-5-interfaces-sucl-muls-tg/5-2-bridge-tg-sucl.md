# 5.2 Bridge TG <> SUCL - Conversion et synchronisation

Le bridge TG <> SUCL est l interface officielle permettant la conversion bidirectionnelle entre Temps Galactique (TG) et SUCL. Cette section detaille les hooks, les fonctions de conversion et les processus de synchronisation.

## Hooks obligatoires dans RFC-0002

RFC-0002 impose que chaque univers MULS contienne un bloc TIME avec trois hooks minimaux :

```
TIME {
  LOCAL: "2025-11-23 14:30:00";
  TG: "HEL8.8021";
  SUCL: "Layer-02";
}
```

**Hooks obligatoires** :
- `TIME.LOCAL` : Date locale pour reference humaine
- `TIME.TG` : Valeur TG (format HEL ou COS)
- `TIME.SUCL` : Couche SUCL active

## Extensions SUCL v2.0

SUCL v2.0 ajoute deux hooks supplementaires :

```
TIME {
  LOCAL: "2025-11-23 14:30:00";
  TG: "HEL8.8021";
  SUCL: "Layer-02";
  STRUCT: "T-STRUCT(04)";
  SOLAR: "Cycle-S.91";
}
```

**Hooks supplementaires** :
- `TIME.STRUCT` : Reference topologique MULS
- `TIME.SOLAR` : Cycle solaire actif

Ces extensions permettent une integration complete entre TG, SUCL et MULS.

## Fonctions de conversion officielles

### Conversion TG -> SUCL

```
SUCL_FROM_TG(tg_value, local_date) -> sucl_time
```

**Parametres** :
- `tg_value` : Valeur TG (format HEL ou COS)
- `local_date` : Date locale optionnelle pour enrichir la couche LOCAL

**Retour** : Bloc SUCL-TIME complet

**Exemple** :
```
tg_value = "HEL8.8021"
local_date = "2025-11-23 14:30:00"
result = SUCL_FROM_TG(tg_value, local_date)
// Retourne :
// SUCL-TIME {
//   LOCAL: "2025-11-23 14:30:00";
//   GALACTIC: "HEL8.8021";
//   SOLAR: "Cycle-S.91";
//   STRUCT: "T-STRUCT(01)";
// }
```

### Conversion SUCL -> TG

```
TG_FROM_SUCL(sucl_time) -> tg_value
```

**Parametres** :
- `sucl_time` : Bloc SUCL-TIME complet

**Retour** : Valeur TG (format HEL)

**Exemple** :
```
sucl_time = SUCL-TIME {
  LOCAL: "2025-11-23 14:30:00";
  GALACTIC: "HEL8.8021";
  SOLAR: "Cycle-S.91";
  STRUCT: "T-STRUCT(01)";
}
result = TG_FROM_SUCL(sucl_time)
// Retourne : "HEL8.8021"
```

### Conversion bidirectionnelle avec validation

```
CONVERT_TG_SUCL(value, direction) -> result
```

**Parametres** :
- `value` : Valeur TG ou bloc SUCL-TIME
- `direction` : "TG_TO_SUCL" ou "SUCL_TO_TG"

**Retour** : Resultat converti avec validation

Cette fonction inclut une validation automatique pour garantir la coherence.

## Synchronisation automatique

Le bridge TG <> SUCL peut etre configure pour synchroniser automatiquement :

### Mode synchronisation continue

Dans ce mode, toute modification de TG declenche automatiquement une mise a jour de SUCL :

```
SYNC_MODE = "CONTINUOUS"
ON_TG_UPDATE(tg_value) {
  sucl_time = SUCL_FROM_TG(tg_value, GET_LOCAL_DATE())
  UPDATE_SUCL(sucl_time)
}
```

### Mode synchronisation periodique

Dans ce mode, la synchronisation se fait a intervalles reguliers :

```
SYNC_MODE = "PERIODIC"
SYNC_INTERVAL = "1 hour"
SCHEDULE_SYNC() {
  tg_value = GET_CURRENT_TG()
  sucl_time = SUCL_FROM_TG(tg_value, GET_LOCAL_DATE())
  UPDATE_SUCL(sucl_time)
}
```

### Mode synchronisation manuelle

Dans ce mode, la synchronisation doit etre declenchee explicitement :

```
SYNC_MODE = "MANUAL"
SYNC_TG_SUCL() {
  tg_value = GET_CURRENT_TG()
  sucl_time = SUCL_FROM_TG(tg_value, GET_LOCAL_DATE())
  UPDATE_SUCL(sucl_time)
}
```

## Gestion des derives

Le bridge detecte et corrige automatiquement les derives temporelles :

```
CHECK_DRIFT(tg_value, sucl_time) -> drift_detected
IF drift_detected > MAX_DRIFT {
  CORRECT_DRIFT(tg_value, sucl_time)
  LOG_CORRECTION(tg_value, sucl_time, drift_detected)
}
```

**Parametres** :
- `MAX_DRIFT` : Derive maximale acceptable (definie par HAC)
- `LOG_CORRECTION` : Enregistre les corrections pour audit

## Integration dans les outils

Le bridge TG <> SUCL est integre dans :

- **Bibliotheques Python** : Module `tg-sucl-bridge`
- **APIs REST** : Endpoints `/convert/tg-to-sucl` et `/convert/sucl-to-tg`
- **Outils CLI** : Commandes `tg-to-sucl` et `sucl-to-tg`
- **Plugins GitHub Actions** : Validation automatique des conversions
- **Interfaces graphiques** : Widgets de conversion interactifs

## Exemples d usage

### Exemple 1 : Conversion simple

```
tg = "HEL8.8021"
sucl = SUCL_FROM_TG(tg, "2025-11-23 14:30:00")
PRINT(sucl)
```

### Exemple 2 : Synchronisation automatique

```
CONFIGURE_SYNC(mode="CONTINUOUS")
START_SYNC()
// Les mises a jour TG declenchent automatiquement les mises a jour SUCL
```

### Exemple 3 : Validation de coherence

```
sucl_time = GET_SUCL_TIME()
tg_value = TG_FROM_SUCL(sucl_time)
current_tg = GET_CURRENT_TG()
IF ABS(tg_value - current_tg) > MAX_DRIFT {
  ALERT("Derive detectee !")
}
```

Ce bridge garantit que TG et SUCL restent toujours synchronises et coherents.
