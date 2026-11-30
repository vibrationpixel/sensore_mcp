# Sensore, pour Claude

Le connecteur officiel de [Sensore](https://www.sensore.io) : vos skills,
utilisables directement dans Claude.

```bash
claude plugin marketplace add vibrationpixel/sensore_mcp
claude plugin install sensore@sensore
```

## Ce dépôt ne contient aucun code

C'est volontaire, et c'est la seule chose à savoir en l'ouvrant.

```
.claude-plugin/marketplace.json    le catalogue, une entrée
sensore/
  .claude-plugin/plugin.json       le manifeste : une adresse, rien d'autre
  assets/logo.png                  le logo
  README.md                        ce que le plugin fait
  LICENSE
```

Un plugin qui déclare un serveur MCP distant n'embarque rien : il dit où est le
serveur, et c'est tout. Le code de Sensore, lui, vit ailleurs et n'a aucune
raison d'être public pour que ce connecteur fonctionne.

## Ce que le connecteur fait

Il branche votre skillothèque Sensore sur Claude. Une fois connecté, demandez
quels skills vous avez, faites-en charger un, et posez votre question : le
savoir de l'expert entre dans la conversation.

Quatre outils, tous en **lecture seule** :

| Outil | Ce qu'il fait |
| --- | --- |
| `mes_skills` | la liste de ce que votre compte a installé |
| `charger_skill` | le contenu d'un skill, dans votre version |
| `search` | une recherche dans vos skills et dans le catalogue |
| `fetch` | la lecture d'un skill trouvé par `search` |

Il ne lit rien d'autre : ni vos fichiers, ni vos autres comptes. Il n'écrit
jamais.

Et, depuis l'extension officielle `io.modelcontextprotocol/skills`, vos skills
n'arrivent plus seulement comme du texte rendu par un outil : ils arrivent comme
de **vrais skills**, avec leur `SKILL.md`, leur frontmatter et leurs annexes.
Claude les voit dans sa liste de skills, n'ouvre une annexe qu'au moment où elle
lui sert, et recalcule la taille et l'empreinte SHA-256 de chaque fichier avant
de s'en servir. Les quatre outils restent là pour les clients qui ne connaissent
pas encore l'extension.

## L'authentification

La connexion passe par une page Sensore où vous vous identifiez. Claude ne voit
jamais votre mot de passe, et vous coupez l'accès quand vous voulez depuis votre
compte, onglet Connexions.

Claude Code, qui ne sait pas ouvrir cette page, utilise une clé que vous créez
au même endroit.

## Un problème ?

Ce dépôt est un **miroir** : il est recopié depuis le projet Sensore à chaque
publication, et une modification faite ici serait écrasée au prochain passage.

Pour signaler quelque chose, écrivez depuis votre compte sur
[www.sensore.io](https://www.sensore.io), onglet Connexions. Les problèmes de
connexion s'y règlent mieux qu'ici : ils tiennent presque toujours au compte,
pas au manifeste.

## Le mode d'emploi

Tout est sur [www.sensore.io](https://www.sensore.io), onglet Connexions de
votre compte : l'adresse à coller, et la marche à suivre pour claude.ai, Claude
Desktop, Claude Code et ChatGPT.
