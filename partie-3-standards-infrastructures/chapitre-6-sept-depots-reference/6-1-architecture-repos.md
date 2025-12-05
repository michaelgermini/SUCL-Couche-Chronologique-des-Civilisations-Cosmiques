# 6.1 Architecture des sept depots de reference

Les sept depots GitHub structurent l ecosysteme SUCL. Chaque depot possede une responsabilite precise et suit une arborescence standardisee pour faciliter la navigation et la contribution.

## Principe d organisation

Chaque depot suit la meme arborescence minimale :
- `README.md` : Presentation generale et navigation
- `docs/` : Documentation technique complete
- `iso/` : Normes ISO officielles
- `examples/` : Cas d usage et exemples pratiques
- `LICENSE` : Licence d utilisation (generalement MIT)

Cette uniformite permet aux contributeurs de savoir immediatement ou ranger un nouveau fichier.

## Depot 1 : galactic-time-standard-TG

**Role** : Definir le Temps Galactique (TG) et toutes ses unites derivees.

**Contenu principal** :
- Definition du TG, EZG (Epoque Zero Galactique), RKG (Referentiel Cinematique Galactique)
- RC (Resonances Cosmiques), TMC (Temps Multi-Couches)
- Les 18 Piliers du Temps Galactique
- ISO-TG-HEL/2026 (Nouvel An Galactique)
- ISO-TG-EZG/2026, ISO-TG-RKG/2026, ISO-TG-RC/2026, ISO-TG-TMC/2026

**Arborescence** :
```
galactic-time-standard-TG/
├── README.md
├── LICENSE
├── docs/
│   ├── TG-definition.md
│   ├── EZG-epoque-zero.md
│   ├── HEL-unite.md
│   ├── COS-unite.md
│   ├── 18-piliers-du-TG.md
│   ├── resonance-cosmique-RC.md
│   ├── RKG-referentiel-cinematique.md
│   └── glossaire-TG.md
├── iso/
│   ├── ISO-TG-HEL-2026.md
│   ├── ISO-TG-EZG-2026.md
│   ├── ISO-TG-RKG-2026.md
│   └── ISO-TG-TMC-2026.md
└── examples/
    ├── tg-date-examples.md
    └── conversion-tg-terrestre.md
```

## Depot 2 : SUCL-standard

**Role** : Encoder la couche temporelle universelle SUCL.

**Contenu principal** :
- SUCL v2.0 (definition complete)
- Interface TG <> SUCL
- Interface SUCL <> MULS
- Structure des layers (Local, Solar, Galactic, Structural)
- Exemples d encodage

**Arborescence** :
```
SUCL-standard/
├── README.md
├── LICENSE
├── docs/
│   ├── SUCL-definition.md
│   ├── SUCL-layers.md
│   ├── SUCL-v2.0.md
│   ├── SUCL-TG-interface.md
│   ├── SUCL-MULS-interface.md
│   └── glossaire-SUCL.md
├── iso/
│   ├── ISO-SUCL-02-2026.md
│   └── ISO-SUCL-MULS-compat-2026.md
└── examples/
    ├── sucl-encoding-exemple.md
    ├── sucl-timeline-exemple.md
    └── sucl-interstellar-use.md
```

## Depot 3 : MULS

**Role** : Langage structurel des univers avec integration cosmique.

**Contenu principal** :
- RFC-0001 (fondations structurelles)
- RFC-0002 (extension cosmique avec TG, SUCL, RKG)
- Morphs, liens, topologies
- Signatures SIG et SIGT
- Compatibilites TG, SUCL, NNL

**Arborescence** :
```
MULS/
├── README.md
├── LICENSE
├── docs/
│   ├── RFC-0001.md
│   ├── RFC-0002-cosmique.md
│   ├── morphs.md
│   ├── structure-liens.md
│   ├── topologies-univers.md
│   └── signatures-univers.md
├── compat/
│   ├── muls-tg-compat.md
│   ├── muls-sucl-compat.md
│   └── muls-rkg-module.md
└── iso/
    ├── ISO-MULS-SIG-2026.md
    ├── ISO-MULS-TOPO-2026.md
    └── ISO-MULS-SUCL-2026.md
```

