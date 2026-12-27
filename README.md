# shaula-engine

**Moteur d'inférence IA local 100 % C pur (sans `llama.cpp`) avec noyaux ARMv8.0-A NEON**, conçu pour [Opera-O OS](https://github.com/WICT117/opera-o-os) et les smartphones ARM64 recyclés sous Linux natif.

> **Statut : En développement privé (`v0.3.1`)**  
> Ce dépôt sert uniquement de page vitrine, d'espace de retours et de suivi d'avancement. Aucun code source, binaire ni téléchargement n'est publié pour le moment — l'ouverture publique est réservée à la **`v1.0`**.

---

## Objectifs

- **100 % C pur, zéro dépendance lourde :** binaire natif compilé avec `-O3 -mcpu=cortex-a53` (zéro warning), pensé de bout en bout pour les appareils `aarch64` modestes.
- **Optimisation ARM NEON & bande passante mémoire :** pool de threads persistant avec ordonnancement dynamique atomique par tuiles de 32 lignes, profils auto-adaptatifs selon les cœurs, la RAM, la température et l'alimentation.
- **Inférence hybride local / GPU USB :** 100 % autonome hors-ligne sur smartphone, avec déport transparent vers un GPU NVIDIA CUDA sur PC en USB lorsque disponible.

## État actuel (`v0.3.1` — Briques 1 à 3, Pont GPU & délai de génération étendu)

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

## Nouveautés de la `v0.3.1` (27 décembre 2026)

- **Délai maximal de génération porté de `35 s` à `120 s`** (`max_seconds` dans `main.c`) : les réponses plus longues, notamment avec les modèles les plus lourds ou lors des messages spontanés, ne sont plus coupées prématurément.
- Binaire recompilé en cross-compilation pour le Samsung Galaxy A12 (`aarch64`, `-O3 -mcpu=cortex-a53`) et déployé sur Opera-O OS `v0.4.0`, dont l'interface attend désormais la réponse jusqu'à `120 s`.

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
