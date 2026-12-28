# shaula-engine

**Moteur d'inférence IA local 100 % C pur (sans `llama.cpp`) avec noyaux ARMv8.0-A NEON**, conçu pour [Opera-O OS](https://github.com/WICT117/opera-o-os) et les smartphones ARM64 recyclés sous Linux natif.

> **Statut : En développement privé (`v0.3.2`)**  
> Ce dépôt sert uniquement de page vitrine, d'espace de retours et de suivi d'avancement. Aucun code source, binaire ni téléchargement n'est publié pour le moment — l'ouverture publique est réservée à la **`v1.0`**.

---

## Objectifs

- **100 % C pur, zéro dépendance lourde :** binaire natif compilé avec `-O3 -mcpu=cortex-a53` (zéro warning), pensé de bout en bout pour les appareils `aarch64` modestes.
- **Optimisation ARM NEON & bande passante mémoire :** pool de threads persistant avec ordonnancement dynamique atomique par tuiles de 32 lignes, profils auto-adaptatifs selon les cœurs, la RAM, la température et l'alimentation.
- **Inférence hybride local / GPU USB :** 100 % autonome hors-ligne sur smartphone, avec déport transparent vers un GPU NVIDIA CUDA sur PC en USB lorsque disponible.
- **Calcul hybride CPU NEON + GPU PowerVR intégré :** shaders **Vulkan Compute** en **FP32** sur le GPU PowerVR Rogue GE8320 du smartphone, exécutés en parallèle des noyaux ARM NEON.

## État actuel (`v0.3.2` — Briques 1 à 3, Pont GPU, délai de génération étendu & calcul hybride CPU NEON + GPU PowerVR Vulkan)

Testé sur **Samsung Galaxy A12 (`SM-A125F`, MediaTek Helio P35 / `mt6765`, 8× Cortex-A53 `aarch64`, 4 Go LPDDR4X)** sous **Opera-O OS `v0.4.0`** (Gentoo Linux natif) :

- **Architecture du moteur (`v0.3`) :**
  - **Pool de threads persistant** + ordonnancement dynamique atomique (tuiles de 32 lignes), calé sur **6 threads dynamiques** en mode TURBO (optimal sur LPDDR4X `3 200 MHz` OPP 0).
  - **Kernels ARMv8.0-A NEON :** `Q4_0 × Q8_0` (format GGUF 18 octets/bloc, identique bit à bit à la référence scalaire, 65 536 valeurs `fp16` vérifiées à 0 erreur), `Q8_0 × Q8_0`, et **support natif du format `Q6_K`** (`output.weight` sur `Qwen2.5-1.5B Q4_0`).
  - **Lecteur GGUF v2/v3** par `mmap` + `madvise`.
  - **Tokenizer GPT-2 byte-level BPE** avec round-trip UTF-8 français accentué vérifié à l'octet près.
  - **Transformer `qwen2` / `llama` complet :** RMSNorm, RoPE, GQA + KV-cache, SwiGLU et sampling.
  - **Bascule de modèle à chaud & persistance :** changement de modèle à la volée sur le socket Unix (`0,08 – 0,16 s`) et mémorisation automatique du modèle actif au redémarrage.
- **Module `gpu_bridge.c/h` (offload GPU USB CUDA) :**
  - Déport transparent de l'inférence vers un pont GPU USB CUDA lorsqu'un PC hôte est branché (`8B GPU` à **`31,7 tok/s`**, `12B GPU` à **`11,6 tok/s`**).
  - Gestion stricte de la mémoire vidéo : un seul modèle chargé en VRAM à la fois.
  - **Repli automatique en local (`< 4 s`)** dès que le câble USB ou le pont est débranché.
- **Micro-benchmark `shaula-engine --bench` (6 threads dynamiques) :**
  - **NEON `Q8_0` :** **`4,11 Go/s` (`7,3 GFLOPS`)**
  - **NEON `Q4_0` :** **`3,03 Go/s` (`10,7 GFLOPS`)**
- **Inférence locale 100 % hors-ligne sur Galaxy A12 :**
  - Modèle `Qwen2.5-0.5B-Instruct` (`Q4_0`, `408,9 Mo`), chargé en **`0,08 s`** au démarrage du démon.
  - Vitesse mesurée en français : **`9,5 – 11,8 tok/s`** en prefill et **`7,6 – 8,9 tok/s`** en génération.
  - Empreinte mémoire : **`357 Mo` de RAM** (`3,43 Go` disponibles, `0 Mo` de swap) ; pic CPU **`61,1 °C`** sur rafale bench + 3 générations, batterie à **`26,0 °C`** en mode bypass (`0 mA`).
