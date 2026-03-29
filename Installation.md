📥 Page 2 — Installation

Prérequis
- Node.js version 14 ou supérieure  
- npm installé  
- Accès à GitHub Packages (public ou authentifié selon configuration)

Configuration du registre
GitHub Packages nécessite une configuration spécifique dans .npmrc.

Créer ou modifier le fichier .npmrc dans votre projet :

`
@teremuhamblin:registry=https://npm.pkg.github.com
`

Installation du package
Une fois le registre configuré :

`bash
npm install @teremuhamblin/start.npm
`

Vérification de l’installation
Créer un fichier test.js :

`js
const pkg = require("@teremuhamblin/start.npm");
console.log(pkg.hello());
`

Exécuter :

`bash
node test.js
`

Vous devriez voir :

`
Hello, World!
`

Dépannage
- Erreur 401 → vérifier l’authentification GitHub  
- Cannot find module → vérifier .npmrc  
- Unexpected token → vérifier la version de Node.js  

---

Navigation :  
⬅️ Accueil | ➡️ Guide d’utilisation

---