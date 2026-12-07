# LARP v1.2.3 — Audit d'optimisation (RTX 5080 / i7-14700K / OLED 1440p 240 Hz)

- **Base auditée** : tag `v1.2.3` = `eb85fe3` (branche de travail `perf/rtx5080-v1.2.3`, tag de référence `baseline/v1.2.3`).
- **Date** : 2026-12-07.
- **Méthode** : lecture du code (trois audits ciblés : GPU/pacing, mémoire/VRAM, shaders/pipelines/threads), lecture des journaux réels de la machine, comparaison avec `origin/main` (79 commits après v1.2.3).
- **Convention** : **[V]** = vérifié dans le code ou sur disque ; **[M]** = mesuré par LARP sur cette machine ; **[H]** = hypothèse, non mesurée.

---

## 1. Machine cible [V]
RTX 5080 16 Go (driver 621.40, **ReBAR actif** : BAR1 = 16 Go, PCIe 5 x16) · iGPU UHD 770 activé · i7-14700K (8P+12E, 28 threads) · 2×16 Go DDR5-6000 · 990 EVO NVMe · MSI MAG 273Q X24 QD-OLED 2560×1440 @ 240 Hz · Windows 11 26300 (AtlasOS).

## 2. Architecture (résumé)
| Bloc | Où | Fonctionnement |
|---|---|---|
| D3D12 du titre | `crates/larp-gpu` | Émulé. Les fences du titre sont des atomiques CPU (`fence.rs:24-33`) avancés par le thread `larp-relay` quand un vol GPU atterrit. Le thread de rendu du titre attend en `Sleep(0)` [V]. |
| Soumission hôte | `host.rs` | 3 files (GRAPHICS, COMPUTE, COPY) en priorité normale (`host.rs:2163-2183`). Mode « late » par défaut : les soumissions deviennent des vols non attendus, max 256 listes en l'air (`host.rs:4240`) [V]. |
| Barrières | `barriers.rs:986-1008` | Barrières « enhanced » D3D12 obligatoires (`host.rs:2224-2297`) [V]. |
| Présentation | `host.rs:13063, 14249, 14322-14333` | FLIP_DISCARD, **2 buffers**, `ALLOW_TEARING` si dispo, **pas d'objet waitable, pas de `SetMaximumFrameLatency`** (défaut DXGI = 3) [V]. |
| Limiteur | `frame.rs:156-161` | Attente du « flip » du titre en `std::thread::sleep` **avant** le present ; `timeBeginPeriod(1)` (`larp-hle/src/runtime.rs:220`) [V]. |
| Reflex | `reflex.rs` | Actif par défaut, sleep avant le tick du jeu, `minimum_interval_us = 0` (`reflex.rs:210`) [V]. |
| Frame generation | `dlssfg.rs` | Backend `ngx` par défaut : présentateur + thread de pacing propres à LARP (`dlssfg.rs:2328`). Streamline en opt-in [V]. |
| Mémoire titre | `shadow.rs` | Copie système de chaque buffer ; copie VRAM pour ≥ 1 Mio ; suivi des écritures par `GetWriteWatch` 64 Kio ; « fenêtres » 4 Mio en **GPU_UPLOAD** (ReBAR) jusqu'à 4 Go (`shadow.rs:342`, `host.rs:14818-14892`) [V]. |
| Budget VRAM | `cardmem.rs:119,155` | `QueryVideoMemoryInfo` interrogé chaque image ; cible = budget − 1/16. **Aucune priorité de résidence, aucun `MakeResident/Evict`, aucune notification de budget** en v1.2.3 [V]. |
| Streaming | `dstorage.rs`, `mips.rs`, `texevents.rs` | DirectStorage émulé sur CPU (lecture bufferisée synchrone, 12 workers). Un seul thread `larp-textures` ; le reste est lu + détuilé **sur le thread qui soumet** (`texevents.rs:3642`) [V]. |
| Pipelines | `pipeline/make.rs`, `blobs.rs` | Workers `larp-pipelines-N` (¾ des threads, plafonnés par la RAM → 12 ici). Une draw dont le PSO n'est pas prêt **attend sans limite** quand le watchdog du titre est connu (`make.rs:631,720`), sinon budget 500 ms/frame [V]. |
| Cache PSO | `blobs.rs` | Un fichier par PSO (`GetCachedBlob`), dossier scopé adaptateur + **version pilote** (`blobs.rs:107-109`), en-tête blake3, écriture tmp+rename. Pas d'`ID3D12PipelineLibrary` [V]. |
| Threads | `larp-hle/src/modules/placement.rs` | `LARP_CORES=fast` : threads du titre et threads frame du layer épinglés sur les 16 threads P-core ; workers pipeline / DirectStorage / writer non épinglés, priorité « below normal ». Pas de MMCSS [V]. |

