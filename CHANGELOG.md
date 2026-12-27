# Historique des versions — shaula-engine

Toutes les étapes publiques de la vitrine **shaula-engine** sont conservées ici, du plus récent au plus ancien.

---

## `v0.3.1` (Délai de génération étendu à 120 s) — 27 décembre 2026

- **Délai maximal de génération porté de `35 s` à `120 s`** (`max_seconds` dans `main.c`), pour laisser aboutir les réponses plus longues sans coupure prématurée.
- Binaire recompilé en cross-compilation pour le Samsung Galaxy A12 (`aarch64`, `-O3 -mcpu=cortex-a53`) et déployé sur Opera-O OS `v0.4.0`.

---

## `v0.3` (Pont GPU USB CUDA, `Q6_K` & bascule à chaud) — 26 décembre 2026

- **Support natif du format `Q6_K`** (`output.weight` sur `Qwen2.5-1.5B Q4_0`).
- **Bascule de modèle à chaud & persistance :** changement de modèle à la volée sur le socket Unix (`0,08 – 0,16 s`) et mémorisation automatique du modèle actif au redémarrage.
- **Module `gpu_bridge.c/h` (offload GPU USB CUDA) :**
  - Déport transparent de l'inférence vers un pont GPU USB CUDA lorsqu'un PC hôte est branché (`8B GPU` à **`31,7 tok/s`**, `12B GPU` à **`11,6 tok/s`**).
  - Gestion stricte de la mémoire vidéo : un seul modèle chargé en VRAM à la fois.
  - **Repli automatique en local (`< 4 s`)** dès que le câble USB ou le pont est débranché.

---

## `v0.3` (Briques 2 & 3 — Inférence locale complète) — 26 décembre 2026

- **Pool de threads persistant** + ordonnancement dynamique atomique (tuiles de 32 lignes), calé sur **6 threads dynamiques** en mode TURBO (LPDDR4X `3 200 MHz` OPP 0).
- **Kernels ARMv8.0-A NEON** `Q4_0 × Q8_0` (format GGUF 18 octets/bloc, identique bit à bit à la référence scalaire, 65 536 valeurs `fp16` vérifiées à 0 erreur) et `Q8_0 × Q8_0`.
- **Lecteur GGUF v2/v3** (`mmap` + `madvise`), **tokenizer GPT-2 byte-level BPE** (round-trip UTF-8 français accentué exact) et **Transformer `qwen2` / `llama` complet** (RMSNorm, RoPE, GQA + KV-cache, SwiGLU, sampling).
- **Micro-benchmark (6 threads dynamiques) :** NEON `Q8_0` à **`4,11 Go/s` (`7,3 GFLOPS`)**, NEON `Q4_0` à **`3,03 Go/s` (`10,7 GFLOPS`)**.
- **Inférence locale 100 % hors-ligne (`Qwen2.5-0.5B-Instruct Q4_0`, `408,9 Mo`) :** chargement en `0,08 s`, `9,5 – 11,8 tok/s` en prefill, `7,6 – 8,9 tok/s` en génération, `357 Mo` de RAM (`0 Mo` de swap).

---

## `v0.3` (Brique 1 initiale) — 26 décembre 2026

- Première vitrine publique : noyaux C + ARM NEON (`Q8_0` et `F32`), sonde matérielle et profils auto-adaptatifs sur Samsung Galaxy A12 (`SM-A125F`, `mt6765`) sous Opera-O OS (`v0.3.2`).
