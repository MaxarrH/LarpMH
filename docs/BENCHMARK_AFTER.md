# Benchmark après optimisation (mesuré sur la machine cible)

RTX 5080 · i7-14700K · 1440p 240 Hz. Mesures tirées de `play.log` (fenêtres de 5 s). Scènes **non contrôlées** jusqu'ici (zones différentes d'une partie à l'autre) : comparer les ordres de grandeur. Protocole à scène fixe défini pour la suite.

| Session | Build / réglages | FPS moy. | p10 fenêtres | P95 / P99 ms | Variation P95 | Fenêtres avec image > 100 ms |
|---|---|---|---|---|---|---|
| Baseline | v1.2.3 officiel, DLAA, FG 2x, cap 40, DRED | 28,3 | — | 42,1 / 48,6 | 16,1 | 24 % |
| Test 3 | rétroportages + sondes, Quality, cap 30 | 28,1 | — | 36,3 / 45,9 | 27,4 | 40 % |
| Test 10 | + skip pipelines, overlapped, tas d'upload | 33,9 | 29,8 | 37,3 / 42,3 | 11,7 | 4 % |
| Test 11 | + mod, Quality, FG 2x, cap 40 | 40,4 | 31,2 | 33,3 / 38,2 | 11,7 | 3 % (0 en jeu sur 5 min) |
| Test 15 | Ultra Quality, FG 3x, cap 30 | 29,3 | 28,0 | 36,2 / 39,8 | **5,1** | 3 % |
| Test 16 | Quality, FG 2x, cap 40 | 35,1 | 32,0 | 37,8 / 41,7 | 14,0 | 4 % |

Sans limite (UQ, FG 3x) : file graphique pleine ~33 ms/image (travail du titre ~26 ms, FG 2,3, DLSS 1,5, RT 1,2), GPU 185 W / 360 W, attente du CPU 0,14 ms → **limité par le GPU**.

| Test 17 | **v1.3.0-perf**, Quality, FG 2x, cap 40 | 33,7 | 28,6 | 41,2 / 46,3 | 16,1 | 2 % en jeu (1 drop de 690 ms) |

Le test 17 couvre ≈ 8 min de jeu, majoritairement en zones lourdes (10 000 à 14 000 draws). L'écart avec le test 16 n'est **pas significatif** tant que la comparaison n'est pas faite sur la scène de référence.