- **GPU PowerVR Rogue GE8320 (`680 MHz`) via Vulkan `1.1.131` Compute (`v0.3.2`) :**
  - Plafond ALU mesuré à **`35,3 GFLOPS` en FP32** (`81 %` du pic théorique de `43,5 GFLOPS`), contre **`8,3 – 10,1 GFLOPS` en FP16** (`3,5×` plus lent sur ce pilote PowerVR) → choix du chemin **FP32** sur le GPU.
  - **Shaders GEMM Vulkan FP32 optimisés** (tuilage en registres `4×4` + mémoire partagée `32×32`) : **`5,05 GFLOPS`** (`53,15 ms`) en `512×512` et **`4,91 GFLOPS`** (`437,04 ms`) en `1024×1024`, soit **`2,4×`** plus rapide que le shader naïf initial (`~2,1 GFLOPS`).
- **GEMM CPU ARM64 NEON (8 threads) optimisé (`v0.3.2`) :**
  - Blocage en registres `4×8` avec repacking de la matrice B : **`14,66 GFLOPS`** (`18,32 ms`) en `512×512` et **`17,45 – 21,00 GFLOPS`** (`102,3 – 123,1 ms`) en `1024×1024`.
- **Exécution hybride simultanée CPU NEON + GPU PowerVR Vulkan (`1024×1024`, `v0.3.2`) :**
  - Découpage simultané (`192` lignes GPU FP32 + `832` lignes CPU NEON) : **`92,94 ms`**, **`23,11 GFLOPS`**, erreur max `3,6e-4`, soit **`+10 %` à `+30 %`** de gain réel par rapport au CPU seul, avec un recouvrement propre des deux calculs.

## Nouveautés de la `v0.3.2` (28 décembre 2026)

- **Caractérisation matérielle du GPU PowerVR Rogue GE8320 (`680 MHz`) via Vulkan `1.1.131` Compute :** plafond ALU mesuré à **`35,3 GFLOPS` en FP32** (`81 %` du pic théorique de `43,5 GFLOPS`), contre **`8,3 – 10,1 GFLOPS` en FP16** (`3,5×` plus lent sur ce pilote PowerVR) → choix du chemin **FP32** sur le GPU.
- **Shaders GEMM Vulkan FP32 optimisés :** noyau FP32 tuilé en registres `4×4` + mémoire partagée `32×32`, à **`5,05 GFLOPS`** (`53,15 ms`) en `512×512` et **`4,91 GFLOPS`** (`437,04 ms`) en `1024×1024` (**`2,4×`** plus rapide que le shader naïf initial à `~2,1 GFLOPS`).
- **Optimisation CPU ARM64 NEON 8 threads :** GEMM NEON bloqué en registres `4×8` avec repacking de la matrice B, à **`14,66 GFLOPS`** (`18,32 ms`) en `512×512` et **`17,45 – 21,00 GFLOPS`** (`102,3 – 123,1 ms`) en `1024×1024`.
- **Exécution hybride simultanée CPU NEON + GPU PowerVR Vulkan (`1024×1024`) :** découpage simultané (`192` lignes GPU FP32 + `832` lignes CPU NEON) en **`92,94 ms`**, soit **`23,11 GFLOPS`** (erreur max `3,6e-4`), un gain réel de **`+10 %` à `+30 %`** par rapport au CPU seul avec un recouvrement propre.

> Consulter l'historique complet des étapes du moteur : [**CHANGELOG.md**](CHANGELOG.md)

## Feuille de route jusqu'à la `v1.0`

- **Montée en gamme & optimisations :** nouveaux kernels quantifiés, gestion optimisée du contexte long et support de modèles additionnels.
- **Stabilisation, documentation & ouverture :** calibration thermique/performances et publication du code pour la **`v1.0`**.

## Retours & discussions

- **Proposer une idée ou faire un retour :** ouvre une demande dans l'onglet [**Issues**](https://github.com/WICT117/shaula-engine/issues/new/choose) (*Retour ou suggestion*).
- **Discuter du projet :** rejoins l'onglet [**Discussions**](https://github.com/WICT117/shaula-engine/discussions).
- **Système associé :** [WICT117/opera-o-os](https://github.com/WICT117/opera-o-os).

---

*© WICT117 — shaula-engine / Opera-O OS*
