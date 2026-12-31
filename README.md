# WatYouFace — Frontend

Interface web React de **WatYouFace**, une application sociale qui réunit un fil de publications, une messagerie privée et une marketplace. Projet présenté dans le cadre du titre professionnel Concepteur développeur d’applications (CDA, RNCP niveau 6).

[Backend Spring Boot](https://github.com/kanga-prog/watyouface-backend) · [Dossier projet RNCP](https://github.com/kanga-prog/watyouface-backend/blob/main/docs/rncp/19_DOSSIER_PROJET_FINAL.md) · [Portfolio Brice Kanga](https://github.com/kanga-prog)

## Aperçu

Les [captures UI archivées dans le dossier RNCP](https://github.com/kanga-prog/watyouface-backend/tree/main/docs/rncp/evidence/frontend) illustrent les écrans du fil, du chat, du profil et de la marketplace sur ordinateur et mobile. Elles ne constituent pas une vérification de l’état de production actuel.

## Fonctionnalités

- Fil social : publications, images, commentaires et mentions J’aime.
- Messagerie privée : gestion des conversations, affichage des messages et échanges en temps réel.
- Marketplace : annonces, demandes d’achat, suivi des états de vente et paiement de démonstration (sans transaction bancaire réelle).
- Profil : avatar, informations personnelles, changement de mot de passe, export et suppression de compte.
- Administration : interfaces de modération et opérations autorisées sur les crédits de démonstration.
- Pages d’inscription, de connexion, de contrat et d’informations légales.

## Stack

React 19 · JavaScript ES modules · Vite 7 · React Router 7 · Tailwind CSS 4 · Radix UI · SockJS / STOMP · Vitest / Testing Library · ESLint · GitHub Actions.

## Architecture

```mermaid
flowchart TD
    B["Navigateur"] --> R["React Router"]
    R --> P["Pages et layout"]
    P --> C["Composants UI"]
    C --> A["Client API REST centralisé"]
    C --> W["Client SockJS / STOMP"]
    A --> BE["Backend Spring Boot"]
    W --> BE
    BE --> DB[("PostgreSQL")]
```

| Emplacement | Rôle |
| --- | --- |
| [`src/App.jsx`](src/App.jsx) | Définition des routes |
| [`src/pages/`](src/pages/) | Écrans fonctionnels |
| [`src/components/`](src/components/) | Composants UI et métier réutilisables |
| [`src/layout/`](src/layout/) | Structure commune |
| [`src/utils/api.js`](src/utils/api.js) | Appels HTTP, cookies, CSRF et erreurs |
| [`src/utils/chatApi.js`](src/utils/chatApi.js) | Connexion temps réel STOMP |
| [`src/test/`](src/test/) | Configuration des tests |

Routes principales : `/`, `/marketplace`, `/messages`, `/profile`, `/admin`, `/contract`, `/login` et `/register`. Les pages légales sont sous `/legal/`.

## Démarrage local

Prérequis : Node.js 22 (version du workflow), npm, Git et le backend WatYouFace démarré localement.

```bash
git clone https://github.com/kanga-prog/watyouface-frontend.git
cd watyouface-frontend
npm ci
cp .env.example .env.local
```

Pour le backend en profil `local` (PostgreSQL, port 8080), renseigner :

```dotenv
VITE_API_BASE=http://localhost:8080
VITE_WS_URL=http://localhost:8080/ws
```

Pour le profil backend `dev` (H2, port 8081), remplacer les deux ports par 8081. Le client et le serveur doivent utiliser des origines locales compatibles ; voir [le README backend](https://github.com/kanga-prog/watyouface-backend).

```bash
npm run dev
```

Ouvrir l’URL locale affichée par Vite (habituellement `http://localhost:5173`). Les variables `VITE_*` sont exposées au navigateur : aucun secret ni jeton privé ne doit y figurer.

## Sécurité intégrée

- Les requêtes API centralisent `credentials: include` pour la session via cookie HttpOnly gérée par le backend.
- Les mutations récupèrent le jeton CSRF auprès du serveur et transmettent l’en-tête `X-XSRF-TOKEN`.
- Les mutations sont sérialisées pour éviter de réutiliser un jeton CSRF après rotation.
- Le chat utilise le handshake SockJS associé à la session ; le backend vérifie l’appartenance aux conversations et les autorisations.
- Les contrôles affichés dans l’interface complètent, mais ne remplacent jamais, les contrôles d’accès côté serveur.

Les tests de composants incluent des scénarios de connexion, d’inscription, de chat, de marketplace, de profil et d’administration. Les [preuves de sécurité RNCP](https://github.com/kanga-prog/watyouface-backend/tree/main/docs/rncp/evidence/security) distinguent les vérifications réalisées des limites restantes.

## Tests et build

```bash
npm test          # Vitest (exécution unique)
npm run lint      # ESLint
npm run build     # génération de dist/
npm run preview   # prévisualisation locale du build
```

Le [run GitHub Actions du 21 octobre 2026](https://github.com/kanga-prog/watyouface-frontend/actions/runs/39624583478) est enregistré comme réussi. Il s’agit d’une preuve historique, pas d’un nouveau résultat de test.

## CI/CD et déploiement

Le [workflow Frontend CI/CD](.github/workflows/frontend-cicd.yml) installe les dépendances avec `npm ci`, exécute les tests, construit le frontend avec les URLs de production configurées, vérifie les artefacts et publie le dossier `dist/` sur Hostinger via SSH/rsync. Les identifiants de déploiement sont gérés par GitHub Secrets.

Le fichier [`public/.htaccess`](public/.htaccess) permet le routage SPA côté hébergement. Le domaine `https://watyouface.com` figure dans le workflow ; sa disponibilité actuelle n’est pas attestée ici. Un push vers `main` peut déclencher le déploiement : réaliser les changements locaux sur une branche dédiée.

## Documentation et preuves

- [Dossier projet CDA](https://github.com/kanga-prog/watyouface-backend/tree/main/docs/rncp)
- [Recette frontend](https://github.com/kanga-prog/watyouface-backend/blob/main/docs/rncp/80_RECETTE_FRONTEND.md)
- [Captures de réalisation UI](https://github.com/kanga-prog/watyouface-backend/tree/main/docs/rncp/evidence/frontend)
- [Backend, règles métier et migrations](https://github.com/kanga-prog/watyouface-backend)

Projet de portfolio de [Brice Kanga](https://github.com/kanga-prog), développeur Full Stack orienté AppSec et DevSecOps.
