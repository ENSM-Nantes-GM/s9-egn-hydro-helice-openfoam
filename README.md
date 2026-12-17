# TD Hélice marine — OpenFOAM (ENSM EGN-S9)

Droits : ENSM, publié avec l'accord de l'École.

Licences : code Apache 2.0 ([LICENSE](LICENSE)), documentation CC BY 4.0 ([LICENSE-docs](LICENSE-docs)) ; les composants tiers gardent leur propre licence (OpenFOAM lui-même n'est pas redistribué).

TD CFD d'hélice marine en eau libre, **dernier TD du module EGN-S9 — Performances du navire** (partie CFD, PerfNav).
Objectifs du TD :

- Calculer la **portance et la traînée d'une pale d'hélice marine** (script OpenFOAM).
- Comparer les résultats selon le **modèle de turbulence** (tutoriel OpenFOAM).

Les deux objectifs sont traités sur un **même cas** : l'hélice en eau libre (tutoriel officiel
OpenFOAM `incompressible/pimpleFoam/RAS/propeller`), déclinée en 3 fermetures de turbulence.

Historique : TD créé pour le module FON-S7 en 2026, remplacé dans ce module par le TD Profil portant.

À venir : passage à l'hélice PPTC VP1304, avec ses essais d'eau libre (données SVA Potsdam, à télécharger sur leur site :
https://www.sva-potsdam.de/en/potsdam-propeller-test-case-pptc/).

## Structure

```
Helice/
├── case_kEpsilon/    — fermeture RAS k-epsilon (référence, config native du tutoriel)
├── case_kOmegaSST/   — fermeture RAS k-omega SST
├── case_laminar/     — sans modèle de turbulence (simulationType laminar)
├── scripts/          — post-traitement Python (comparaison KT/KQ/eta0 entre modèles)
└── docs/             — supports pédagogiques (point d'entrée : Helice/docs/00_INDEX.md)
```

## Démarrage rapide

```bash
source /usr/lib/openfoam/openfoam2412/etc/bashrc   # environnement OpenFOAM 2412
cd Helice
bash 02_run.sh          # maille + calcule les 3 cas (long : snappyHexMesh + parallèle)
bash 03_postprocess.sh  # compare KT, KQ, eta0 entre les 3 modèles
bash 04_clean.sh        # nettoyage
```

**Avant tout calcul long, vérifier la place libre sur le disque de l'ordinateur hôte (Windows)**, pas avec `df /` dans
WSL : le disque de la distribution affiche des centaines de Go libres même quand celui de l'hôte est plein. Ne pas lancer
sous 15 Go libres sur l'hôte ; prudence sous 40 Go.

Chaque cas est autonome (mesh + solve), self-contained comme le tutoriel officiel dont il dérive.
