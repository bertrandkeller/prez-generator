---
title: "Lowdit — recadrage design system"
subtitle: "Philosophie, architecture et parcours Brand"
type: presentation
description: >-
  Synthèse comité nov. 2026 — surfaces éditoriales, neuf niveaux DS,
  écosystème Hugo et quatre parcours visiteur (schémas SeeCode).
authors:
  - Lowdit
theme:
  background: "#F1EFEB"
  ink: "#0B2545"
  blue: "#0B2545"
  violet: "#5B3DF5"
  red: "#FF5B5B"

slides:
  content:

    - title: "Des pages qu’on lit"
      texte: |-
        **Manifeste** — Des surfaces éditoriales, pas des écrans SaaS.

        Kit Hugo statique : tokens, compositions, composants accessibles, signaux rejouables — sans badge « conforme ».

    - title: "Pour qui ?"
      steps:
        - title: "Découvrir"
          texte: "Marque, planche, cibles, démos modules"
        - title: "Concevoir"
          texte: "Fondations, composition, styleguide"
        - title: "Intégrer"
          texte: "Starter kit, sync-brand, composants"
        - title: "Vérifier"
          texte: "Accessibilité POUR, qualité ouverte"

    - part: "Architecture"

    - title: "Neuf niveaux du DS"
      aside:
        - image: ds-architecture-cible.svg
        - color: blue
          texte: |-
            **Noyau** — Fondations → **compositions** (focal) → composants.

            **Adoption** — Qualité honnête, guides starter kit.

            Publié : [brand.lowdit.fr/brand/architecture-et-parcours/](https://brand.lowdit.fr/brand/architecture-et-parcours/)

    - title: "Écosystème"
      aside:
        - image: ecosysteme-couches-lowdit.svg
        - color: violet
          texte: |-
            Marque (`brand/`) ≠ dépôt DS ≠ thème **Minigo** ≠ modules métier.

            Propagation par **copie** (`sync-brand.sh`), pas module Hugo unique.

    - title: "Parcours site Brand"
      aside:
        - image: brand-parcours-visiteur.svg
        - color: blue
          texte: |-
            Accueil → objectif → livrable (démo, fork, preuve).

            Navigation cible : **Découvrir · Concevoir · Intégrer · Vérifier**.

    - part: "Priorités"

    - title: "Feuille de route (extrait)"
      compare:
        - color: blue
          title: "P1 — Clarifier"
          texte: |-
            - Hub philosophie + FRAMEWORK publié
            - Accueil : 6 questions
            - Distinction marque / DS visible
        - color: violet
          title: "P2 — Structurer"
          texte: |-
            - Nav par parcours
            - Pagefind
            - Vocabulaire lowdit unifié

    - title: "Prochaine action"
      focus: |-
        ## Checklist

        1. Valider les trois schémas (dépôt + site)
        2. Arbitrer menu « Architecture » vs hub « Brand »
        3. Enchaîner P1 doc FRAMEWORK sur le site public

        Sources : `lowdit-brand/docs/diagrams/` · deck `lowdit-ds-recadrage-2026`