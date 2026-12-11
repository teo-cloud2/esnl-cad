# ESNL-CAD
ESNL-CAD (Container Administration & Deployment) est une application web qui aide à écrire, comprendre et vérifier des commandes et des fichiers Docker.

Application web pédagogique qui aide à écrire, comprendre et vérifier des commandes et des fichiers Docker. Elle ne lance rien sur la machine de l'utilisateur : elle produit un texte (une commande, un diagnostic) que l'on copie ensuite pour l'utiliser avec Docker sur son poste.

L'application contient trois outils.

| Outil | Page | Rôle |
|---|---|---|
| Générateur de commande `docker run` | `docker-run.html` | Construit la commande en direct à partir des options choisies (image, ports, volumes, variables, redémarrage, réseau) et explique chaque élément. |
| Décodeur de nom d'image | `nom-image.html` | Décompose un nom d'image en registre, espace de noms, dépôt, étiquette et empreinte, en montrant les valeurs que Docker ajoute implicitement. |
| Vérificateur de Dockerfile | `dockerfile.html` | Signale les erreurs et les mauvaises pratiques courantes d'un Dockerfile, ligne par ligne. |

Les couleurs du bandeau et du pied de page (bleu `#254061`, orange `#eb6a07`) reprennent celles des modèles de présentation de l'ESNL. Elles sont définies au début de `src/css/style.css`.

C'est un site statique : du HTML, du CSS et du JavaScript, sans framework ni étape de compilation. En production, il est servi par un serveur Nginx dans un conteneur.

---
# Prérequis
---

| Outil | Version | Utilité |
|---|---|---|
| Docker (Docker Desktop sous Windows 11, ou Docker Engine sous WSL2/Ubuntu) | avec Docker Compose v2 (commande `docker compose`) | Construire l'image et lancer l'application. |
| Node.js | 22.13 ou plus récente (24 recommandée) | Lancer les tests automatisés. Facultatif : les tests peuvent aussi être lancés dans un conteneur (voir plus bas). |
| Un navigateur web | version récente | Utiliser l'application. |

---
# Structure du projet
---

```
esnl-cad/
├── .github/
│   └── workflows/
│       └── ci-cd.yml                 pipeline CI/CD : intégration, image, déploiement
├── src/                              code de l'application (seul dossier copié dans l'image)
│   ├── index.html                    page d'accueil
│   ├── docker-run.html               page de l'outil 1
│   ├── nom-image.html                page de l'outil 2
│   ├── dockerfile.html               page de l'outil 3
│   ├── favicon.svg                   icône de l'onglet
│   ├── img/
│   │   ├── logo-esnl.png             logo de l'école (bandeau)
│   │   └── logo-trentindev.png       logo trentinDev (pied de page)
│   ├── css/
│   │   └── style.css                 mise en page commune
│   └── js/
│       ├── outils/                   logique de chaque outil, sans affichage
│       │   ├── docker-run.js
│       │   ├── nom-image.js
│       │   └── dockerfile.js
│       └── pages/                    lien entre la logique et la page HTML
│           ├── docker-run-page.js
│           ├── nom-image-page.js
│           └── dockerfile-page.js
├── tests/                            tests automatisés, un fichier par outil
│   ├── docker-run.test.js
│   ├── nom-image.test.js
│   └── dockerfile.test.js
├── Dockerfile                        recette de l'image de production
├── compose.yaml                      lancement local de l'application
├── deploy.sh                         déploiement : télécharge l'image, relance le conteneur, vérifie sa santé
├── .env.example                      modèle du fichier .env (port, image, étiquette), à copier sans secret
├── .dockerignore                     fichiers exclus de la construction de l'image
├── .gitignore                        fichiers exclus du dépôt Git (dont .env)
├── eslint.config.js                  règles de qualité du code, appliquées par npm run lint
├── package.json                      nom, version et commandes (lint, test)
├── package-lock.json                 versions exactes des dépendances, lues par npm ci
└── README.md
```

La séparation entre `js/outils/` et `js/pages/` est volontaire. Les fichiers de `js/outils/` ne contiennent que des calculs : ils reçoivent des données et renvoient un résultat, sans toucher à la page. C'est ce qui permet de les tester automatiquement, sans navigateur.

---
# Lancer l'application
---