## 3. Mesures existantes sur cette machine [M]
Session v1.2.3 du 2026-12-07 (16:15→16:21 UTC), 1440p, DLSS **native (DLAA)**, **DLSS-FG 2x**, Reflex on, cap 40, `LARP_D3D12_DRED=1` (lanceur local).
Fenêtres de jeu : **28,3 fps** pour une cible de 40 · P95 42,1 ms · P99 48,6 ms · pire image **1 793 ms** · 14 fenêtres de 5 s sur 58 avec une image > 100 ms · **GPU ≈ 98 % occupé** · VRAM ≈ 11,5 / 14,6 Go · 0 pipeline manquant signalé · sleeps Reflex ≈ 0 ms.

**Conclusion** : sur ces réglages, LARP est **limité par le GPU**. La VRAM a de la marge. Les gros hitchs (> 1 s) ne sont **pas expliqués** par les compteurs actuels.

## 4. Diagnostic — constats classés
Impact : H/M/B (haut/moyen/bas) ; Risque : régression possible.

### A. Charge GPU (goulot n°1 mesuré)
| # | Constat | Impact | Risque | Proposition |
|---|---|---|---|---|
| A1 | DLSS en mode **native (DLAA)** à 1440p + FG 2x, GPU à 98 % [M]. | **H** | nul | A/B réglages : DLAA vs DLSS Quality (0,667) vs Balanced. Aucun code. Le gain attendu est **le plus gros disponible** [H, à mesurer]. |
| A2 | `LARP_D3D12_DRED=1` forcé par le lanceur local (`bin\launch.ps1`) : breadcrumbs auto + page faults **FORCED_ON** (`host.rs:2126`) [V][M]. Outil de diagnostic, coût CPU/GPU non nul. | M | bas (perd le diagnostic des crashs 0x887A0005) | A/B DRED on/off ; le garder dans un lanceur « diagnostic » séparé. |
| A3 | Copie de présentation : aller-retour RT→COPY_DEST→PRESENT redondant + `submit()` complet par present (`host.rs:14208-14220`) [V]. | B | bas | Backport #1448. |

### B. Hitchs / micro-stutters (priorité frametime)
| # | Constat | Impact | Risque | Proposition |
|---|---|---|---|---|
| B1 | Hitchs de 1,3 et 1,8 s sans pipeline manquant [M] ; cause inconnue. Les compteurs n'exposent pas le temps passé à attendre un PSO (`wait_for` illimité, `make.rs:720`), ni les lectures de textures tardives sur le thread de soumission. | **H** | nul | **Instrumentation d'abord** : journaliser chaque image > 50 ms avec sa décomposition (attente PSO, attente fence/settle, `read_late` textures, création de fenêtres). Sans ça, toute « optimisation » des hitchs serait à l'aveugle. |
| B2 | Première draw d'un PSO « relâché » au démarrage : signature racine + **`std::fs::read` synchrone du blob** + `Create*PipelineState` **sur le thread du titre** (`make.rs:1005`, `host.rs:1249`, `blobs.rs:462`) [V]. | M | bas | Backport #2007 (signatures racine en cache + boosts des workers) ; puis préchargement asynchrone des blobs de `drawn-pipelines.txt`. |
| B3 | Inversion de priorité : le titre attend un PSO construit par un worker « below normal » pouvant tourner sur un E-core (`make.rs:755-770`) [V]. | M | bas | Backport #2007 (`boost_maker`). |
| B4 | Création des fenêtres mémoire (ressource committed 4 Mio + `Map`) **sous le verrou `LOOSE`** (`shadow.rs:4795→4878`) : bloque les autres threads et `let_go_idle` du thread de soumission [V]. Viole la règle du module (`shadow.rs:34-38`). | M-H | bas | Créer hors verrou puis revérifier (motif déjà utilisé par `lookup`/`staging`). **Nouveau code.** |
| B5 | Uploads de textures : 1 seul thread `larp-textures` ; le reste est lu+détuilé **synchronement sur le thread qui soumet** (`texevents.rs:3642`) [V]. | M-H | bas/moyen | Pool de 3-4 threads de texture (épinglés E-cores) + backport #1716 (détuilage plus rapide). **Nouveau code.** |
| B6 | Balayage périodique sur le thread de soumission chaque 1 s / 5 s (`host.rs:9700-9713`) [V], coût non mesuré. | B-M | bas | Mesurer via B1 ; si visible, déplacer vers le thread `larp-land`. |
| B7 | `SetEventOnCompletion(NULL)` → E_NOTIMPL après un settle (`fence.rs:92-108`), force un settle complet [V]. | M | bas | Backport #2201. |
| B8 | Workers pipeline non épinglés : en rafale de compilation ils partagent les P-cores (hyperthreads frères) des threads du titre [V/H]. | M (rafales) | moyen | Après la fin du « hold », épingler workers/writer/DirectStorage sur les 12 E-cores. **Nouveau code, expérimental.** |

