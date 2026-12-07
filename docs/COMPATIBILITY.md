# Compatibilité et réversibilité

## Cible
Windows 11 x64 · NVIDIA RTX 5080 (Blackwell), driver 621.40 · ReBAR actif · i7-14700K hybride · 2560×1440 @ 240 Hz VRR (QD-OLED).
Les changements doivent rester valides sur les autres cartes NVIDIA de la branche `main` (règle AGENTS.md : rien d'AMD/Linux non gardé derrière `is_amd()` / `on_wine()`).

## Caches (v1.2.3 ; voir la note v1.2.4 ci-dessous)
| Cache | Taille actuelle | Impact attendu des changements prévus |
|---|---|---|
| `cache\shaders` (traductions DXIL) | 1,8 Go | **Aucun** tant que `crates/larp-shader/`, `shaders/` et `shader_cache.rs` ne changent pas (vrai pour tous les lots prévus ; #2233 exclu exprès). |
| `cache\pipelines\blobs-windows-v1-…` | 5,3 Go | Aucun : `blobs.rs` (invariant #376) n'est pas modifié. Un changement de pilote NVIDIA crée un nouveau dossier, comme aujourd'hui. |
| `cache\dstorage`, `cache\images` | 1,1 Go | Aucun. |

Avant de lancer un build de test : **copier** `cache\` et `data\` dans le dossier du build (ne jamais déplacer l'original).

## Retour arrière
- Code : chaque lot est un commit séparé (bisect possible) ; `git revert <commit>` ou retour au tag `baseline/v1.2.3`.
- Installation : le dossier `Larp-v1.2.3\` d'origine n'est pas modifié ; un build optimisé va dans un **nouveau dossier**.
- Options expérimentales : derrière un interrupteur, désactivées par défaut tant qu'un gain n'est pas mesuré.

## Risques connus
- Backports amont : relus et fusionnés en amont, mais compilés sur une autre base → build + tests obligatoires avant tout lancement.
- Désactiver DRED retire les informations de diagnostic en cas de `0x887A0005` : garder un lanceur « diagnostic ».

## Note v1.2.4
- v1.2.4 modifie le traducteur (`larp-shader`) et `pipeline/blobs.rs` : premier lancement = retraduction + reconstruction des pipelines (une fois).
- Runtime D3D12 inchangé (SDK 620, `bin\D3D12\D3D12Core.dll` 1.620.2).
- Installation : `Larp-v1.2.4-perf` (copie ; `Larp-v1.2.3-perf` reste le retour arrière). `bin\shader-replace` vient du même build que `larp.exe`.