## Avec Docker (méthode de production)

▶️ Se placer dans le dossier du projet, puis construire l'image et démarrer le conteneur :

```bash
docker compose up -d --build
```

▶️ Vérifier l'état du conteneur :

```bash
docker compose ps
cp .env.example .env
```

Le fichier `.env` n'est pas versionné (il est dans `.gitignore`). Ne mets aucun secret dans `.env.example`, qui, lui, est publié.

| Variable | Rôle | Valeur par défaut |
|---|---|---|
| `ESNL_CAD_IMAGE` | Nom de l'image, sans l'étiquette (par exemple `ghcr.io/compte/esnl-cad`) | `esnl-cad` |
| `ESNL_CAD_TAG` | Étiquette de l'image (par exemple `local` ou `sha-ba7d2d1`) | `local` |
| `ESNL_CAD_PORT` | Port de la machine sur lequel l'application est publiée | `8080` |

Si une variable est absente de `.env`, Compose utilise la valeur par défaut du tableau. Une variable déjà définie dans le shell l'emporte sur `.env`.

La colonne `STATUS` doit afficher `healthy` au bout de quelques secondes : cela signifie que le contrôle de santé défini dans le `Dockerfile` a vérifié que la page répond.

▶️ Ouvrir http://localhost:8080 dans un navigateur.

▶️ Arrêter et supprimer le conteneur :

```bash
docker compose down
```

## Sans Docker (pour un essai rapide)

▶️ Ouvrir le fichier `src/index.html` directement dans un navigateur, par un double-clic.

Toutes les fonctions sont disponibles, mais le bouton de copie utilise une méthode de repli, car les navigateurs limitent l'accès au presse-papiers pour les pages ouvertes depuis un fichier.

---
# Lancer les tests
---

Les tests vérifient la logique des trois outils (35 tests au total). Ils doivent tous réussir avant toute mise en production.

▶️ Avec Node.js installé sur la machine :

```bash
npm test
npm run lint
```
Les tests sont aussi exécutés à chaque construction de l'image.

▶️ Sans Node.js, dans un conteneur temporaire :

```bash
docker run --rm -v "$PWD":/app -w /app node:24-alpine npm test
```

Le résumé final contient notamment les lignes suivantes. Les tests ont réussi quand la ligne `fail` vaut 0 :

```
ℹ tests 33
ℹ pass 33
ℹ fail 0
```

Le fichier `tests/dockerfile.test.js` contient un test particulier : il applique le vérificateur au `Dockerfile` du projet lui-même. Si une modification du `Dockerfile` introduit une mauvaise pratique, ce test échoue.

---
# Image de production
---

Le `Dockerfile` part de l'image `nginxinc/nginx-unprivileged:1.30-alpine`, la variante de l'image Nginx officielle qui fonctionne sans droits d'administrateur. Les points à retenir :
## Image de production

Le `Dockerfile` construit l'image en deux étapes (build multi-étapes). Seule la seconde est conservée dans l'image finale.

**Étape 1 : vérification (Node.js).** Elle part d'une image Node.js, installe les dépendances avec `npm ci`, copie le code et les tests, puis exécute `npm test`. Si un test échoue, la construction s'arrête et aucune image n'est produite. C'est pourquoi les tests sont aussi exécutés à chaque construction de l'image.

**Étape 2 : exécution (nginx).** Elle part d'une image nginx, copie uniquement le dossier `src/` vers le dossier servi par nginx, puis démarre le serveur. Node.js, `node_modules`, les tests et les outils de développement n'y sont pas : l'image finale est plus légère.

### Rôle de l'instruction `USER 101`

Elle permet de respecter le principe du moindre privilège. En utilisant cet utilisateur pour lancer le conteneur, on ne lui donne pas de droits supplémentaires pour modifier le contenu du site. Cela évite d'utiliser l'utilisateur root, qui aurait tous les droits.

### Rôle du fichier `.dockerignore`

