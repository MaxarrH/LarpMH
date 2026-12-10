# LarpMH

**LarpMH** est une branche de [LarpCity](https://github.com/larpcity/larp) **v1.3.0** optimisée pour la **fluidité** : moins de gels, moins de micro-saccades, et une caméra régulière (visée, rotations, vue arrière en véhicule). Elle a été développée et mesurée sur une **RTX 5080 (16 Go), un i7-14700K et 32 Go de RAM, en 1440p**.

- Branche : **`larpmh/v1.3.0`** (base : tag `v1.3.0`, `f2d29fe`).
- Licence : **GPL-3.0**, comme LarpCity. LarpMH n'est **pas** un projet officiel de LarpCity.
- **Aucun exe n'est publié ici**, seulement le code source. Pour l'utiliser, il faut compiler `larp.exe` (voir plus bas) et l'installer dans un dossier LarpCity v1.3.0 officiel (zip `larp-v1.3.0-windows-FULL.zip`).

## Ce qui change (NVIDIA Windows)

Toutes les nouveautés sont **désactivées par défaut**, sauf les sondes et les deux correctifs sans réglage (signalés comme tels). Chacune s'active par une variable `LARP_…` dans `bin\launch.ps1`.

| Problème mesuré | Correctif | Variable |
|---|---|---|
| Une draw dont le pipeline est en construction fige l'image (330 à 510 ms) | Fenêtre de saut bornée : l'objet manque quelques images au lieu de figer l'écran | `LARP_PIPELINE_SKIP_MS=3000` (+ `LARP_PIPELINE_WAIT_MS=3`) |
| Mémoire d'upload : des tas de 128 Mio créés et détruits en rafale (20 à 658 ms) | Réserve de tas préchauffée, rechargée en arrière-plan | `LARP_UPLOAD_HEAP_SPARES=8` |
| **Visée** (#3919) : recherche quadratique de textures (25 à 74 ms) | Table d'adresses | aucune (toujours actif) |
| **Visée** (#3919) : une copie *committed* par buffer à la première utilisation, environ 1 ms chacune, des centaines par image | Copies découpées dans des tas créés à zéro, jamais réutilisés, préparés en arrière-plan | `LARP_ZEROED_COPIES=1` |
| **Visée** : les journaux de changements débordent, et la passe repart sur 80 000 slots (94 à 626 ms) | Journaux de 2^18 entrées | aucune (toujours actif) |
| **Caméra** : en retournant la caméra, le streaming (20 workers) partage les cœurs des threads de rendu, et chaque appel est traduit 2 fois plus lentement | Workers de streaming liés aux E-cores | `LARP_STORAGE_CORES=other` |
| Caméra : hypothèse d'images générées qui mélangent deux vues lors d'une coupure (vue arrière) | Remise à zéro de la génération quand la caméra tourne de plus de 60° ou que le champ de vision change de plus de 25 %. **Mesuré : sans effet**, le jeu marque déjà ces coupures lui-même (23 sur 23) ; laissé désactivé | `LARP_FG_CUT_RESET` |
| Diagnostic | Sondes dans `play.log` : trous ≥ 100 ms, streaming lent, mips lentes, verrous ≥ 50 ms, passes de tas ≥ 40 ms | aucune |
| Cadence (venant de la ligne AMD) | `LARP_EVEN_PACING=1` est rétroporté, mais **sans effet** sur nos micro-saccades (le GPU est le plafond) | `LARP_EVEN_PACING` |

**Réglages conseillés en plus** (sur RTX 50) :
- **génération d'images par NVIDIA Streamline** (`LARP_FG_BACKEND=streamline`, #3757) : avec le chemin par défaut, Reflex ne fait jamais patienter le jeu et la 3x saccade. Les DLL Streamline (`sl.interposer.dll`, `sl.common.dll`, `sl.dlss_g.dll`, `sl.reflex.dll`, `sl.pcl.dll`) **ne sont pas fournies** : leur licence l'interdit. Voir `docs/setup-and-quickstart.md`, section 6 ;
- **limite 30** (`frame_rate = 30`) avec la génération 3x ;
- DLSS Quality ;
- ombres et volumétrie allégées dans `[untested]` de `settings.ini`. **Vérifier d'abord la valeur d'origine du jeu dans `play.log`** (`the title's …`), sinon on risque de monter la qualité au lieu de la baisser.

## Résultats mesurés (RTX 5080, 1440p, DLSS Quality, FG 3x, limite 30)

Fenêtres de 5 s de `play.log`. Les scènes ne sont pas contrôlées : ce sont des ordres de grandeur.

| Étape | Fenêtres à 30 fps | P99 | Variation P95 | Images > 100 ms en jeu |
|---|---|---|---|---|
| v1.3.0 officielle, FG 2x, limite 40 | 13 % à la limite | 46,3 ms | 16,1 ms | 2 |
| + profil stabilité (limite 30, 3x, allègements) | 97-100 % | 34,0 ms | 1,0-1,2 ms | 0 hors visée ; visée 100-690 ms |
| + correctifs de visée | 100 % | 35,0 ms | 2,45 ms | **0** (visée comprise) |
| + streaming sur E-cores (vue arrière en véhicule) | 100 % | 34,5 ms | 1,85 ms | fenêtres avec une image > 45 ms : 34 % → **17 %** |

## Compiler

Il faut Rust (la version est imposée par `rust-toolchain.toml`) et Visual Studio Build Tools (C++ et SDK Windows).

```powershell
git clone -b larpmh/v1.3.0 https://github.com/MaxarrH/LarpMH
cd LarpMH
$env:LARP_BUILD = 'v1.3.0-mh'
cargo build --release -p larp
```

Copie ensuite `target\release\larp.exe` dans `Larp\bin\` d'un dossier LarpCity v1.3.0 officiel, en gardant l'original, puis ajoute les variables voulues dans `bin\launch.ps1`.

## Détails
- `docs/CHANGELOG.md` : chaque étape, avec ce qui a été mesuré.
- `docs/BENCHMARK_AFTER.md`, `docs/COMPATIBILITY.md` et `docs/OPTIMIZATION_AUDIT.md`.

Crédits : l'équipe et les contributeurs de LarpCity. Les analyses publiées sur #3919 par ses rapporteurs ont guidé les correctifs de visée. `LARP_EVEN_PACING` vient de Zelbrad/VIda-LARP, par la ligne AMD de LarpCity.
