# Portfolio — Développeur Web Full-Stack

Portfolio personnel réalisé avec **React, Vite et CSS personnalisé** dans le cadre du **Codecamp PrimeTek Academy**. Il présente mon profil de développeur web, mes compétences et trois projets : **Quizzy**, **TaskFlow** et **SmartResto**.

L'identité graphique **Dark Tech Premium** s'appuie sur un fond bleu nuit, des accents bleu clair, des composants réutilisables et une mise en page adaptée aux écrans mobiles et aux ordinateurs.

## Liens du projet

| Ressource | Lien |
|---|---|
| **Site déployé** | [Portfolio sur Vercel](https://portfolio-roan-seven-45.vercel.app/) |
| **Code source** | [GitHub — ir-kel/portfolio](https://github.com/ir-kel/portfolio) |
| **Maquette Figma** | [Portfolio — Full-Stack Developer](https://www.figma.com/design/XPi1FEyEbZ5XjfORBNOwWx/Portfolio-%E2%80%94-Full-Stack-Developer) |
| **Maquette desktop (1440 px)** | [Page Desktop](https://www.figma.com/design/XPi1FEyEbZ5XjfORBNOwWx/Portfolio-%E2%80%94-Full-Stack-Developer?node-id=44-2) |
| **Maquette mobile (390 px)** | [Page Mobile](https://www.figma.com/design/XPi1FEyEbZ5XjfORBNOwWx/Portfolio-%E2%80%94-Full-Stack-Developer?node-id=44-103) |

> La maquette et le site ont été réalisés ; la validation formelle du prototype par le formateur doit être confirmée séparément.

## Pourquoi React ?

J'ai choisi **React** pour concevoir une interface structurée en composants réutilisables. **Vite** fournit un environnement de développement rapide et une commande de compilation pour la production. Le **CSS personnalisé** me permet de traduire mon identité visuelle sans importer de modèle de portfolio prêt à l'emploi.

### Technologies

- **Interface** : React, JSX, JavaScript et CSS responsive.
- **Outils** : Vite, npm, Git, GitHub, Figma et Vercel.
- **Icônes** : Lucide React.
- **Qualité** : structure sémantique, liens de navigation internes, états de focus et audits Lighthouse.

## Sections du portfolio

1. **Accueil** : présentation, positionnement et appels à l'action.
2. **À propos** : profil et démarche professionnelle.
3. **Compétences** : technologies organisées par domaines.
4. **Projets** : Quizzy, TaskFlow et SmartResto.
5. **Parcours** : formation Codecamp PrimeTek Academy et progression.
6. **Contact** : e-mail, GitHub, LinkedIn et WhatsApp, selon les coordonnées renseignées.
7. **Pied de page** : navigation et informations de bas de page.

## Mes projets

### Quizzy — Projet collectif en JavaScript natif

Application de quiz développée en équipe. **Ma contribution personnelle** concerne l'éditeur de questions : validation des saisies, stockage dans `localStorage`, gestion des questions personnalisées, synchronisation avec la banque de questions, et import/export JSON.

- Technologies : HTML5, CSS3, JavaScript, LocalStorage.
- [Dépôt GitHub Quizzy](https://github.com/shammah-lab/Quizzy-Application-PrimeTek-26)
- Démonstration en ligne : non renseignée.

### TaskFlow — Projet individuel React

Application pédagogique de gestion de projets et de tâches. Elle comprend une connexion simulée, les opérations CRUD, les recherches et filtres, les statuts des tâches et un tableau de bord de progression. L'API REST de développement est simulée avec **JSON Server** : cette API locale ne fonctionne pas automatiquement sur Vercel.

- Technologies : React, Vite, React Router, JSON Server.
- [Dépôt GitHub TaskFlow](https://github.com/ir-kel/taskflow-react)
- Démonstration en ligne : à ajouter uniquement après déploiement et vérification de l'API.

### SmartResto — Projet collectif Nuxt

Système pédagogique de gestion de restaurant développé en équipe. Le périmètre de mon module est **Factures & Paiements** : génération de factures, calcul des montants, suivi des règlements et du reste à payer. La réalisation exacte de chaque fonctionnalité du module doit être vérifiée dans le dépôt de l'équipe.

- Technologies : Nuxt, Vue, Tailwind CSS, JSON Server.
- [Dépôt GitHub SmartResto](https://github.com/traorenfamory095-star/smartresto)
- Démonstration en ligne : non renseignée.

> **Captures à fournir** : remplacer dans `public/` les trois illustrations temporaires `project-quizzy.svg`, `project-taskflow.svg` et `project-smartresto.svg` par de vraies captures des applications, et actualiser les chemins d'images dans `src/data/portfolio.js`.

## Démarrage en local

**Prérequis :** Node.js compatible avec Vite 7 et npm.

```bash
git clone https://github.com/ir-kel/portfolio.git
cd portfolio
npm install
npm run dev
```

Ouvrir l'URL locale indiquée par Vite (en général `http://localhost:5173/`).

Pour tester la compilation de production :

```bash
npm run build
npm run preview
```

Le dossier `dist/` contient le résultat compilé.

## Organisation du code

```text
portfolio/
├── public/                 # Illustrations et fichiers statiques
├── src/
│   ├── components/
│   │   ├── Header.jsx      # Navigation et menu mobile
│   │   └── ProjectCard.jsx # Fiche projet réutilisable
│   ├── data/
│   │   └── portfolio.js    # Profil, compétences, projets, parcours
│   ├── App.jsx             # Sections principales
│   ├── main.jsx            # Entrée React
│   └── styles.css          # Styles et adaptation responsive
├── index.html
├── package.json
└── vite.config.js
```

## Démarche Figma → React

Le travail de conception est organisé dans Figma en cinq pages : **Inspirations**, **Style Guide**, **Components**, **Desktop** et **Mobile**. Une palette cohérente, des styles typographiques et des composants réutilisables ont servi de base au développement React.

### Comparaison maquette / site

| Élément | Référence Figma | Implémentation React | Statut de contrôle |
|---|---|---|---|
| En-tête et navigation | Desktop / Mobile | `Header.jsx` | Navigation présente ; comportement mobile à revoir manuellement |
| Accueil | Desktop / Mobile | Section `#accueil` | Structure et identité graphique proches ; contrôle visuel final à confirmer |
| À propos | Desktop / Mobile | Section `#apropos` | Section présente ; illustration personnelle à remplacer par une photo si disponible |
| Compétences | Desktop / Mobile | Section `#competences` | Cartes et technologies présentes |
| Projets | Desktop / Mobile | Section `#projets` et `ProjectCard.jsx` | Descriptions et liens GitHub ajoutés ; vraies captures manquantes |
| Parcours | Desktop / Mobile | Section `#parcours` | Section présente |
| Contact | Desktop / Mobile | Section `#contact` | Coordonnées renseignées ; liens à vérifier individuellement |
| Pied de page | Desktop / Mobile | Composant Footer dans `App.jsx` | Section présente |

**Preuve visuelle attendue pour l'évaluation** : joindre dans `docs/` une capture de la maquette Desktop, une capture de la maquette Mobile, et leurs équivalents depuis le site React. Les liens vers les frames ne remplacent pas les captures demandées si le formateur les exige.

### Écarts et justifications

| Écart ou limite | Justification / action |
|---|---|
| Illustrations temporaires des trois projets | À remplacer par des captures réelles, sans inventer d'écran. |
| Aperçu Figma et site pas nécessairement identiques au pixel près | Figma sert de référence ; la mise en page React reste responsive, ce qui modifie les espacements selon la largeur. Contrôle final nécessaire. |
| Liens « Démo » absents pour certains projets | Aucun déploiement public fonctionnel n'a encore été confirmé ; un lien inexistant ne doit pas être affiché. |
| Validation du prototype Figma | Doit être demandée et confirmée auprès du formateur. |

## Défi personnel et accessibilité

J'ai mis en place une **navigation mobile pilotée par l'état React**. Le menu est commandé par un bouton comportant `aria-label`, `aria-expanded` et `aria-controls`; il peut être fermé par la touche **Échap** et après le choix d'une rubrique. Le site propose également un lien d'accès direct au contenu.

> Pour le présenter comme *défi personnel* du TP, je dois confirmer qu'il s'agit bien d'une fonctionnalité nouvelle pour moi et pouvoir expliquer son fonctionnement lors de la soutenance.

## Qualité — Lighthouse / PageSpeed Insights

Mesures partagées le **24 novembre 2026**, sur le portfolio hébergé par Vercel :

| Indicateur | Objectif TP | Mobile | Ordinateur |
|---|---:|---:|---:|
| Performance | ≥ 85 | **98** | **100** |
| Accessibilité | ≥ 90 | **96** | **96** |
| Bonnes pratiques | ≥ 90 | **100** | **100** |
| SEO | ≥ 90 | **100** | **100** |

**Les quatre objectifs sont atteints dans les deux profils.** Les scores représentent un audit ponctuel ; ils peuvent évoluer lors des prochains déploiements.

- [Relancer l'audit PageSpeed Insights](https://pagespeed.web.dev/analysis?url=https%3A%2F%2Fportfolio-roan-seven-45.vercel.app%2F)
- **Preuves à joindre** : placer les captures `docs/lighthouse-mobile.png` et `docs/lighthouse-desktop.png` puis intégrer ces images dans ce README :

```markdown
![Lighthouse mobile](docs/lighthouse-mobile.png)
![Lighthouse ordinateur](docs/lighthouse-desktop.png)
```

## Déploiement

Le dépôt GitHub est connecté à **Vercel**. Les changements poussés sur la branche `main` déclenchent normalement un nouveau déploiement automatique.

- Framework : **Vite**.
- Commande de compilation : `npm run build`.
- Répertoire de sortie : `dist`.
- Site : https://portfolio-roan-seven-45.vercel.app/.

## Points encore à finaliser pour le TP

- [ ] Remplacer les illustrations provisoires par trois captures réelles.
- [ ] Vérifier les URL GitHub, LinkedIn, WhatsApp et e-mail depuis le site en ligne.
- [ ] Vérifier l'ergonomie mobile et la correspondance Figma / React.
- [ ] Ajouter les captures de comparaison et les rapports Lighthouse au dépôt.
- [ ] Obtenir et documenter la validation du formateur pour la maquette/prototype.
- [ ] Confirmer le défi personnel réellement nouveau pour l'auteur.
- [ ] Conserver un historique de commits authentiques ; l'énoncé attend au moins 15 commits répartis dans le projet.
- [ ] Préparer une présentation orale de cinq minutes avec démonstration du site.

---

**Projet individuel — Codecamp PrimeTek Academy · 2026**