Il permet de préciser les fichiers à ne pas mettre dans l'image, et donc de l'alléger. Il évite aussi l'accès à d'anciennes versions de contenu sensible (par exemple l'historique `.git` ou un fichier `.env`).

| Élément | Valeur | Raison |
|---|---|---|
| Image de base | `nginxinc/nginx-unprivileged:1.30-alpine` | Version précise de Nginx, variante légère (Alpine). |
| Contenu copié | dossier `src/` uniquement | Les tests et la documentation ne vont pas en production. |
| Utilisateur | `101` (utilisateur `nginx`) | Le conteneur ne tourne pas en root. |
| Port exposé | `8080` | Port d'écoute configuré par l'image de base, à la place du port 80 habituel de Nginx. |
| Contrôle de santé | requête sur `http://127.0.0.1:8080/` toutes les 30 secondes | Docker sait si l'application répond, et pas seulement si le conteneur tourne. |

▶️ Construire l'image seule, sans la lancer :

```bash
docker build -t esnl-cad:1.0.0 .
```

▶️ Lancer l'image sans Docker Compose :

```bash
docker run -d --name esnl-cad -p 8080:8080 esnl-cad:1.0.0
```
### Construction

```bash
docker build -t esnl-cad:1.0.0 .
```

La commande reste valable. Elle exécute les tests pendant la première étape du `Dockerfile` et échoue si l'un d'eux échoue : aucune image n'est alors produite, ce qui empêche de publier une version dont les tests ne passent pas.
---
# Ajouter un outil
---

Chaque outil suit la même organisation en quatre fichiers. Pour ajouter un outil nommé par exemple `mon-outil` :

| Fichier | Rôle |
|---|---|
| `src/js/outils/mon-outil.js` | La logique, sur le modèle de `nom-image.js` : une fonction qui reçoit la saisie et renvoie un résultat. |
| `tests/mon-outil.test.js` | Les tests de cette logique, sur le modèle de `nom-image.test.js`. |
| `src/mon-outil.html` | La page, sur le modèle de `nom-image.html`, qui charge les deux scripts ci-dessous. |
| `src/js/pages/mon-outil-page.js` | La lecture des champs de la page et l'affichage du résultat. |

Il faut ensuite ajouter le lien vers la nouvelle page dans le menu de chaque fichier HTML, et une carte sur la page d'accueil `src/index.html`.
---
# Pipeline CI/CD
---
Le pipeline est décrit dans `.github/workflows/ci-cd.yml` et s'exécute avec GitHub Actions.
## Déclenchement
| Événement | Jobs exécutés |
|---|---|
| Push sur `main` | Intégration, Image (avec publication), Déploiement |
| Pull request vers `main` | Intégration, Image (sans publication) |
## Jobs
| Job | Étapes | Condition |
|---|---|---|
| Intégration | installation des dépendances (`npm ci`), lint (`npm run lint`), tests (`npm
test`) | toujours |
| Image | construction de l'image multistage, analyse des vulnérabilités avec Trivy (rapport
non bloquant sur les niveaux CRITICAL et HIGH), publication sur GitHub Container Registry |
après la réussite d'Intégration ; publication sur push uniquement |
| Déploiement | exécution de `deploy.sh` : téléchargement de l'image, lancement du
conteneur, attente de l'état `healthy`, vérification de la page d'accueil | après la
réussite d'Image, sur push uniquement |
Chaque job ne démarre que si le précédent a réussi : une erreur de lint, un test en échec ou
une image qui ne se construit pas empêchent la publication et le déploiement.
## Image publiée
L'image est publiée sous le nom `ghcr.io/compte/esnl-cad`, avec l'étiquette `sha-` suivie
des 7 premiers caractères du commit qui l'a produite. Les versions publiées sont visibles
dans la rubrique « Packages » du dépôt.
## Secrets nécessaires
| Secret | Contenu | Utilisé par |
|---|---|---|
| `GHCR_TOKEN` | jeton personnel GitHub (classic) avec la seule portée `read:packages` |
`deploy.sh`, pour télécharger l'image |
Le job Image publie avec le jeton automatique `GITHUB_TOKEN`, qui ne demande aucune
configuration.
## Déployer à la main
▶️ Depuis le dossier du projet, avec Docker et le jeton :
```bash
export GHCR_USER=teo-cloud2
read -rs GHCR_TOKEN
export GHCR_TOKEN
bash deploy.sh ghcr.io/teo-cloud2/esnl-cad sha-ba7d2d1
```
Le script s'arrête avec un code d'erreur si le conteneur n'atteint pas l'état `healthy` ou
si la page d'accueil ne répond pas.
