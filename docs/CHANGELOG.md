# Changelog — branches d'optimisation RTX 5080 (locales)

## 2026-12-10 — Cadence régulière (`LARP_EVEN_PACING`)
- Rétroportage de `fb0a3f0` (ligne AMD, venant de Zelbrad/VIda-LARP) : une image ne commence jamais plus tôt pour rattraper une image en retard. Opt-in avec `LARP_EVEN_PACING=1`.
- Adaptation : le conflit dans `frame::wait` est résolu, et `clock_interval()` est ajoutée comme sur la ligne AMD.
- Motif visé, mesuré au test 20 : une image de 47 à 64 ms suivie d'une image de 19 à 25 ms en scène chargée, à la limite de 30.
- Tests : build release à 0 avertissement ; `larp-gpu` 456 réussis, 0 échec.
- **Pas encore mesuré en jeu.**

## 2026-12-10 — Passage sur v1.3.0 (branche `perf/v1.3.0`)
- **Base** : tag `v1.3.0` (`f2d29fe`, dernière version stable), conservé sous `baseline/v1.3.0`.
- **Reportés** :
  - sondes de pics ;
  - fenêtre de saut des pipelines ;
  - sondes dstorage et mips ;
  - réserve et préchauffage des tas d'upload ;
  - mod menu F10, avec un conflit résolu dans `gameinput/mouse.rs` : on garde la nouvelle `set_capture` amont, à laquelle on ajoute les deux drapeaux du « pad prend la main ».
- **Abandonnés** :
  - **#1448**, déjà amont ;
  - nos **lectures overlapped**, remplacées par l'amont #3951 (un handle rouvert par worker, même cause racine : handle synchrone partagé) ;
  - **`LARP_HOST_FLOAT`**, amont #484 (opt-in) ;
  - **`LARP_LATE_MOST`**, sans gain mesuré.
- **Lanceur** (`Larp-v1.3.0-perf`) :
  - `LARP_TEXTURE_AT_CACHE` et `LARP_COPY_MEMO` sont désactivés (la doc amont : pas de gain constant sous Windows, non validé sous Windows natif) ;
  - `LARP_PRELOAD_THREADS=max` est retiré (le défaut, 12 threads plafonnés par la RAM, laisse de la marge au jeu en cours de partie).
- **Cache** : v1.3.0 change le format des clés, donc premier lancement FULL (environ 10 min 30 mesurées). Nos commits : Cache NONE.
- **Tests** : build release à 0 avertissement ; `larp-hle` 325 réussis ; `larp-gpu` (heaps, pipeline, mips, present) 118 réussis.

## Branche `perf/v1.2.4`

Base : tag `v1.2.4` (`00af3db`), conservé sous `baseline/v1.2.4`. L'historique de travail sur v1.2.3 est dans les branches `perf/rtx5080-v1.2.3`, `exp/upstream-backports` et `exp/mod-menu`.

### 2026-12-07 — Passage sur v1.2.4
v1.2.4 contient déjà 22 des 26 correctifs amont rétroportés sur v1.2.3 (dont #2007, #967, #1442, #1137). Reportés sans conflit :
- **#1448** perf(present) : raccourci `execute_own` et barrière de backbuffer redondante supprimée.
- **Sondes de pics** (`ed021df`, `9f2d598`, `e287351`) : chaque trou ≥ 100 ms entre presents, chaque requête de streaming ≥ 100 ms (avec temps par étape) et chaque atterrissage de mip ≥ 50 ms sont écrits dans `play.log`.
- **Fenêtre de saut des pipelines** (`b6623f6`, `LARP_PIPELINE_SKIP_MS`, opt-in) : une draw non durable dont le pipeline est en construction est sautée au budget de l'image pendant la fenêtre au lieu de figer l'image ; au-delà, attente complète (#335).
- **Lectures overlapped du streaming** (`b52d20c`, par défaut, `LARP_DSTORAGE_OVERLAPPED=0` pour revenir) : les archives du titre étaient lues en mode synchrone par un seul handle, donc sérialisées ; ×3,1 lectures/s mesuré sur `levels.rpf`.
- **Réserve de tas d'upload** (`912044b`, `824c260`, `LARP_UPLOAD_HEAP_SPARES`, opt-in) : garde N tas d'upload de 128 Mio vides et les crée au chargement ; supprimait 100 % des atterrissages de mips lents mesurés.
- **`LARP_LATE_MOST`** (`c1e1207`, opt-in, défaut 256) : listes en vol avant attente ; A/B 256 vs 512 sans gain.
- **Mod menu** (`2b66ede`) : pages Cheats / Véhicules dans F10, `LARP_FPS_CAP` (patch d'un ami de l'utilisateur, relu avant intégration).

Cache : v1.2.4 modifie `larp-shader` et `pipeline/blobs.rs` → retraduction et reconstruction des pipelines au premier lancement. Nos commits : Cache NONE.

Tests : `cargo test --workspace --release` → 987 réussis, 0 échec, 49 ignorés.