### C. Frame pacing / latence
| # | Constat | Impact | Risque | Proposition |
|---|---|---|---|---|
| C1 | Limiteur = `thread::sleep` **en fin de pipeline** (`frame.rs:156-161`) ; Reflex a `minimum_interval_us = 0` → une image prête peut attendre jusqu'à un intervalle (25 ms à 40 fps) [V]. | H (latence quand le cap est atteint) | moyen | Passer l'intervalle du titre à `SleepMode.minimum_interval_us` pour attendre **avant** la simulation ; garder le flip comme filet. N'a d'effet que si le cap est atteint (aujourd'hui non : 28 fps). |
| C2 | Pacer de la FG : `Condvar::wait_timeout` (`dlssfg.rs:2356,2368`), arrondi à la ms par Windows [V code / H granularité] → ~1-2 ms de gigue sur des pas de 12,5 ms (80 Hz). | H (fluidité FG) | bas | Timer waitable haute résolution + courte attente active < 200 µs. **Nouveau code.** |
| C3 | Le pacer tient le mutex `PRESENTING` pendant `ExecuteCommandLists` **et** `Present` (`dlssfg.rs:2331-2375, 1396-1400`) ; le present du titre prend le même verrou [V]. | M | bas | Relâcher le verrou avant `Present`. **Nouveau code.** |
| C4 | Pas d'objet waitable / latence max DXGI (`host.rs:14322-14333`) ; jusqu'à 3 images en file quand le GPU sature ; seul Reflex compense [V]. | M | moyen | `FRAME_LATENCY_WAITABLE_OBJECT` + `SetMaximumFrameLatency(1-2)`, à valider avec et sans Reflex. Expérimental. |
| C5 | FG 5x/6x possible au-delà de 240 Hz avec tearing autorisé (`dlssfg.rs:1399`) [V]. | M (si 4x+) | bas | Borner `fps × (n+1) ≤ 0,95 × refresh`. Sur la config actuelle (2x, ~28-40 fps) : sans objet. |
| C6 | Estimation d'intervalle de la FG = moyenne 50/50 des deux derniers pas (`dlssfg.rs:1990-1995`) → un hitch fausse l'espacement suivant [V]. | B-M | bas | Médiane glissante (~8 images) ou intervalle cible quand le cap est atteint. |

### D. VRAM / mémoire
| # | Constat | Impact | Risque | Proposition |
|---|---|---|---|---|
| D1 | Aucune priorité de résidence WDDM [V]. | M (sous pression) | bas | Backport #1450. |
| D2 | Fenêtres = jusqu'à ~1 450 allocations committed séparées [V code, H effet]. | M | moyen | Sous-allouer dans des tas GPU_UPLOAD 64-128 Mio (même idée que #1717). |
| D3 | D3D12MA appelle `QueryVideoMemoryInfo` dans le chemin chaud (`texheap.rs:123`, `shim.cpp:167`) [V]. | B | nul | Mettre en cache par image. |
| D4 | DirectStorage : `vec![0; size]` + lecture bufferisée synchrone par requête (`dstorage.rs:1275`) [V]. | B-M | bas | Buffers réutilisés par worker ; backport #2100 (mimalloc). |
| D5 | `stream_budget=default` → budget du titre (Series X) inchangé sur une carte ≥ 10 Go (`pager.rs:180`) ; 11,5/14,6 Go mesurés [V][M]. | — | — | **Ne rien changer** : marge suffisante. |

### E. Shaders / cache
| # | Constat | Impact | Risque | Proposition |
|---|---|---|---|---|
| E1 | Une mise à jour pilote vide le cache PSO (nouveau dossier) et l'ancien n'est jamais supprimé [V]. 5,3 Go aujourd'hui. | H (1 fois / pilote) | bas | Commande `larp cache prune` qui supprime **uniquement** les dossiers d'autres versions pilote, avec confirmation. Ne touche pas l'invariant #376. |
| E2 | Toute nouvelle version de LARP invalide les traductions (`CARGO_PKG_VERSION` dans le hash, `shader_cache.rs:64`) [V]. | H (par MAJ) | élevé si modifié | **Ne pas toucher** (risque de réutiliser une traduction périmée). |
| E3 | Démarrage à chaud : chaque pipeline listé est retraduit (lecture cache) + signature racine avant le test disque (~43-47 s pour 102 k selon un commentaire du code) [V]. | M | bas | Backports #2007 + #1997 (manifeste chaud, index pré-rempli). |
| E4 | #2233 (traduction −27 % en wave32) : **Cache: FULL**, invaliderait 1,8 Go de traductions [V]. | — | — | **Exclu** de cette branche. |

## 5. Ce qui existe déjà en amont (`origin/main`, après v1.2.3) — à ne pas réimplémenter
Rétroportage testé sur `exp/upstream-backports` : **21 commits s'appliquent proprement**, 3 en conflit (doc seule pour #1442 ; `samplers.rs` pour #2007 ; `xmem.rs` pour #2392). **Aucun ne touche `larp-shader/`, `shaders/`, `shader_cache.rs` ni `blobs.rs`** → caches conservés [V, à confirmer au lancement].
Appliqués : #1161, #1065, #1450, #2158, #2159, #2166, #2201, 1ca23ee (#2074), #2231, #1997, #1448, #1717, #1716, #2100, #1602, #1566, #1526, #1537, #1926, #1073, #1066.

## 6. Plan priorisé
| Prio | Lot | Type | Impact | Risque | Complexité | Validation |
|---|---|---|---|---|---|---|
| **P0** | A/B réglages : DLAA vs Quality ; DRED on/off ; `LARP_PIPELINE_WAIT_MS` 8 vs absent | Config, 0 code | **H** | nul | nulle | 3 passes / scène, protocole BENCHMARK_BASELINE |
| **P1** | Instrumentation des hitchs (B1) | Code, diagnostic | H (débloque B) | nul | faible | Le journal nomme la cause de chaque image > 50 ms |
| **P2** | Backports amont (21 + 3 à résoudre) | Code amont relu | M-H | bas | faible | Build + tests + A/B |
| **P3** | B4 verrou `LOOSE` ; C3 verrou `PRESENTING` ; C2 timer HR du pacer FG | Nouveau code | M-H | bas | moyenne | Tests unitaires + A/B P99/variation |
| **P4** | B5 pool de threads textures ; D3 cache budget D3D12MA | Nouveau code | M | bas-moyen | moyenne | A/B scène conduite |
| **P5** | C1 Reflex `minimum_interval_us` ; C4 waitable/latence ; B8 épinglage E-cores | **Expérimental**, derrière un interrupteur | M | moyen | moyenne | Expérience isolée, gardée seulement si gain mesuré |
| **P6** | E1 `larp cache prune` | Outil | ponctuel | bas | faible | Test sur copie du cache |

## 7. Prérequis bloquants
1. **Toolchain Rust absente** (MSVC 14.52 + Windows SDK 10.0.26100 présents ; `rustup` / Rust 1.98.1 manquant). Installation = modification du profil utilisateur → **accord requis**.
2. **Benchmarks** : nécessitent de jouer les scènes du protocole (manette en main) ; je peux lancer, lire et analyser les journaux, mais pas piloter le jeu de façon reproductible.

## 8. Remarques sur l'installation actuelle [V]
- `Larp\` (dossier sans suffixe) contient **le build AMD** `iceboerg00/larp-amd` 4.5.1 avec `gpu_debug=on` : à ne pas utiliser sur la RTX 5080.
- `Larp-v1.2.3\bin\launch.ps1` est **modifié localement** (bloc « Optimisations ») : `LARP_PIPELINE_WAIT_MS=8`, `LARP_D3D12_DRED=1`, `LARP_CORES=fast`, `LARP_PRELOAD_THREADS=max`, `LARP_DSTORAGE_STAGING_MB=128`, plus les opt-in expérimentaux `LARP_DESCRIPTOR_STRIPES`, `LARP_TEXTURE_AT_CACHE`, `LARP_COPY_MEMO`, `LARP_AUDIO_LOCK`. Aucun n'a de mesure A/B associée : ils feront partie des A/B P0.
