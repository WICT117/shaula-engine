# shaula-engine

**Moteur d'inférence IA local 100 % C pur (sans `llama.cpp`) avec noyaux ARMv8.0-A NEON**, conçu pour [Opera-O OS](https://github.com/WICT117/opera-o-os) et les smartphones ARM64 recyclés sous Linux natif.

> **Statut : En développement privé (`v0.3`)**  
> Ce dépôt sert uniquement de page vitrine, d'espace de retours et de suivi d'avancement. Aucun code source, binaire ni téléchargement n'est publié pour le moment — l'ouverture publique est réservée à la **`v1.0`**.

---

## Objectifs

- **100 % C pur, zéro dépendance lourde :** binaire natif compilé avec `-O3 -mcpu=cortex-a53` (zéro warning), pensé de bout en bout pour les appareils `aarch64` modestes.
- **Optimisation ARM NEON & bande passante mémoire :** pool de threads persistant avec ordonnancement dynamique atomique par tuiles de 32 lignes, profils auto-adaptatifs selon les cœurs, la RAM, la température et l'alimentation.
- **Inférence 100 % hors-ligne :** chargement rapide par `mmap` et génération locale directe dans l'interface tactile d'Opera-O OS.

## État actuel (`v0.3` — Briques 1 à 3 opérationnelles)

Testé sur **Samsung Galaxy A12 (`SM-A125F`, MediaTek Helio P35 / `mt6765`, 8× Cortex-A53 `aarch64`, 4 Go LPDDR4X)** sous **Opera-O OS `v0.3.2`** (Gentoo Linux natif) :

- **Architecture du moteur (`v0.3`) :**
  - **Pool de threads persistant** + ordonnancement dynamique atomique (tuiles de 32 lignes), calé sur **6 threads dynamiques** en mode TURBO (optimal sur LPDDR4X `3 200 MHz` OPP 0).
  - **Kernels ARMv8.0-A NEON** `Q4_0 × Q8_0` (format GGUF 18 octets/bloc, identique bit à bit à la référence scalaire, 65 536 valeurs `fp16` vérifiées à 0 erreur) et `Q8_0 × Q8_0`.
  - **Lecteur GGUF v2/v3** par `mmap` + `madvise`.
  - **Tokenizer GPT-2 byte-level BPE** avec round-trip UTF-8 français accentué vérifié à l'octet près.
  - **Transformer `qwen2` / `llama` complet** : RMSNorm, RoPE, GQA + KV-cache, SwiGLU et sampling.
- **Micro-benchmark `shaula-engine --bench` (6 threads dynamiques) :**
  - **NEON `Q8_0` :** **`4,11 Go/s` (`7,3 GFLOPS`)**
  - **NEON `Q4_0` :** **`3,03 Go/s` (`10,7 GFLOPS`)**
- **Inférence réelle 100 % hors-ligne dans le `CHAT` tactile de Shaula :**
  - Modèle testé : `Qwen2.5-0.5B-Instruct` (`Q4_0`, `408,9 Mo`), chargé en **`0,08 s`** au démarrage du démon.
  - Vitesse mesurée en français : **`9,5 – 11,8 tok/s`** en prefill et **`7,6 – 8,9 tok/s`** en génération.
  - Empreinte mémoire : **`357 Mo` de RAM** (`3,43 Go` disponibles, `0 Mo` de swap).
  - Thermique & énergie : pic CPU **`61,1 °C`** sur rafale bench + 3 générations enchaînées ; batterie à **`26,0 °C`** en mode bypass (`0 mA`).

## Feuille de route jusqu'à la `v1.0`

- **Montée en gamme & optimisations :** support de modèles plus grands, gestion optimisée du contexte long et nouveaux kernels quantifiés.
- **Déport GPU PC par USB :** détection automatique d'un GPU disponible sur un PC via une application compagnon lorsque le téléphone est branché, avec accord utilisateur.
- **Stabilisation, documentation & ouverture :** calibration thermique/performances et publication du code pour la **`v1.0`**.

## Retours & candidatures testeurs

- **Proposer une idée ou faire un retour :** ouvre une demande dans l'onglet [**Issues**](https://github.com/WICT117/shaula-engine/issues/new/choose) (*Retour ou suggestion*).
- **Postuler comme testeur :** utilise le formulaire [*Demande d'accès testeur*](https://github.com/WICT117/shaula-engine/issues/new/choose) (accès au dépôt privé accordé au cas par cas).
- **Discuter du projet :** rejoins l'onglet [**Discussions**](https://github.com/WICT117/shaula-engine/discussions).
- **Système associé :** [WICT117/opera-o-os](https://github.com/WICT117/opera-o-os).

---

*© WICT117 — shaula-engine / Opera-O OS*
