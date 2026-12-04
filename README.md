<div align="center">

<img src="docs/readme/banner.svg" alt="Audit — Find out what's holding your channel back" width="100%" />

<br />

<p>
  <img src="https://img.shields.io/badge/React-19-0F0F0F?style=for-the-badge&logo=react&logoColor=FF0033&labelColor=0F0F0F" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-8-0F0F0F?style=for-the-badge&logo=vite&logoColor=FF0033&labelColor=0F0F0F" alt="Vite 8" />
  <img src="https://img.shields.io/badge/FastAPI-Python-0F0F0F?style=for-the-badge&logo=fastapi&logoColor=FF0033&labelColor=0F0F0F" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Supabase-auth-0F0F0F?style=for-the-badge&logo=supabase&logoColor=FF0033&labelColor=0F0F0F" alt="Supabase" />
  <img src="https://img.shields.io/badge/YouTube-Data_API_v3-0F0F0F?style=for-the-badge&logo=youtube&logoColor=FF0033&labelColor=0F0F0F" alt="YouTube Data API v3" />
  <img src="https://img.shields.io/badge/Vercel-serverless-0F0F0F?style=for-the-badge&logo=vercel&logoColor=FF0033&labelColor=0F0F0F" alt="Vercel" />
</p>

<p>
  <b>Un audit gratuit et instantané de n'importe quelle chaîne YouTube.</b><br />
  <sub>Score sur 100 · 14 vérifications · graphique de performance · rapport écrit par IA (optionnel) · 5 langues</sub>
</p>

<p>
  <a href="https://audit-youtube.vercel.app"><b>🔗 audit-youtube.vercel.app</b></a>
</p>

<p>
  <a href="#-aperçu">Aperçu</a> &nbsp;·&nbsp;
  <a href="#-fonctionnalités">Fonctionnalités</a> &nbsp;·&nbsp;
  <a href="#-le-score">Score</a> &nbsp;·&nbsp;
  <a href="#️-architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#-démarrage">Démarrage</a> &nbsp;·&nbsp;
  <a href="#-déploiement">Déploiement</a> &nbsp;·&nbsp;
  <a href="#-crédits">Crédits</a>
</p>

</div>

<br />

## 🎬 Aperçu

<img src="docs/readme/desktop-home.jpg" alt="Accueil — Find out what's holding your channel back" width="100%" />

<table>
  <tr>
    <td width="50%"><img src="docs/readme/desktop-checks.jpg" alt="Les vérifications" /></td>
    <td width="50%"><img src="docs/readme/desktop-how.jpg" alt="Comment ça marche" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>LES VÉRIFICATIONS</b> · Ce que l'audit contrôle</sub></td>
    <td align="center"><sub><b>COMMENT ÇA MARCHE</b> · Une chaîne, un score, un plan</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/readme/desktop-plan.jpg" alt="Turn the score into a plan" /></td>
    <td width="50%"><img src="docs/readme/desktop-faq.jpg" alt="FAQ" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>DU SCORE AU PLAN</b> · Rapport et réécritures par IA</sub></td>
    <td align="center"><sub><b>FAQ</b> · Données, limites, confidentialité</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/readme/desktop-fr.jpg" alt="Version française" /></td>
    <td width="50%"><img src="docs/readme/desktop-guide.jpg" alt="Guide SEO prérendu" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>/fr</b> · Interface traduite en 5 langues</sub></td>
    <td align="center"><sub><b>GUIDES</b> · Pages prérendues pour le SEO</sub></td>
  </tr>
</table>

### 📱 Sur mobile

<img src="docs/readme/mobile.jpg" alt="Version mobile — accueil, sections, arabe RTL" width="100%" />

> [!NOTE]
> La carte « Channel health · 82 / B » de la bannière est un **exemple illustratif** : un vrai audit nécessite une clé YouTube Data API.

<br />

## ✨ Fonctionnalités

