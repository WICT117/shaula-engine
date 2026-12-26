# shaula-engine

Moteur d'inférence IA local écrit en **C avec noyaux ARM NEON**, conçu pour [Opera-O OS](https://github.com/WICT117/opera-o-os) et les appareils ARM64 modestes (smartphones Android recyclés sous Linux natif).

> **Statut : En développement privé (`v0.3.2`)**  
> Page vitrine et suivi d'avancement uniquement. Aucun code source ni binaire téléchargeable avant la sortie de la **`v1.0`** publique.

---

## Objectifs

- **Binaire léger :** un moteur autonome, sans dépendances lourdes, pensé pour tourner sur un smartphone modeste.
- **Optimisation matérielle ARM NEON (`aarch64`) :** noyaux de calcul vectorisés pour tirer parti des cœurs ARM disponibles.
- **Sonde matérielle et profils auto-adaptatifs :** adaptation selon les cœurs, la RAM, la température et l'alimentation (y compris le bypass batterie).

## État actuel (`v0.3.2`)

La **Brique 1** est en place sur Samsung Galaxy A12 (`SM-A125F`, MediaTek Helio P35 / `mt6765`) sous Opera-O OS.

- Noyaux C + **ARM NEON** (`Q8_0` et `F32`) avec exactitude numérique vérifiée face au scalaire.
- Sonde matérielle et profils auto-adaptatifs selon les ressources et la thermique.
- Performances mesurées (`shaula-engine --bench`, 6 threads TURBO sur `v0.3.2`) :
  - **NEON `Q8_0` :** `1,33 – 1,44 Go/s` (`2,36 – 2,55 GFLOPS`)
  - **NEON `F32` :** `2,12 – 3,39 Go/s` (`1,06 – 1,69 GFLOPS`)
  - **Scalaire `Q8_0` :** `0,57 – 0,59 Go/s`

## Feuille de route jusqu'à la `v1.0`

- Chargement complet de modèles quantifiés (`Q4`/`Q8`), tokenizer et génération de texte 100 % locale.
- Déport GPU PC par USB via une application compagnon (avec accord de l'utilisateur).
- Calibration thermique et performances, documentation et ouverture publique pour la **`v1.0`**.

## Retours & candidatures testeurs

Le moteur est encore jeune, mais les retours et les personnes intéressées pour tester les prochaines étapes sont les bienvenus :

- **Proposer une idée ou faire un retour :** ouvre une demande dans l'onglet [**Issues**](https://github.com/WICT117/shaula-engine/issues/new/choose) (*Retour ou suggestion*).
- **Postuler comme testeur :** utilise le formulaire [*Demande d'accès testeur*](https://github.com/WICT117/shaula-engine/issues/new/choose) (les accès aux versions privées sont accordés au cas par cas).
- **Discuter du projet :** rejoins l'onglet [**Discussions**](https://github.com/WICT117/shaula-engine/discussions).
- **Système associé :** [WICT117/opera-o-os](https://github.com/WICT117/opera-o-os).

---

*© WICT117 — shaula-engine / Opera-O OS*
