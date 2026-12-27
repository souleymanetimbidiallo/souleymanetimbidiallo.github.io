# 🌐 Souleymane Diallo

Bienvenue sur le repo de mon **portfolio en ligne**.  
Il présente mon **parcours académique et professionnel**, mes **compétences** et une sélection de **projets**.

👉 [Voir le portfolio en ligne](https://souleymanetimbidiallo.github.io/)

---

## 👨‍💻 À propos de moi

Je suis **ingénieur logiciel full-stack**, basé à **Columbus (Ohio, USA)**, ouvert aux postes en remote, hybride ou sur site.  
Au quotidien : **Java / Spring Boot / Angular**, de l'API REST à l'interface. Dans mes projets personnels : **PHP / Laravel / Symfony**.

---

## 🏢 Expériences récentes

- **Ingénieur logiciel** – Inetum, Rennes *(2023 – Présent)*  
  Contribution à la plateforme nationale française de gestion des infractions routières, nom interne PHENIX (Java, Spring, Angular, Oracle, MariaDB, Elasticsearch, Docker, GitLab CI/CD).

- **Ingénieur logiciel** – Capgemini, Nantes *(2021 – 2023)*  
  Missions : StaffingCGN (Java, Spring Boot, Angular), Les Bons Clics (PHP, Symfony, Twig), DPGT (Drupal 9, PHP, Symfony Components) et DIE / Immosonnic (PHP, Symfony, Drupal).

- **Développeur Web Freelance** – Pellel Consulting *(2020, 2022)*  
  Projet PellelCall : application de visioconférence (Django, Bootstrap).

---

## 🎓 Formations

- **Master MIAGE** – Université de Rennes *(2021 – 2023)* – Mention Bien  
- **Licence MIAGE** – Université de Rennes *(2019 – 2021)* – Mention Bien  
- **Licence Génie Informatique** – Université de Conakry *(2016 – 2019)* – Mention Très Bien  

---

## 🛠️ Compétences

**Au quotidien** : Java, Spring Boot, Angular, TypeScript, API REST, Oracle, MariaDB, Elasticsearch  
**Aussi dans mes projets** : PHP (Laravel, Symfony, Drupal), Python, Flutter  
**Outils** : Docker, Git, GitLab CI/CD, GitHub Actions, Jira

---

## 📂 Projets sélectionnés

- **GN Exams 2026** : analyse et visualisation des résultats des examens nationaux guinéens 2026 (BAC, BEPC, CEE)
- **API Guinée Geo** : API open-source de données géographiques sur la Guinée
- **KAGLOB ERP** : ERP modulaire de gestion de flotte et de location de véhicules (Laravel)
- **Yiidein** : plateforme SaaS multi-domaines de prise de rendez-vous
- **Guinea Roads** : application mobile pour le transport en commun (Flutter)
- **Soodou Shop** : boutique high-tech en PHP natif, avec paiement Stripe et tableau de bord des ventes
- **Timbi-Madina** : site patrimonial bilingue sur une sous-préfecture du Fouta-Djalon (Next.js)

Archives : Gui-Plus, CitoyKaidi (premiers projets, 2019-2020).

*(Détails disponibles dans le portfolio)*

---
📬 Contact

Portfolio : souleymanetimbidiallo.github.io

Email : souleymanetimbidiallo@gmail.com

LinkedIn : linkedin.com/in/souleymanetimbidiallo

GitHub : github.com/souleymanetimbidiallo

Twitter : twitter.com/SouleymaneTm

---

## ⚙️ Développement

```bash
npm ci
npm start            # serveur de dev
npm test             # tests unitaires (Vitest + Chromium)
                     # 1re fois : npx playwright install chromium
npm run build        # build de prod + prerendering des pages dans docs/
```

Le déploiement est automatique : chaque push sur `master` lance le workflow GitHub Actions
(`.github/workflows/deploy.yml`) qui teste, construit et publie le site sur GitHub Pages.