<table>
<tr>
<td width="50%" valign="top"><p><b>💯 Score sur 100, sans IA</b><br /><sub>14 règles déterministes dans <code>score.py</code> : même chaîne, même score. Aucun modèle requis pour le score, la checklist et le graphique.</sub></p><p><b>📈 Performance vs la médiane</b><br /><sub>Chaque vidéo est comparée à la médiane de la chaîne — les hits ressortent en rouge, les vidéos de moins de 14 jours sont exclues.</sub></p><p><b>🧠 Rapport écrit par IA</b><br /><sub>Optionnel : un plan d'action en Markdown, généré par le fournisseur de votre choix (Groq, Gemini, DeepSeek, Claude, Ollama).</sub></p><p><b>✍️ Réécriture de titres &amp; « About »</b><br /><sub>Propositions de titres plus cliquables et d'une description de chaîne optimisée, analyse vidéo par vidéo.</sub></p><p><b>🔍 Analyse de concurrents</b><br /><sub>Recherche de chaînes avec suggestions, audit de n'importe quelle chaîne publique par handle, URL ou ID.</sub></p></td>
<td width="50%" valign="top"><p><b>🔴 Abonnés en direct</b><br /><sub>Compteur rafraîchi en temps réel, et relevés quotidiens via un cron Vercel pour suivre l'évolution.</sub></p><p><b>👤 Comptes Supabase</b><br /><sub>Audits sauvegardés et historique. 20 vidéos analysées sans compte, jusqu'à 100 une fois connecté.</sub></p><p><b>🌍 5 langues</b><br /><sub>Anglais, français, espagnol (LatAm), portugais (BR) et arabe en RTL — avec un contrôle des clés i18n au build.</sub></p><p><b>🔎 SEO soigné</b><br /><sub>8 guides prérendus par langue, sitemap, hreflang, JSON-LD et image Open Graph générée.</sub></p><p><b>🔒 Données publiques uniquement</b><br /><sub>Aucune connexion à la chaîne auditée : pas d'accès YouTube Studio, rien à autoriser.</sub></p></td>
</tr>
</table>

<br />

## 💯 Le score

<img src="docs/readme/score.svg" alt="Répartition du score : 14 vérifications sur 100 points" width="100%" />

| Catégorie | Points | Vérifications (poids) |
| --- | :---: | --- |
| **Configuration de la chaîne** | 20 | bannière 5 · description « About » 7 · mots-clés 4 · handle 4 |
| **Métadonnées vidéo** | 36 | tags 10 · descriptions 10 · titres 7 · sous-titres 5 · HD 4 |
| **Habitudes de publication** | 18 | régularité 10 · récence 8 |
| **Performance** | 26 | taux de hits 10 · portée (vues / abonné) 8 · engagement 8 |

- **pass** = tous les points · **warn** = la moitié · **fail** = 0 · **skip** = retiré du dénominateur (donnée indisponible).
- Notes : **A** ≥ 90 · **B** ≥ 80 · **C** ≥ 70 · **D** ≥ 60 · **F** en dessous.

<details>
<summary><b>Ce que l'outil voit — et ce qu'il ne voit pas</b></summary>

<br />

| ✅ Visible (API publique) | ❌ Invisible (YouTube Studio uniquement) |
| --- | --- |
| Titres, descriptions, tags, sous-titres, qualité HD | Rétention d'audience |
| Vues, likes, commentaires, date de publication | Taux de clic (CTR) des miniatures |
| Bannière, « About », mots-clés, handle | Sources de trafic, revenus |
| Nombre d'abonnés | Données démographiques |

La performance est relative : une vidéo est un « hit » par rapport à la médiane **de la chaîne elle-même**, pas d'un standard global.

</details>

<br />

## 🏗️ Architecture

<img src="docs/readme/architecture.svg" alt="Architecture : React → FastAPI sur Vercel → YouTube API, LLM, Supabase" width="100%" />

