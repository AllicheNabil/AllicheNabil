# Dr Nabil (Chakib) Alliche

**Pédiatre & Néonatologiste (MD, DES) · Médecin-Développeur · HealthTech & IA**

[LinkedIn](https://www.linkedin.com/in/nabil-alliche-818975197/) · [Email](mailto:allichenabilpediatric@gmail.com)

![C# / .NET](https://img.shields.io/badge/C%23-.NET%208-512BD4?style=flat-square)
![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?style=flat-square&logo=flutter&logoColor=white)
![Python](https://img.shields.io/badge/Python-FastAPI-3776AB?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Agents%20IA-1C3C3C?style=flat-square)
![Google Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?style=flat-square&logo=google&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-Cloud%20Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-Automatisation-EA4B71?style=flat-square&logo=n8n&logoColor=white)

Pédiatre-néonatologiste avec plus de 15 ans d'expérience clinique — et développeur qui conçoit des logiciels médicaux et des agents IA autour du workflow réel du médecin. Mon travail se situe à l'intersection de la pratique clinique, de l'ingénierie logicielle et de l'IA appliquée.

🇬🇧 English version: [README.md](README.md)

---

## Points clés

- **15+ ans en pédiatrie & néonatologie** — soins du nouveau-né et du prématuré, urgences pédiatriques, pédiatrie générale, oncologie pédiatrique.
- **Fondateur & développeur principal d'EasyMed** — plateforme complète de gestion de cabinet médical avec un assistant IA intégré.
- **Développeur full-stack** — backend .NET 8 / C#, application Flutter multiplateforme, agent IA Python/FastAPI, proxy Gemini licencié sur Google Cloud.
- **IA médicale « safety-first »** — plan proposé → validation explicite du médecin → exécution, garde-fous allergie déterministes, évaluation externe.
- **IA appliquée & automatisation** — agent de littérature PubMed, agent d'OCR/extraction de données médicales, workflows n8n et framework d'évaluation d'agents IA.

---

## Projet phare — EasyMed

![EasyMed](assets/easymed-banner.jpg)

**EasyMed** est une plateforme complète de gestion de cabinet médical pour les médecins et leurs assistantes : dossier patient, consultations, ordonnances, résultats d'analyses et d'imagerie, rendez-vous, salle d'attente, comptabilité et documents PDF professionnels bilingues FR/AR — avec un assistant IA intégré.

### Fonctionnalités

- **Dossier patient** — identité, antécédents médicaux/chirurgicaux/familiaux, allergies, constantes et données anthropométriques, consultations.
- **Workflow de soin** — ordonnances, analyses, demandes d'imagerie, vaccinations, certificats, lettres de référence et comptes-rendus avec génération PDF.
- **Gestion du cabinet** — rendez-vous, salle d'attente, comptabilité, recettes/dépenses.
- **Assistant IA** — comprend une demande clinique en langage naturel, construit un plan de soin structuré et n'exécute que les actes confirmés par le médecin.
- **Sécurité** — bases locales chiffrées (SQLite/SQLCipher), licences par médecin et quotas de tokens gérés dans Firestore.

### Assistant IA « safety-first »

L'assistant n'écrit jamais dans le dossier patient sans validation explicite du médecin. Le plan proposé reste à l'état `PROPOSED` tant que le médecin ne l'a pas relu, décoché ou confirmé.

| Étape 1 — Plan structuré, aucune écriture avant confirmation | Étape 2 — Garde-fou allergie déterministe |
|---|---|
| ![Plan proposé](assets/easymed-plan.jpg) | ![Garde-fou allergie](assets/easymed-allergy-guardrail.jpg) |

![Validation du médecin](assets/easymed-confirmation.jpg)

**Fonctionnement**

- La demande du médecin (ex. *« poids 15 kg, taille 115 cm, fièvre avec otite moyenne aiguë… »*) est transformée en plan d'actions structuré.
- Des **garde-fous déterministes côté serveur** détectent les conflits, comme une allergie connue face à une ordonnance proposée — avant toute écriture, avec **0 appel LLM** supplémentaire.
- Le médecin voit chaque acte sous forme de carte cochable, peut retirer n'importe quel élément, puis exécute explicitement le plan.
- Tous les actes exécutés sont tracés dans le dossier patient ; rien n'est prescrit ou enregistré à l'insu du médecin.

### Des résultats mesurés, pas déclarés

![Benchmarks](assets/easymed-benchmarks.jpg)

Scénarios de démonstration évalués de l'extérieur par **agent-evaluator** (critères stricts, état patient contrôlé avant/après) :

- **21/21** critères PASS pour la génération du plan de soin structuré
- **9/9** critères PASS pour la confirmation & l'exécution
- **0** erreur LLM/outil, **100 %** d'actes validés par le médecin

### Architecture

```mermaid
flowchart LR
    U[Médecin] --> F[Application Flutter<br/>Desktop / Web]
    F -->|REST JSON| S[EasyMedServer<br/>.NET 8 · C# · EF Core]
    F -->|POST /api/agent/chat| S
    S -->|POST /chat| A[EasyMedAgent<br/>Python FastAPI · LangGraph ReAct]
    A -->|MCP · stdio| M[Serveur MCP patient-server<br/>outils FastMCP]
    M -->|REST| S
    S --> DB[(SQLite / SQLCipher<br/>bases locales chiffrées)]
    S -->|requêtes licenciées| P[Proxy Gemini<br/>FastAPI · Cloud Run]
    A --> P
    P --> FS[(Firestore<br/>licences & quotas de tokens)]
    P --> G[API Gemini]
```

- **EasyMedServer** — API REST .NET 8 / C#, Entity Framework Core, SQLite/SQLCipher chiffré, documents QuestPDF/ScottPlot.
- **medical_office_app** — client Flutter/Dart desktop & web, Clean Architecture, BLoC, gestion d'erreurs `Either`.
- **EasyMedAgent** — agent conversationnel Python/FastAPI avec LangGraph ReAct et outils MCP (`open_patient`, `show_patients`, `print_document`, …).
- **Proxy Gemini** — FastAPI sur Google Cloud Run : validation de licence, quota global de tokens, injection du prompt système, en-têtes de quota.
- **agent-evaluator** — framework autonome d'évaluation comportementale d'agents IA (livraison de tâches, usage des outils, fiabilité, sécurité, régression).

### Stack technique

| Domaine | Technologies |
|---|---|
| Backend | C#, .NET 8, ASP.NET Core, Entity Framework Core, SQLite/SQLCipher, API REST |
| Frontend | Flutter, Dart, BLoC, Clean Architecture ; Next.js, React, TypeScript |
| IA & agents | Python, FastAPI, LangChain, LangGraph, Model Context Protocol (MCP), Google Gemini, prompt engineering |
| Cloud & automatisation | Google Cloud (Cloud Run, Cloud Functions, Firestore), n8n, Git |

---

## Autres projets IA & automatisation

- **BibliographyApp — Agent de littérature médicale PubMed**  
  Question médicale → requête PubMed (E-utilities) → filtrage de pertinence → synthèse structurée des preuves (PICO/PECO, points clés, preuves par article, limites, conclusion) → export Google Sheets. Backend : Python/FastAPI + LangGraph + Gemini ; frontend : Flutter desktop (Clean Architecture, BLoC).

- **ThesiEntry Agent — OCR & extraction de données médicales**  
  Agent FastAPI + LangChain/LangGraph + Gemini pour l'OCR et l'extraction de données médicales depuis documents/images, la recherche floue de patients et l'upsert automatique dans Google Sheets, avec OAuth2 et endpoints compatibles n8n.

- **agent-evaluator — Évaluation d'agents de code IA**  
  Évaluateur indépendant et reproductible mesurant le comportement observable des agents (livraison de tâches, contraintes, traces, artefacts, usage des outils, fiabilité, sécurité), avec benchmarks et rapports de régression. Évalue OpenCode via son flux d'événements JSON et EasyMedAgent via son endpoint HTTP.

- **Suite d'automatisation n8n & utilitaires Flutter**  
  Workflows d'automatisation pour le scan de documents médicaux, le traitement email/photo, la revue de littérature et l'extraction de données, avec interfaces Flutter et orchestration n8n/LangGraph.

- **Site web du cabinet médical**  
  Site Next.js 16 / React 19 / TypeScript / Tailwind / Framer Motion pour le cabinet.

---

## Parcours clinique

- **Doctorat en Médecine Générale (MD)** — Faculté de Médecine, Université d'Alger, 2007
- **DES en Pédiatrie** — Faculté de Médecine, Université d'Alger, 2008–2013
- **Résidanat de pédiatrie** — Hôpital Universitaire Issad Hassani, Alger (2008–2012) : réanimation néonatale, réanimation pédiatrique, urgences pédiatriques, pédiatrie générale, oncologie pédiatrique
- **Pédiatre-Néonatologiste** — Hôpital El-Afroun, Blida (2013–2017)
- **Pédiatre** — cabinet / consultation externe, Alger (depuis 2017)

Domaines : soins du nouveau-né et du prématuré, urgences pédiatriques, pédiatrie générale, vaccinations, suivi de croissance et nutrition, oncologie pédiatrique, éducation des parents. Actes : intubation endotrachéale néonatale, ventilation au masque, ponction lombaire, voie veineuse périphérique, ponction pleurale et d'ascite, sondage vésical.

Langues : **Arabe** (natif) · **Français** (courant) · **Anglais** (professionnel complet).

---

## Code source & démonstrations

Le code source d'EasyMed et des projets ci-dessus est **privé** — c'est mon propre travail. Je suis disponible pour une démonstration en direct ou une présentation de l'architecture et du code lors d'un entretien ou sur demande.

Toutes les captures ci-dessus utilisent uniquement des données de démonstration fictives.

---

**Ouvert aux opportunités en pédiatrie / néonatologie ainsi qu'en HealthTech, ingénierie IA et développement logiciel médical.**
