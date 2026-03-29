🧑‍💻 Page 3 — Guide d’utilisation

Importation du module
Le module utilise CommonJS :

`js
const { hello, greet, add } = require("@teremuhamblin/start.npm");
`

Utilisation des fonctions

Message simple
`js
console.log(hello());
`

Message personnalisé
`js
console.log(greet("Teremu"));
`

Addition
`js
console.log(add(5, 7));
`

Exemples d’intégration

Script Node.js
`js
const { hello } = require("@teremuhamblin/start.npm");
console.log("Message :", hello());
`

API Express
`js
const express = require("express");
const { greet } = require("@teremuhamblin/start.npm");

const app = express();

app.get("/", (req, res) => {
  res.send(greet("visiteur"));
});

app.listen(3000);
`

---

Navigation :  
⬅️ Installation | ➡️ Référence API

---