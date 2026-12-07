# Benchmark baseline — LARP v1.2.3 (eb85fe3)

Statut : **mesures existantes extraites du journal réel** ; la baseline contrôlée (protocole ci-dessous, 3 passes) reste à faire.


**Source** : `Larp-v1.2.3\logs\play.log.err`, session du 2026-12-07 16:15 → 16:21 UTC (≈ 5 min de jeu).
Ces chiffres sont **mesurés par LARP lui-même** (lignes `larp_gpu::host` toutes les 5 s) mais la **scène n'était pas contrôlée** : ils servent de point de départ, pas de référence A/B. La méthode reproductible est dans Méthode de benchmark.

## Réglages de la session
`settings.ini` : 2560×1440, DLSS **mode native (DLAA)**, sharpening 0.2, **frame generation DLSS 2x**, Reflex on, texture_detail full, motion_blur on. `options.ini` : `frame_rate = 40`, `stream_budget = default`. Console : Xbox Series X.

## Résultats (fenêtres de jeu, > 1000 draws/frame : 58 fenêtres de 5 s, 8 182 images du titre)
| Métrique | Valeur |
|---|---|
| FPS du titre (pondéré) | **28,3** (cible 40) |
| Frametime P95 (médiane des fenêtres) | 42,1 ms |
| Frametime P99 (médiane des fenêtres) | 48,6 ms |
| P99 le plus haut d'une fenêtre | 129,9 ms |
| Pire image | **1 793 ms** |
| Fenêtres contenant une image > 100 ms | **14 / 58** (24 %) |
| Variation image→image, P95 moyen | 16,1 ms |
| Temps de préparation CPU du layer | 6,7 ms/frame en moyenne |
| Occupation GPU rapportée | ~98 % (« the card about 100 % busy ») |
| VRAM utilisée (pic, compteur système) | ≈ 11,5 Go sur un budget de 14,6 Go |
| Pipelines manquants / en cours | 0 / 0 à chaque fin de fenêtre |
| Reflex | sleeps ≈ 0,0 ms (le GPU est le goulot, Reflex n'a rien à retenir) |

## Lecture
1. **Le titre est limité par le GPU** (≈ 98 % occupé, 28 fps pour une cible de 40). À 1440p en DLAA + génération d'images, la RTX 5080 est saturée. Le levier n°1 est donc la charge GPU, pas le CPU.
2. **La VRAM n'est pas le problème** : ~3 Go de marge sur le budget.
3. **Il y a de vrais hitchs** (1,3 s et 1,8 s, 14 fenêtres > 100 ms) alors qu'aucun pipeline n'est signalé manquant : cause encore **non identifiée** (hypothèses : création de PSO bloquante — `pipeline_wait`/attente illimitée —, streaming, ou compilation pilote). À instrumenter, voir Hitchs longs sans pipeline manquant.
4. La variation image→image élevée (P95 16 ms à ~35 ms/frame) est cohérente avec un GPU saturé + cap à 40 non atteint.


## Protocole reproductible
LARP écrit déjà ses propres mesures dans `logs\play.log` toutes les 5 s (`larp_gpu::host`) :
intervalles entre presents (min, médiane, P95, P99, max, variation image→image), FPS du titre,
temps de préparation CPU, draws/frame, occupation GPU, VRAM (compteur système + budget), sommeil Reflex.
L'outil du dépôt `tools/frame-report/frame_report.py` découpe une fenêtre temporelle d'un journal
et produit CSV + JSON (FPS pondéré, médiane des P95, pire intervalle). Ajouter `LARP_CARD_TIMES=1`
pour les temps GPU par zone.

## Protocole (identique pour chaque build)
1. **Même dossier de données** : copier `data\` et `cache\` d'une même source dans chaque dossier de build (jamais déplacer : on garde l'original).
2. **Cache chaud** : lancer une fois et attendre la fin du compteur de compilation ; la mesure se fait au 2ᵉ lancement.
3. **Mêmes réglages** : `settings.ini` et `options.ini` copiés à l'identique ; noter DLSS mode / FG / Reflex / frame_rate.
4. **Scène A — statique** : charger la même sauvegarde, ne pas bouger la caméra 60 s (mesure GPU pure).
5. **Scène B — conduite** : même sauvegarde, même trajet en voiture ≈ 2 min (streaming + pipelines).
6. **Scène C — chargement** : temps du lancement à la première image jouable (horodatages du journal).
7. Noter l'heure UTC de début et de fin de chaque scène, puis :
   `python tools/frame-report/frame_report.py play.log <début>Z <fin>Z <nom>`
8. **3 passes** par build et par scène ; on retient la médiane. Un gain < à l'écart entre passes = non significatif.
9. Machine au repos : pas de navigateur/enregistrement, même plan d'alimentation, GPU à température stable.

## Métriques retenues
FPS moyen · 1 % low / 0,1 % low (à partir des P99 / pires valeurs des fenêtres) · frametime moyen, P95, P99 ·
temps CPU de préparation · occupation GPU · VRAM pic · nombre d'images > 50 ms et > 100 ms (stutters) · temps de chargement.

> Règle : un chiffre ne va dans BENCHMARK_AFTER que s'il a été **mesuré** sur cette machine avec ce protocole. Les estimations restent marquées « hypothèse ».

