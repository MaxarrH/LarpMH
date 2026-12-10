# LarpMH

**LarpMH** est une version de [LarpCity](https://github.com/larpcity/larp) **v1.3.0** optimisée pour la **fluidité** sous Windows avec une carte **NVIDIA**. Elle vise :
- une **image stable**, sans gel ;
- une **visée sans saccade** ;
- une **caméra régulière**, y compris en véhicule et en vue arrière.

- **Version** : `v1.3.0-mh.2`, branche `larpmh/v1.3.0`, basée sur LarpCity v1.3.0.
- **Licence** : GPL-3.0, comme LarpCity. LarpMH n'est **pas** un projet officiel de LarpCity.
- **Téléchargement** : le zip de la [dernière version](https://github.com/MaxarrH/LarpMH/releases/latest) contient `larp.exe`, ses shaders et un installeur. Voir « Installer » plus bas.

## Les améliorations

Chaque amélioration s'active par une ligne dans `bin\launch.ps1`. Celles marquées « toujours actif » n'ont besoin de rien.

| Amélioration | Effet | Réglage |
|---|---|---|
| **Pas de gel quand un shader se prépare** | Un objet dont le shader est en préparation n'est pas dessiné pendant 3 s au plus, au lieu de figer l'image | `LARP_PIPELINE_SKIP_MS=3000` et `LARP_PIPELINE_WAIT_MS=3` |
| **Mémoire de transfert toujours prête** | Une réserve de blocs de mémoire est préparée au chargement, puis rechargée en arrière-plan : le streaming n'attend jamais une création de bloc | `LARP_UPLOAD_HEAP_SPARES=8` |
| **Visée fluide : envoi des textures** | Quand on vise, les milliers de textures d'une rafale sont retrouvées instantanément | toujours actif |
| **Visée fluide : copies mémoire** | Les copies de données que la visée fait apparaître sont découpées dans des blocs vides préparés à l'avance, au lieu d'être créées une par une | `LARP_ZEROED_COPIES=1` |
| **Visée fluide : suivi des changements** | larp garde la trace de tous les changements d'une rafale, sans jamais repasser sur l'ensemble des données | toujours actif |
| **Caméra fluide en véhicule** | Le streaming travaille sur les cœurs efficaces (E-cores) et laisse les cœurs performants au rendu | `LARP_STORAGE_CORES=other` |
| **Menu F10 « Image IA »** | Choix du modèle d'IA de DLSS (M, K, L ou J) **à chaud, sans redémarrer**, mise à l'échelle, netteté, et trois profils d'image (Net, Équilibré, Performance) | F10 (voir plus bas) |
| **Diagnostic** | `logs\play.log` signale chaque pic, chaque lecture lente et chaque attente, avec sa cause | toujours actif |

### Réglages conseillés
Dans `bin\launch.ps1` (l'installeur du zip les ajoute) :
```powershell
$env:LARP_PIPELINE_WAIT_MS   = '3'
$env:LARP_PIPELINE_SKIP_MS   = '3000'
$env:LARP_KEEP_WORLD_LOAD    = '1'
$env:LARP_UPLOAD_HEAP_SPARES = '8'
$env:LARP_ZEROED_COPIES      = '1'
$env:LARP_STORAGE_CORES      = 'other'
```
Dans le jeu, **F10** : génération d'images **3x**, mode de génération **Streamline**, mise à l'échelle **Qualité**, modèle IA DLSS et profil d'image au choix. Ces réglages restent modifiables dans le menu (une variable du lanceur les bloquerait).

Dans `options.ini` : `frame_rate = 30`.

- **Génération d'images par NVIDIA Streamline** (`LARP_FG_BACKEND=streamline`) : indispensable sur RTX série 50 pour une caméra fluide en génération 3x. Les fichiers Streamline (`sl.interposer.dll`, `sl.common.dll`, `sl.dlss_g.dll`, `sl.reflex.dll`, `sl.pcl.dll`) **ne sont pas fournis**, car leur licence l'interdit. Ils vont dans `bin\streamline\` (voir `docs/setup-and-quickstart.md`, section 6).
- **Qualité allégée** dans la section `[untested]` de `data\7952987A\settings.ini` : `local_shadow_quality`, `volumetrics_quality` et `directional_shadow_quality` à `medium`. **Vérifie d'abord la valeur d'origine du jeu** dans `play.log` (`the title's …`), pour être sûr de baisser la qualité et non de la monter.

### Menu F10 « Image IA »
- **Panneau classique** (le style par défaut) : sur la première page, sous « Netteté », se trouvent les lignes **Modèle IA DLSS** et **Profil d'image**. **Haut/Bas** déplacent le curseur, **A/Entrée** passe à la valeur suivante.
- **Nouveau look** : un onglet **Image IA** regroupe le modèle, la mise à l'échelle, la netteté et le profil.
- **Modèle IA DLSS** : M (par défaut), K, L ou J. Le changement est immédiat (DLSS est recréé à l'image suivante) et il est gardé pour les parties suivantes. Les modèles coûtent autant les uns que les autres : c'est un choix visuel.
- **Profils** :
  - **Net** : Ultra Qualité et netteté 0,4 ;
  - **Équilibré** : Qualité et 0,2 ;
  - **Performance** : Équilibré et 0,3.
  - La netteté change tout de suite, la mise à l'échelle au prochain chargement de partie.
- Pour que la mise à l'échelle se règle dans F10, ne mets pas `LARP_UPSCALER_SCALE` dans le lanceur : une variable bloque le réglage correspondant dans le menu.

## Configuration de test

Toutes les mesures ont été faites sur cette machine :

| | |
|---|---|
| Carte graphique | NVIDIA GeForce **RTX 5080** 16 Go, pilote **621.40**, Resizable BAR activé |
| Processeur | Intel Core **i7-14700K** (8 P-cores et 12 E-cores, 28 threads) |
| Mémoire | **32 Go** DDR5-6000 |
| Stockage | SSD NVMe Samsung 990 EVO 1 To |
| Système | Windows 11 Pro (build 26300) |
| Écran | 2560×1440, 240 Hz, VRR (QD-OLED) |
| Jeu | Build Xbox Series « master » (`b99f876b…`), profil Xbox Series X (`series-x.cmd`), LarpCity v1.3.0 |
| Réglages | 2560×1440, DLSS Quality (rendu 1712×960), génération d'images DLSS 3x par Streamline, limite de 30 images par seconde, Reflex activé, réglages conseillés ci-dessus |

Méthode : chaque mesure provient des fenêtres de 5 secondes de `logs\play.log` (temps entre images, percentiles, variation), sur des parties de 3 à 16 minutes en ville, à pied et en véhicule, avec visée et vues arrière. Un profil Tracy de 4 minutes a servi à analyser la caméra.

## Résultats mesurés

| | Résultat |
|---|---|
| Images par seconde du jeu | **30, tenues 95 à 100 % du temps** (90 affichées avec la génération 3x) |
| 1 % des images les plus lentes | **34 à 35 ms** (cible : 33,3 ms) |
| Variation entre deux images | **1 à 2,5 ms** |
| Images de plus de 100 ms en jeu | **0**, visée comprise |
| Fenêtres de 5 s contenant une image de plus de 45 ms (vue arrière en véhicule) | **17 %** |
| Mémoire vidéo | environ 10 à 10,8 Go sur 15,2 Go |

## Installer

**Avec le zip (le plus simple)**
1. Installe LarpCity v1.3.0 avec le zip officiel **`larp-v1.3.0-windows-FULL.zip`** ([page des versions de LarpCity](https://github.com/larpcity/larp/releases/tag/v1.3.0)).
2. Télécharge **`LarpMH-v1.3.0-mh.2-windows-nvidia.zip`** sur la [page de la version](https://github.com/MaxarrH/LarpMH/releases/latest) et vérifie son empreinte SHA-256.
3. Jeu fermé, décompresse-le, puis clic droit sur **`Installer-LarpMH.ps1`** > « Exécuter avec PowerShell », et donne le chemin de ton dossier LarpCity.
   - Le script garde l'exe, les shaders et le lanceur d'origine.
   - **`Desinstaller-LarpMH.ps1`** remet tout comme avant.
4. Lance `series-x.cmd`, puis règle F10 comme indiqué plus haut.

**En compilant soi-même**
1. Installe LarpCity v1.3.0 comme ci-dessus.
2. Compile `larp.exe`. Il faut Rust (la version est imposée par `rust-toolchain.toml`) et Visual Studio Build Tools (C++ et SDK Windows).
   ```powershell
   git clone -b larpmh/v1.3.0 https://github.com/MaxarrH/LarpMH
   cd LarpMH
   $env:LARP_BUILD = 'v1.3.0-mh.2'
   cargo build --release -p larp
   ```
3. Copie `target\release\larp.exe` dans `Larp\bin\`, en gardant l'original sous un autre nom.
4. Ajoute les réglages conseillés dans `Larp\bin\launch.ps1`, avant la ligne `Start-Process … larp.exe`, puis règle F10.
5. Lance le jeu avec `series-x.cmd`. Au démarrage, `logs\play.log` doit afficher `larp build v1.3.0-mh.2`.

Pour revenir à LarpCity : remets l'exe d'origine et retire les lignes ajoutées.

## Limites
- Testé sur **une seule machine** (voir plus haut). Non testé sur AMD, Intel Arc ou Linux.
- Quelques images de 50 à 80 ms peuvent encore apparaître lors de retournements de caméra très rapprochés.
- Les copies mémoire préparées à l'avance utilisent environ 0,6 à 0,8 Go de mémoire vidéo de plus.

## Crédits
L'équipe et les contributeurs de LarpCity, ainsi que les rapporteurs des tickets #3919 (visée) et #3757 (génération d'images sur RTX 50), dont les analyses ont guidé ce travail.

Le README d'origine de LarpCity est dans [README-LarpCity.md](README-LarpCity.md). Le détail technique de chaque changement est dans [docs/CHANGELOG.md](docs/CHANGELOG.md).
