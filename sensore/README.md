# Sensore

Vos skills Sensore, utilisables directement dans Claude.

Sensore enregistre le savoir de gens qui savent quelque chose. Ils parlent, et
leur savoir devient un skill : un dossier de fichiers qu'un agent peut charger
pour répondre avec leurs mots plutôt qu'avec des généralités.

Ce plugin branche votre skillothèque sur Claude. Une fois connecté, demandez-lui
quels skills vous avez, faites-en charger un, et posez votre question. Le savoir
de l'expert entre dans la conversation, et les réponses s'appuient dessus.

## Ce qu'il apporte

- **Vos skills, sans rien installer.** Ils sont lus à la demande, pas copiés sur
  votre machine.
- **La version que vous utilisez.** Chaque skill de votre skillothèque est figé
  sur une version, ou suit son auteur si vous avez laissé la mise à jour
  automatique. Quand l'auteur publie, votre skill suit, sans que vous touchiez
  à votre configuration.
- **Le catalogue, cherchable.** Vous pouvez aussi chercher parmi les skills
  publiés que vous n'avez pas encore, et lire ceux qui sont gratuits.
- **De vrais skills, pas un long texte.** Le connecteur suit l'extension
  officielle `io.modelcontextprotocol/skills` : vos skills apparaissent dans
  Claude comme des skills, avec leur `SKILL.md`, leur frontmatter et leurs
  annexes, et Claude ne charge une annexe qu'au moment où elle lui sert. Chaque
  fichier est annoncé avec sa taille et son empreinte SHA-256, que Claude
  recalcule avant de s'en servir.

## Comment ça marche

Le plugin ne contient aucun code : il déclare un serveur MCP distant,
`https://www.sensore.io/mcp`, qui reconnaît votre compte Sensore et ne vous sert
que ce qui vous appartient. La connexion se fait par une page Sensore où vous
vous identifiez, et se coupe à tout moment depuis votre compte, onglet
Connexions.

Il faut un compte sur [sensore.io](https://www.sensore.io) et au moins un skill
obtenu depuis sa page publique.

## Ce qu'il ne fait pas

Il ne lit rien d'autre que vos skills. Pas vos fichiers, pas vos autres comptes,
pas vos moyens de paiement. Il n'écrit rien non plus : les quatre outils qu'il
expose sont en lecture seule, et déclarés comme tels.
