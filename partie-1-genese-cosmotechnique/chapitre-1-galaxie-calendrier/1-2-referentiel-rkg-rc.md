# 1.2 Referentiel cinematique (RKG) et resonances (RC)

## Referentiel Cinematique Galactique (RKG)

Le RKG encode la description complete du mouvement reel du Systeme Solaire dans la Voie Lactee. Cette description va bien au-dela d une simple orbite circulaire.

### Contenu du RKG

Le RKG encode cinq composantes principales :

1. **Position du Soleil** : Localisation dans le bras d Orion, distance au centre galactique (~26 000 annees-lumiere)
2. **Vitesse orbitale** : ~220 km/s autour de Sagittarius A*
3. **Oscillation radiale** : Mouvement vers et depuis le centre galactique
4. **Oscillation verticale** : Mouvement au travers du plan galactique (disque mince)
5. **Densite galactique locale** : Variations de densite stellaire selon la position

### Format technique

```
RKG {
  position: {r, theta, z};
  vitesse: {vr, vtheta, vz};
  oscillation_R: {amplitude, periode};
  oscillation_Z: {amplitude, periode};
  densite: valeur_locale;
}
```

### Applications

- Modelisation cosmologique precise
- SUCL timelines avec contexte spatial
- Datation DCU (Datation Cosmique Universelle)
- Simulations MULS avec parametres reels

## Resonances Cosmiques (RC)

Les normes ISO TG-RC decrivent comment les variations de densite galactique modulent notre environnement. Ces resonances expliquent pourquoi certains cycles climatiques ou biologiques se synchronisent avec la galaxie.

### Sources de resonance

1. **Passages dans les bras spiraux** : Le Soleil traverse periodiquement les bras spiraux de la Voie Lactee, zones de densite stellaire accrue
2. **Zones de compression** : Regions ou la matiere interstellaire est comprimee
3. **Variations gravitationnelles globales** : Fluctuations du champ gravitationnel galactique
4. **Harmoniques galactiques** : Oscillations a long terme de la structure spirale

### Format SUCL

```
RC {
  cycle: numero_du_cycle;
  amplitude: valeur_0_a_1;
  densite: densite_locale;
  periode: duree_en_HEL;
}
```

### Impact sur SUCL

SUCL integre RKG et RC pour enrichir les metadonnees temporelles. Une timeline peut preciser : "evenement enregistre pendant RC amplitude 0,42, phase compression".

**Interpretation technique** : Les ingenieurs y voient une variable d analyse pour comprendre les correlations entre evenements terrestres et cycles galactiques.

**Interpretation narrative** : Les communautes rituelles y lisent un signal narratif (entree dans un "ciel blanc" ou "ciel noir"), creant un pont entre science et mythe.

### Exemple d encodage SUCL enrichi

```
SUCL-TIME {
  LOCAL: "2025-11-23 12:00";
  SOLAR: "Cycle-S.91";
  GALACTIC: "HEL8.8021";
  STRUCT: "T-STRUCT(01)";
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

Cette integration montre que SUCL n est pas seulement un calendrier, mais un systeme de contextualisation cosmique complet.
