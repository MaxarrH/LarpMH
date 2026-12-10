# Changelog — LarpMH (branches d'optimisation RTX 5080)

> Les hashes de commit cités ci-dessous sont ceux de la branche de travail locale. Sur LarpMH (`larpmh/v1.3.0`), les mêmes commits portent les mêmes titres. Un mod menu local, qui n'est pas publié, a été retiré de cette branche.

## 2026-12-10 — v1.3.0-mh.2 : menu F10 « Image IA »
- Choix du **modèle d'IA de DLSS** (M, K, L ou J), **à chaud** : DLSS est recréé à l'image suivante, et le choix est gardé pour le prochain démarrage (`LARP_DLSS_PRESET`).
- **Profils d'image** : Net (Ultra Qualité, netteté 0,4), Équilibré (Qualité, 0,2), Performance (Équilibré, 0,3).
- Présent dans le **panneau classique** (première page, sous la netteté) et dans le **nouveau look** (onglet « Image IA »). Textes dans les 11 langues.
- Mesuré sur la configuration de test avec le modèle L : 30 fps tenus 100 % du temps, P99 de 34,4 ms, variation de 1,8 ms, aucune image > 100 ms en jeu ; la charge GPU est la même qu'avec M.

## 2026-12-10 — Caméra : streaming sur les E-cores, et coupures de caméra
- **`LARP_STORAGE_CORES=other`** : workers de streaming liés aux cœurs que le jeu n'utilise pas. Sur une capture Tracy, chaque draw était traduite 2 fois plus lentement pendant les rafales de streaming d'un retournement de caméra. Mesuré : fenêtres avec une image > 45 ms, de 34 % à 17 % ; aucune texture tardive.
- **`LARP_FG_CUT_RESET`** : remise à zéro de la génération d'images aux coupures de caméra. **Mesuré : sans effet**, le jeu marquait déjà les 23 coupures de la session (`marked_by_title=23`). Laissé désactivé.
- Restent, autour des retournements : quelques images de 50 à 80 ms (travail CPU du jeu et de la traduction), moins fréquentes qu'avant.

## 2026-12-10 — Visée (#3919) : cause 2 corrigée
- **`3809d0a`** : sonde de la passe `heap_buffers`. Elle a chiffré la cause : **un buffer *committed* par copie hôte**, créé à la première utilisation (environ 1 ms chacun, des centaines par passage), plus des passages sur tout le tas quand les journaux débordaient.
- **`764542a`** : les journaux de changements et de libérations passent à 2^18 entrées.
- **`820a733`** : avec `LARP_ZEROED_COPIES=1` (opt-in, activé dans notre lanceur), les copies hôtes sont découpées dans des tas créés à zéro et jamais réutilisés, préparés en arrière-plan.
- **Mesuré (test 26, ≈ 3 min avec de la visée)** :
  - passages lents en jeu : de 29 à 1 ;
  - images > 100 ms : 0 ;
  - P99 : 35 ms, variation 2,45 ms ;
  - VRAM : environ +0,6 à +0,9 Go.
  - Une longue session reste à faire.

## 2026-12-10 — Visée : réserve de tas d'upload rechargée en arrière-plan
- **`366550f`** : les sondes ont montré la réserve de tas d'upload épuisée par la rafale de la visée, puis trois tas de 128 Mio créés sur le thread des mips (113 à 658 ms chacun, une image de 690 ms). Un thread en arrière-plan recrée maintenant les tas dès que la moitié de la réserve est partie.
- Lanceur : `LARP_UPLOAD_HEAP_SPARES` passe de 4 à 8.
- Génération d'images par Streamline (`LARP_FG_BACKEND=streamline`, #3757) : Reflex dort de nouveau (jusqu'à 17,9 ms), et la caméra est fluide d'après l'utilisateur.

## 2026-12-10 — Saccades à la visée (#3919) : première cause corrigée
- **`c8afbdd`** : `mips_send` trouve maintenant ses textures via une table d'adresses, au lieu de parcourir la liste pour chaque opération.
  - Viser déclenche une rafale de milliers de textures en une image. Le parcours, quadratique, coûtait 25 à 74 ms sur le thread de soumission selon les rapports de #3919.
  - Cache NONE ; `larp-gpu` : 456 tests réussis.
- **`7456b4c`** : sonde des verrous des texture events (attente ou tenue ≥ 50 ms).
- **`LARP_EVEN_PACING`** : testé sans effet (test 21) et coupé dans le lanceur. Nos micro-lags venaient du GPU en retard, pas de départs d'images trop tôt.
- **Reste ouvert** : `draw::State::heap_buffers`, avec des buffers « committed » créés à la première utilisation (40 à 138 ms pendant une visée selon #3919).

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

Cache : v1.2.4 modifie `larp-shader` et `pipeline/blobs.rs` → retraduction et reconstruction des pipelines au premier lancement. Nos commits : Cache NONE.

Tests : `cargo test --workspace --release` → 987 réussis, 0 échec, 49 ignorés.
