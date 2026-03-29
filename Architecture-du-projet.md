🏗️ Page 5 — Architecture du projet

Structure du repository

`
start.npm/
├── index.js
├── package.json
├── package-lock.json
└── .github/
    └── workflows/
        └── release-package.yml
`

Description des fichiers
- index.js : code source du module  
- package.json : métadonnées, scripts, configuration de publication  
- release-package.yml : workflow CI/CD  
- .npmrc (optionnel) : configuration du registre  

Choix techniques
- CommonJS pour compatibilité maximale  
- Aucune dépendance externe  
- Scripts npm standardisés  
- Publication automatisée via GitHub Actions  

---

Navigation :  
⬅️ Référence API | ➡️ Scripts npm

---