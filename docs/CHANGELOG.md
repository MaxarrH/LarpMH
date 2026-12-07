# Changelog — branche `perf/v1.2.4` (optimisation RTX 5080, locale)

Base : tag `v1.2.4` (`00af3db`), conservé sous `baseline/v1.2.4`. L'historique de travail sur v1.2.3 est dans les branches `perf/rtx5080-v1.2.3`, `exp/upstream-backports` et `exp/mod-menu`.

## 2026-12-07 — Passage sur v1.2.4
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
