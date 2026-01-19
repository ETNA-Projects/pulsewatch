# Groupe de doukha_c 1070018 - PulseWatch — ETNA Camp / Launch Forward

PulseWatch est une solution **B2B Fintech** conçue pour aider les équipes **IT/Ops d’un broker** à **anticiper les pics de charge 15 à 60 minutes à l’avance**, grâce à l’analyse de signaux **publics** (news financières + réseaux sociaux).  
Objectif : éviter latence, ordres bloqués et perte de confiance lors d’événements de marché imprévisibles.

---

## Contexte (Challenge ETNA)
Ce repository contient les livrables réalisés dans le cadre du **ETNA Camp / Launch Forward** : pitch, 1-pager et maquettes UI.

---

## Contenu du repository

### 📄 Documents (PDF)
- **`1-pager.pdf`** — Résumé exécutif (proposition de valeur, MVP, hypothèses, métriques)
- **`SDC-2026-PulseWatch.pdf`** — Slide deck / rendu final (pitch)
- **`Maquettes PulseWatch.pdf`** — Maquettes & wireframes (UI/UX)

### 🎨 Maquettes (format `.make`)
- **`B2B Fintech Dashboard UI.make`** — Écran dashboard PulseWatch (Figma/Make)

---

## Produit — Résumé
PulseWatch prédit les pics de charge en amont des métriques d’infrastructure classiques en s’appuyant sur :
- Détection d’événements (breaking news, tickers, buzz social)
- Scoring de risque (Normal / Élevé / Critique)
- Alertes explicables et actionnables pour déclencher des actions infra avant saturation

---

## Pitch express (30 sec)
**Pour les équipes IT/Ops d’EasyBourse**, qui doivent protéger l’expérience de trading lors d’événements imprévisibles, **PulseWatch** permet **d’anticiper les pics de charge 15 à 60 minutes à l’avance**, contrairement au monitoring réactif basé uniquement sur la charge observée.

---

## MVP (Minimum Viable Product)
Le MVP vise une première version simple mais crédible :
- Ingestion de news financières (sources publiques)
- Analyse de volume + accélération sociale
- Score de probabilité de pic à 15–60 min
- Dashboard + alertes

---

## Hypothèses & métriques
PulseWatch est construit autour d’hypothèses testables :
- Une partie significative des pics critiques est précédée par un signal news + social
- Une alerte utile déclenche une action IT qui réduit la dégradation de service

Métriques suivies :
- Précision des alertes
- Minutes d’anticipation gagnées
- Incidents évités / atténués

---

## Équipe & répartition (pitch)
- Speaker 1 : Hook / Problème / Cible  
- Speaker 2 : Solution & fonctionnement  
- Speaker 3 : Produit & approche technique  
- Speaker 4 : Marché / Business / concurrence  
- Speaker 5 : Validation / Roadmap / closing  

---

## Notes
- Données utilisées : **signaux publics uniquement**
- Contraintes : **cadre bancaire / AMF**, besoin d’**explicabilité**, temps réel / faible latence

---

## Licence
Projet académique réalisé dans le cadre de l’ETNA Camp (2026).