## Depot 4 : NNL-millennium-archive-standard

**Role** : Formats d archivage longue duree (10^4 a 10^6 ans).

**Contenu principal** :
- Format NNL-G02
- Compatibilite TG et SUCL
- Modeles pour geode enfouie
- Normes de perennite
- Securite temporelle

**Arborescence** :
```
NNL-millennium-archive-standard/
├── README.md
├── LICENSE
├── docs/
│   ├── NNL-G02-definition.md
│   ├── normes-millenaires.md
│   ├── archives-souterraines.md
│   ├── archivage-cosmique-TG.md
│   └── glossaire-NNL.md
├── iso/
│   ├── ISO-NNL-G02-2026.md
│   ├── ISO-NNL-TG-2026.md
│   └── ISO-NNL-SUPPORT-2026.md
└── formats/
    ├── nnl-basic.md
    ├── nnl-tg-g02.md
    └── nnl-schema-xml.md
```

## Depot 5 : GPT-LIMBS-standard

**Role** : Interfaces IA/corps avec synchronisation SUCL.

**Contenu principal** :
- Classes CF-1 a CF-6
- Format LDS (Limb Data Structure)
- Securite SBO
- GLC Protocol
- Integration SUCL dans les membres artificiels

**Arborescence** :
```
GPT-LIMBS-standard/
├── README.md
├── LICENSE
├── docs/
│   ├── introduction-gpt-limbs.md
│   ├── CF-classes.md
│   ├── LDS-format.md
│   ├── GLC-protocol.md
│   ├── limbs-cosmologiques.md
│   ├── sbo-security.md
│   └── exemples-limbs.md
└── iso/
    ├── ISO-GPT-LIMBS-2026.md
    ├── ISO-LDS-2026.md
    └── ISO-GLC-2026.md
```

## Depot 6 : Geode-Spatial

**Role** : Support materiel longue duree pour archives SUCL.

**Contenu principal** :
- Concept de geode spatiale
- Structure interne et perennite
- Compatibilite NNL
- Interface SUCL embarquee
- Normes de stockage millenaire

**Arborescence** :
```
Geode-Spatial/
├── README.md
├── LICENSE
├── docs/
│   ├── geode-concept.md
│   ├── structure-interne.md
│   ├── geode-nnl-compat.md
│   ├── geode-sucl-interface.md
│   └── perennite-structurelle.md
└── iso/
    ├── ISO-GEODE-CORE-2026.md
    ├── ISO-GEODE-SUCL-2026.md
    └── ISO-GEODE-NNL-2026.md
```

## Depot 7 : Cosmic-Civilization-Framework

**Role** : Volets pedagogiques et diffusion culturelle.

**Contenu principal** :
- Livres complets (TG, MULS, NNL, civilisation cosmique)
- Posters educatifs
- Discours et manifestes
- Programmes pedagogiques
- Index des normes

**Arborescence** :
```
Cosmic-Civilization-Framework/
├── README.md
├── books/
│   ├── TG-livre.md
│   ├── MULS-livre.md
│   ├── NNL-livre.md
│   └── civilisation-cosmique.md
├── posters/
│   ├── nouvel-an-galactique.md
│   ├── geode-spatial.md
│   ├── tg-18-piliers.md
│   └── limbs-schema.md
├── speeches/
│   ├── ONU-annonce-tempo.md
│   ├── ESA-TG-annonce.md
│   └── discours-cosmique.md
└── iso/
    └── index-normes-cosmique.md
```

## Flux entre depots

Les depots ne sont pas independants. Ils echangent des fichiers et des references :

- **TG -> SUCL** : Les valeurs TG alimentent la couche Galactic de SUCL
- **SUCL -> MULS** : Les timelines SUCL sont integrees dans les signatures SIGT
- **MULS -> NNL** : Les univers MULS sont archives via NNL-G02
- **NNL -> Geode** : Les archives NNL sont stockees dans des geodes spatiales
- **GPT-LIMBS -> Tous** : Les membres IA synchronisent avec SUCL
- **Cosmic Framework -> Tous** : Vulgarise chaque norme pour le grand public

Cette architecture modulaire permet une evolution independante de chaque composant tout en garantissant la coherence globale.