| Endpoint | Rôle |
| --- | --- |
| `GET /api/health` | Vérifie que l'API et les clés sont configurées |
| `POST /api/audit` | Récupère la chaîne et ses vidéos, calcule le score et la checklist |
| `POST /api/report` | Rapport écrit par le LLM à partir de l'audit |
| `POST /api/analyse/video` | Analyse d'une vidéo précise |
| `POST /api/suggest/title` · `/api/suggest/about` | Réécriture de titre / description de chaîne |
| `GET /api/channels/search` | Recherche et suggestions de chaînes |
| `GET /api/subs/{id}` · `/api/live` | Abonnés en direct |
| `GET /api/cron/refresh` | Relevés quotidiens (cron Vercel, protégé par `CRON_SECRET`) |

### 🧠 Fournisseurs LLM

Un seul fichier connaît les fournisseurs : `api/llm.py`. On choisit avec `LLM_PROVIDER`.

| `LLM_PROVIDER` | Coût indicatif | Déployable | Remarque |
| --- | --- | :---: | --- |
| `groq` | gratuit (~1000 req/jour) | ✅ | recommandé par défaut |
| `gemini` | gratuit (~20 req/jour) | ✅ | quota gratuit faible |
| `deepseek` | ~0,001 $ / rapport | ✅ | très bon marché |
| `anthropic` | ~0,10–0,30 $ / rapport | ✅ | la meilleure qualité de rédaction |
| `ollama` | gratuit (local) | ❌ | tourne sur votre machine — Vercel ne peut pas joindre `localhost` |

<br />

## 🧱 Stack

| Domaine | Outils |
| --- | --- |
| Frontend | React 19 · Vite 8 · `react-markdown` |
| i18n | 5 locales (en, fr, es-419, pt-BR, ar RTL) · `check-i18n` au build |
| SEO | `prerender.mjs` — guides statiques, sitemap, hreflang, JSON-LD |
| Backend | FastAPI (Python) en fonction serverless Vercel (`maxDuration` 60 s) |
| Données | YouTube Data API v3 |
| Comptes | Supabase (auth, audits sauvegardés, historique, relevés d'abonnés) |
| Qualité | oxlint |

<details>
<summary><b>📁 Structure du projet</b></summary>

<br />

```
audit-youtube/
├── api/
│   ├── index.py          # point d'entrée Vercel (importe l'app)
│   ├── server.py         # app FastAPI — tous les endpoints /api/*
│   ├── audit.py          # collecte YouTube + CLI
│   ├── score.py          # ⭐ les 14 règles et leurs poids
│   ├── llm.py            # fournisseurs LLM (seul fichier qui les connaît)
│   ├── authz.py          # vérifie le jeton Supabase (limites réelles)
│   ├── growth.py         # vitesse de croissance des abonnés
│   └── tracking.py       # historique des scores dans Supabase
├── frontend/
│   ├── src/
│   │   ├── components/   # Score, Chart, VideoPanel, TitleFixer, AboutFixer,
│   │   │                 # AuthModal, ChannelSuggest, LanguageSwitcher, Sidebar…
│   │   └── …             # hooks (useLiveSubscribers, useSavedAudits, useAuditHistory)
│   ├── prerender.mjs     # pages guides, sitemap, hreflang
│   └── package.json
├── supabase/             # schema.sql, tracking.sql, audit-history.sql…
├── docs/readme/          # visuels de ce README
├── SEO.md                # guide d'indexation
├── vercel.json           # fonctions, rewrites, cron
├── start-server.bat      # raccourcis Windows
└── start-frontend.bat
```

</details>

<br />

## 🚀 Démarrage

> Prérequis : **Python 3.11+**, **Node.js 20+**, une clé **YouTube Data API v3** et (optionnel) une clé LLM.

### 1. Les clés

1. Créer un projet sur [Google Cloud Console](https://console.cloud.google.com/), puis **activer** « YouTube Data API v3 » — c'est une étape séparée de la création de la clé.
2. Créer une clé API (Identifiants → Créer → Clé API).
3. Pour le rapport IA : une clé gratuite [Groq](https://console.groq.com/keys) suffit.

### 2. Configuration

```bash
git clone https://github.com/YassirEdk/Audit-Youtube.git
cd Audit-Youtube
cp .env.example .env
```

| Variable | Rôle |
| --- | --- |
| `YOUTUBE_API_KEY` | **obligatoire** |
| `LLM_PROVIDER` | `groq` · `gemini` · `deepseek` · `anthropic` · `ollama` |
| `GROQ_API_KEY` · `GEMINI_API_KEY` · `DEEPSEEK_API_KEY` · `ANTHROPIC_API_KEY` | la clé du fournisseur choisi |
| `OLLAMA_MODEL` · `OLLAMA_BASE_URL` | si `ollama` |
| `SUPABASE_URL` · `SUPABASE_ANON_KEY` · `SUPABASE_SERVICE_ROLE_KEY` | comptes (optionnel) — la *service role* ne va **jamais** dans le navigateur |
| `CRON_SECRET` | protège `/api/cron/refresh` |

Côté frontend, `frontend/.env` : `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`.

### 3. Lancer (deux terminaux)

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
uvicorn api.index:app --reload --reload-include .env --port 8000
```

```bash
cd frontend
npm install
npm run dev
```

Ouvrir **http://localhost:5173** — Vite redirige `/api` vers le port 8000. Vérifier l'API sur http://localhost:8000/api/health.

> Sous Windows : `start-server.bat` et `start-frontend.bat` font la même chose.

<details>
<summary><b>⌨️ En ligne de commande</b></summary>

<br />

```bash
python api/audit.py @NomDeLaChaine --videos 30 --out rapport.md
python api/audit.py @NomDeLaChaine --no-report   # score seul, sans LLM
```

</details>

| Commande (`frontend/`) | Action |
| --- | --- |
| `npm run dev` | Serveur de développement |
| `npm run build` | `check:i18n` + build Vite + prérendu des guides |
| `npm run check:i18n` | Vérifie que toutes les clés existent dans les 5 langues |
| `npm run lint` | oxlint |
| `npm run og` | Génère l'image Open Graph |
| `npm run preview` | Prévisualiser le build |

### 💸 Coûts &amp; quotas

- **YouTube** : 10 000 unités / jour gratuites. Un audit coûte ~**4 unités** avec un ID `UC…`, ~**104** avec un handle (la recherche coûte 100).
- **LLM** : voir le tableau des fournisseurs — Groq suffit largement pour démarrer.
- **Vercel &amp; Supabase** : les offres gratuites suffisent.

<br />

## 🌍 Déploiement

1. Importer le dépôt sur [Vercel](https://vercel.com) — `vercel.json` déclare la fonction Python et le build du frontend.
2. Ajouter les variables d'environnement (celles du `.env` + `VITE_SUPABASE_*`).
3. Pour les comptes : exécuter les fichiers de `supabase/` dans l'éditeur SQL Supabase (`schema.sql` en premier).
4. Le cron `/api/cron/refresh` tourne **chaque jour à 06:00 UTC** — définir `CRON_SECRET`.

> [!TIP]
> Pour l'indexation Google (Search Console, sitemap, hreflang), voir **[SEO.md](SEO.md)**.

<br />

## 👤 Crédits

<div align="center">

Conçu &amp; développé par<br />
<a href="https://eddakhouche-prtfl.vercel.app/"><img src="https://img.shields.io/badge/%3C%20EDDAKHOUCHE%20%2F%3E-0F0F0F?style=for-the-badge&labelColor=0F0F0F&color=0F0F0F" alt="Eddakhouche" /></a>

<br /><br />

<sub>Outil indépendant, non affilié à YouTube ni à Google.</sub>

</div>
