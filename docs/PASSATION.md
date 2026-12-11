# KREO — Document de passation (contexte complet du projet)

> À fournir tel quel à un nouvel assistant ou à un nouveau développeur. Il résume la vision, les décisions, l'état du code, les conventions et ce qu'il reste à faire. La source de vérité produit reste `docs/Cahier_des_charges_KREO_v1.2.pdf` (32 pages, dans ce dépôt).

Dernière mise à jour : 11 décembre 2026. Code livré sur la branche `claude/serene-wright-he3s0q` du dépôt d'origine `Scott-SK2/KREO` (commit `205866c`). Le dépôt est destiné à être déplacé : tout est autoportant, aucune référence au dépôt d'origine dans le code.

---

## 1. Le produit en trois phrases

**KREO** est une plateforme gratuite (web, puis iOS et Android) où les créateurs de toutes disciplines trouvent des projets, recrutent une équipe et gardent des **crédits de collaboration confirmés**. Elle démarre à **Bruxelles**, sans barrière de diplôme ni d'expérience. Produit indépendant développé par **Nyotaera technologies**, product owner : Scott.

- **Slogan** : « Une idée, des talents, un projet. »
- **Phrase de soutien** : « Trouve ton équipe. Fais ton projet. Garde ton crédit. »
- **Ton** : tutoiement, phrases courtes, chaleureux et concret. Jamais de jargon RH. Jamais d'emoji dans l'interface, icônes au trait (lucide).
- **Métrique principale** : nombre de collaborations confirmées par mois (offre acceptée par le candidat). Cibles fin de bêta : 40 collaborations/mois, 30 projets publiés, 0 % de candidatures sans réponse à la clôture, délai médian de première réponse du porteur < 72 h.

### Décisions fermes (non négociables)

- Bêta fermée **web responsive uniquement**, sur **code d'invitation** (5 invitations par membre). Apps mobiles au lancement public.
- Comptes **18+** en V1. FR en V1, clés i18n dès le départ, NL puis EN en V1.1.
- Inscription, publication, candidature et portfolio **gratuits**. **Jamais de classement payant** ni par prestige.
- Lancement animé sur 3 disciplines : audiovisuel, spectacle vivant, musique (taxonomie ouverte à toutes).
- Toute transition de statut passe par un **service métier transactionnel** avec contrôle de rôle ; une transition absente des tables du cahier des charges renvoie **409**.
- Permissions vérifiées **côté API, objet par objet** ; l'interface ne fait que masquer.
- Hors périmètre V1 : paiements, contrats, visio, vidéo hébergée (liens YouTube/Vimeo seulement), IA de matching, groupes, badges/notes publiques, publicité, mineurs.

### Identité visuelle

| Élément       | Valeur                                                                                                                                                                                               |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Couleurs      | taupe `#8B7262`, taupe foncé `#5F4C40`, brun `#3A2E27`, ivoire `#F2EBE1`, papier `#FAF7F2` (fond), encre `#16110E`, or champagne `#C6A15B` (accents, crédits), bordeaux `#7B2D3B` (alertes, favoris) |
| Typographies  | Titres : Playfair Display 900, capitales. Texte : DM Sans. (Google Fonts)                                                                                                                            |
| Logo          | Mot-symbole KREO ; le O est formé de deux anneaux qui se chevauchent                                                                                                                                 |
| Motif         | Cercles concentriques fins (ondes) sur couvertures et héros                                                                                                                                          |
| Accessibilité | WCAG 2.2 AA, cibles tactiles ≥ 44 px, navigation clavier complète                                                                                                                                    |

### Personae

Créateur débutant · Porteur de projet · Structure (asbl, école, collectif — V1.1) · Artiste expérimenté · Modérateur · Visiteur.

---

## 2. Architecture et stack

Monorepo **pnpm 10 + Turborepo 2** (Node 22).

```
apps/api        Django 5.2 LTS + DRF 3.16 — monolithe modulaire, PostgreSQL 16, Redis + Celery
apps/web        Next.js 15.5 (App Router) + React 19 + Tailwind 4 + next-intl 4 + TanStack Query 5
apps/mobile     Expo / React Native — phase L, seulement un README pour l'instant
packages/api-client   Client TypeScript typé (openapi-fetch) généré depuis l'OpenAPI 3.1 de l'API
packages/ui-tokens    Design tokens (tokens.json + tokens.css + preset Tailwind) et test de contraste AA
packages/i18n         446 clés FR alignées NL/EN (NL/EN = copie du FR en attendant la traduction)
docs/           Cahier des charges PDF, 6 ADR, backlog des 38 fiches, schéma SQL exporté, charte et manuel de modération
.github/        CI GitHub Actions (api + web + job deploy-staging à brancher), gabarit de PR avec la définition de terminé
docker-compose.yml   PostgreSQL 16, Redis 7, Mailpit (e-mails locaux sur :8025)
```

### Modules de l'API (`apps/api/kreo/`)

`common` (choices, erreurs problem+json, pagination curseur, machine à états, permissions, throttles, journaux JSON sans PII, migration des extensions PG) · `identity` (User, invitations bêta, jetons à usage unique, auth) · `referentials` (disciplines, communes, chargeurs JSON) · `media` (assets, pipeline images, URL signées) · `profiles` · `projects` · `opportunities` (annonces + rôles + recherche) · `applications` (candidatures, favoris, recherches sauvegardées, stats de réponse) · `messaging` · `credits` · `notifications` (catalogue, préférences, digests) · `moderation` (blocages, signalements, actions, recours, audit) · `social` (tables V1.1, aucune route).

### Choix techniques clés (détail dans `docs/adr/`)

1. **Base** : PostgreSQL 16 ; recherche plein texte avec configuration `kreo_french` (= `french` + `unaccent`), colonnes générées `search_vector` + index GIN sur `projects` et `opportunities`, trigrammes `pg_trgm` sur les titres. « theatre » trouve « théâtre ».
2. **Auth** : Argon2 ; JWT accès 15 min / refresh 30 jours rotatif. Web : cookies **HttpOnly** `kreo_access` (path `/`) et `kreo_refresh` (path `/api/v1/auth`). Mobile : en-tête `X-Client: mobile` → jetons dans le corps + `Authorization: Bearer`. Claim `tv` = `users.token_version` pour la déconnexion de tous les appareils. Verrouillage 15 min après 5 échecs. E-mail vérifié obligatoire (lien 24 h). Téléphone confirmé avant la première annonce (porteur vérifié, numéro jamais affiché).
3. **Contrat** : OpenAPI 3.1 généré par drf-spectacular (`packages/api-client/openapi.json`, 72 chemins) → `openapi-typescript` → `src/schema.d.ts`. La CI échoue si l'OpenAPI committé diverge de l'API.
4. **Erreurs** : RFC 9457 `application/problem+json` avec `type` stable `https://kreo.be/problems/<slug>` ; le web traduit via la clé i18n `errors.<slug>`. Transition interdite → 409 `invalid-transition` / `transition-forbidden`.
5. **Machine à états** : `kreo/common/transitions.py` ; chaque service (`transition_project`, `transition_opportunity`, `transition_application`, `transition_credit`) verrouille la ligne, vérifie le rôle, écrit l'événement d'historique, déclenche effets et notifications dans une transaction.
6. **Rôles** : `visitor`, `member`, `owner` (porteur), `manager` (co-organisateur), `team_member`, `moderator`, `admin` (`users.is_moderator`, `users.is_staff`).
7. **Feature flags** (variables d'environnement) : `FEATURE_SOCIAL`, `FEATURE_PUSH`, `FEATURE_SAVED_SEARCHES`, `FEATURE_APPEALS` — tous `false` en bêta.
8. **Temps réel** : polling 15 s (`GET /conversations/{id}/messages?after=<iso>`). Pas de WebSocket.
9. **Médias** : validation du type MIME par signature (JPEG, PNG, WebP, PDF), 10 Mo max, quota 200 Mo/compte, 3 variantes WebP (320/800/1600), URL signée 5 min. Stockage disque en local, Cloudflare R2 (S3) prévu. Scan antivirus : point d'extension Celery `media.tasks.scan_asset` (marque « clean » sans scanner).
10. **Journaux** : JSON, e-mails et téléphones masqués, `X-Request-ID` propagé ; Sentry sans PII.

---

## 3. Règles métier implémentées (à ne pas casser)

**Cycles de vie** (tables exactes du cahier des charges, p. 10-11) :

- Projet : `draft → preparing | active` (porteur, co-orga ; rend public) ; `preparing → active` ; `active → completed` (porteur ; ouvre les crédits, ferme les annonces) ; `draft|preparing|active → cancelled` (porteur ; ferme les annonces, refus courtois) ; `completed|cancelled → archived` (porteur, admin ; lecture seule).
- Annonce : `draft → open` (règles de publication validées ; scène intime vérifiée par un modérateur avant) ; `open → closed` (porteur, échéance ou tous rôles pourvus) ; `draft|open → cancelled` (porteur ou modérateur). Rôle : `open → filled` (acceptations = places) ; `open|filled → closed`.
- Candidature : `submitted → viewed` (auto à la première ouverture par un responsable) → `shortlisted → audition → offered` (une place doit rester libre) ; `offered → accepted` (**candidat seulement**, crée le membre d'équipe) ou `declined` ; `submitted…audition → rejected` (porteur, co-orga, ou clôture automatique) ; `submitted…offered → withdrawn` (candidat).
- Crédit : `— → proposed` (porteur/co-orga, projet `completed`) ; `proposed → confirmed | declined` (bénéficiaire) ; `proposed|confirmed → disputed` (bénéficiaire, motif obligatoire) ; `disputed → proposed` (porteur après correction) ; `disputed → confirmed | declined` (modérateur en arbitrage). Seuls les crédits **confirmés** sont publics. Un crédit peut être proposé à un e-mail non inscrit et s'active à la vérification de l'e-mail du nouveau compte.

**Autres règles** :

- À chaque passage en `closed`/`cancelled`, toute candidature encore ouverte passe en `rejected` et reçoit **un seul** message courtois (clé de dédoublonnage).
- Une seule candidature par rôle et par membre ; pas de candidature à son propre projet ; un compte suspendu ou bloqué par le porteur ne peut pas postuler ; un rôle fermé, expiré ou complet ne reçoit plus de candidature.
- « Bénévole » refusé sur un projet marqué commercial. Critères de casting limités à une liste fermée (`CASTING_ATTRIBUTE_KEYS`) ; interdits : origine, religion, santé, orientation, mensurations hors costume.
- Blocage appliqué partout (recherche, candidatures, messagerie, profils). Le porteur n'écrit qu'aux candidats de ses projets.
- Limitation de débit bêta : 20 candidatures et 5 annonces par jour et par compte ; 429 problem+json.
- Notifications : catalogue dans `notifications/catalog.py` (clé, canaux par défaut, e-mail obligatoire ou non, mode immédiat / digest / si non lu après 1 h) ; pas de notification 22 h-8 h heure de Bruxelles sauf messages ; max 1 e-mail non transactionnel par jour ; chaque notification a un `deep_link`.
- Modération : file triée sécurité des personnes d'abord (priorité 1, cible 24 h) puis ancienneté (48 h) ; toute action exige une motivation ≥ 20 caractères envoyée à la personne (DSA) ; lecture de contenu privé par un modérateur journalisée avec motif (`X-Moderation-Reason`) ; recours (phase L) traité par un autre modérateur sous 30 jours.
- Suppression de compte : anonymisation immédiate, purge définitive après 30 jours (tâche Celery), export JSON immédiat (`GET /me/export`).
- Tâches planifiées (Celery beat, `kreo/celery.py`) : fermeture des annonces expirées (15 min), médiane de réponse des porteurs (3 h), rappel candidatures sans réponse depuis 5 jours, alerte annonce J-2, purge des comptes supprimés, résumé quotidien.

---

## 4. API — vue d'ensemble (`/api/v1`, 72 chemins)

Documentation interactive : `http://localhost:8000/api/docs/`. Pagination par curseur `{next, previous, results}`. Identifiants UUID, dates ISO 8601 UTC.

| Domaine       | Endpoints                                                                                                                                                                                                                                                                                   |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| Auth          | `POST auth/register` (code d'invitation, birth_date, terms_version), `verify-email`, `resend-verification`, `login`, `refresh`, `logout` (`all_devices`), `password-reset`, `password-reset/confirm`, `phone/verify` (étape 1 `phone_number`, étape 2 `code` ; `debug_code` renvoyé en dev) |
| Compte        | `GET/PATCH/DELETE me`, `GET me/export`, `GET me/invitations`, `GET/PUT me/notification-preferences`                                                                                                                                                                                         |
| Profils       | `GET profiles/{slug}`, `GET/PATCH me/profile`, `POST me/profile/media`, `GET profiles/{slug}/credits`                                                                                                                                                                                       |
| Référentiels  | `GET disciplines`, `GET cities` (`?locale=fr                                                                                                                                                                                                                                                | nl                                                                                                                                                                                                 | en`) ; admin CRUD `admin/disciplines`, `admin/cities` |
| Médias        | `POST media` (multipart), `DELETE media/{id}`, `GET media/file/{key}?expires&sig`                                                                                                                                                                                                           |
| Projets       | `GET/POST projects` (filtres `discipline, city, status, q, mine`), `GET/PATCH projects/{idOrSlug}`, `POST …/transition`, `GET/POST …/updates`, `DELETE …/updates/{id}`, `GET/POST …/invitations`, `POST projects/invitations/accept`, `DELETE …/members/{userId}`                           |
| Annonces      | `GET opportunities` (`q, discipline, city, compensation, beginner_friendly, deadline_before/after, level, sort=recent                                                                                                                                                                       | relevance`), `GET/POST projects/{id}/opportunities`, `GET/PATCH opportunities/{id}`, `POST …/transition`, `POST …/roles`, `PATCH/POST(close)/DELETE roles/{id}`, `GET admin/opportunities/pending` |
| Candidatures  | `POST/GET roles/{id}/applications`, `GET me/applications`, `GET me/inbox` (boîte du porteur), `GET applications/{id}` (passe en `viewed`), `POST …/transition`, `GET …/events`                                                                                                              |
| Messagerie    | `GET/POST conversations` (`application_id`), `GET/POST conversations/{id}/messages`, `POST …/read`                                                                                                                                                                                          |
| Crédits       | `GET/POST projects/{id}/credits`, `POST credits/{id}/transition`, `GET me/credits`                                                                                                                                                                                                          |
| Notifications | `GET notifications` (`?unread=true`), `POST notifications/read`, `POST devices` (phase L)                                                                                                                                                                                                   |
| Confiance     | `POST reports`, `GET/POST blocks`, `DELETE blocks/{id}`, `POST appeals`, `GET me/moderation-decisions`                                                                                                                                                                                      |
| Back-office   | `GET admin/reports`, `POST admin/reports/{id}/actions`, `GET admin/appeals`, `POST admin/appeals/{id}/decide`, `GET admin/audit`, `POST admin/users/{id}/actions`, `GET/POST admin/invitations`                                                                                             |
| Phase L       | `GET/POST/DELETE me/favorites`, `me/saved-searches` (derrière `FEATURE_SAVED_SEARCHES`)                                                                                                                                                                                                     |
| Système       | `GET health`                                                                                                                                                                                                                                                                                |

Pour régénérer le contrat après un changement d'API :

```bash
cd apps/api && python manage.py spectacular --format openapi-json --file ../../packages/api-client/openapi.json
pnpm api:openapi
```

---

## 5. Web — ce qui existe (`apps/web`)

Routes (toutes en rendu serveur à la demande, le Header lit les cookies) :
`/` accueil · `/decouvrir` (onglets Annonces / Projets / Créateurs, filtres dans l'URL, pagination « Voir plus ») · `/annonces/[id]` (candidature, signalement, conseils de sécurité) · `/projets/[slug]` · `/profils/[slug]` · `/inscription` · `/verifier-email` · `/connexion` · `/mot-de-passe-oublie` · `/reinitialiser-mot-de-passe` · `/onboarding` (3 étapes : pseudonyme, 2 disciplines minimum, commune) · `/tableau-de-bord` (complétion, invitations avec copie, vérification téléphone) · `/mes-candidatures` et `/[id]` (historique, actions depuis `allowed_transitions`) · `/messages` et `/[id]` (polling 15 s) · `/notifications` · `/compte` (export, préférences, suppression) · `/cgu`, `/confidentialite`, `/charte` (brouillons).

Structure : `src/components/ui/` (Button, TextField, Textarea, Select, Checkbox, Card, Badge + CompensationBadge + StatusBadge, Tabs, Dialog, Toast, EmptyState, Skeleton, Avatar, RingsPattern, Logo, LoadMore) · `src/components/layout/` · `src/lib/api/` (`server.ts` relaie les cookies, `client.ts` navigateur avec refresh + rejeu sur 401, `errors.ts`) · `src/lib/search-params.ts` (filtres d'URL) · `src/middleware.ts` (redirection vers `/connexion?next=` si cookie `kreo_access` absent) · `src/i18n/request.ts` (FR, fuseau Europe/Brussels) · tests dans `__tests__/`, E2E dans `e2e/`.

Conventions : aucune chaîne en dur (tout vient de `@kreo/i18n`), composants serveur par défaut, `loading.tsx` / `error.tsx` / `not-found.tsx` brandés, Prettier (largeur 100, double quotes), ESLint flat config next/core-web-vitals.

---

## 6. Démarrer et vérifier

```bash
pnpm install
docker compose up -d                                   # PostgreSQL 16, Redis, Mailpit
cd apps/api && python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt && cp .env.example .env
python manage.py migrate && python manage.py load_referentials && python manage.py seed_demo
python manage.py runserver                             # http://localhost:8000/api/docs/
# autre terminal
cp apps/web/.env.example apps/web/.env.local && pnpm --filter @kreo/web dev   # http://localhost:3000
```

Comptes de démo (mot de passe `kreo-demo-2026`) : `admin@demo.kreo` (admin + modérateur), `camille@demo.kreo` (porteuse vérifiée, théâtre), `yanis@demo.kreo` (court-métrage), `lena@demo.kreo` (clip commercial), `noa@demo.kreo`, `sam@demo.kreo`, `ines@demo.kreo`. `seed_demo` affiche aussi 5 codes d'invitation.

Portes qualité (toutes vertes au dernier commit) :

| Commande                                                                                                                    | Résultat                                                 |
| --------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `cd apps/api && ruff check . && ruff format --check .`                                                                      | OK                                                       |
| `cd apps/api && pytest -q` (settings `kreo.settings.test`)                                                                  | 46 tests                                                 |
| `python manage.py makemigrations --check --dry-run`                                                                         | aucune migration manquante                               |
| `pnpm format:check && pnpm lint && pnpm typecheck && pnpm test`                                                             | OK ; web 30 tests Vitest, tokens 3, i18n 1, api-client 2 |
| `NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1 NEXT_PUBLIC_SITE_URL=http://localhost:3000 pnpm --filter @kreo/web build` | 22 routes                                                |

Variables d'environnement API (`apps/api/.env.example`) : `SECRET_KEY, DEBUG, DATABASE_URL, REDIS_URL, ALLOWED_HOSTS, CORS_ALLOWED_ORIGINS, SITE_URL, API_URL, DEFAULT_FROM_EMAIL, EMAIL_URL, SENTRY_DSN, MEDIA_*, FEATURE_*`. Web : `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SITE_URL`. Aucun secret dans le dépôt.

Image Docker de l'API : `apps/api/Dockerfile` (gunicorn ; le worker Celery utilise la même image avec `celery -A kreo worker`).

---

## 7. État du backlog (38 fiches, détail dans `docs/backlog.md`)

**Phase B (bêta web)** — API complète pour les 29 fiches ; côté web :

- ✅ Livré : monorepo + CI (1), environnements et journaux (2), schéma et référentiels (3), design system (4), inscription/connexion (5), onboarding (6), règles de publication (13), recherche PostgreSQL (14), interface de découverte (15), offre et entrée dans l'équipe (18), refus automatique et délai de réponse (19), messagerie (20), notifications (21), export/suppression (24), limitation de débit (25).
- 🟡 Partiel (API faite, écrans web manquants) : profil — édition et galerie (7) ; pipeline médias — scanner antivirus (8) ; projets — formulaire de création (9) ; équipe — écran d'invitation (10) ; actualités — publication (11) ; annonces — formulaire de création multi-rôles (12) ; candidatures — pièces jointes (16) ; boîte des candidats côté porteur (17) ; crédits — proposition et confirmation (22) ; modération — écran de la file (23) ; SEO — sitemap et image d'aperçu (26) ; pages légales à relire par un juriste et analytics sans cookie à brancher (27) ; E2E complets, audit axe, Lighthouse (28).
- ⬜ À faire : déploiement staging (hook CI prêt, hébergeur à choisir — ADR 0005), sauvegarde/restauration/monitoring/ouverture de la bêta (29).

**Phase L (lancement public)** : rien côté mobile (30-33, 37, 38) ; API prête derrière feature flags pour recherches sauvegardées/favoris (34), recours (36) ; back-office API faite, interface à faire (35).

**V1.1** : fil social (tables présentes, aucune route), profils de structure, NL puis EN.

---

## 8. Points d'attention et dettes connues

1. **Hébergement non choisi** (question ouverte du cahier des charges) : contraintes UE, sauvegardes chiffrées 30 jours, RPO 24 h / RTO 4 h, 99,5 %. En prod, l'API doit poser les cookies sur un domaine partagé avec le web (`AUTH_COOKIE_DOMAIN`).
2. **Fournisseur SMS** à brancher dans `identity/tasks.send_sms_code` (le code est journalisé en dev et renvoyé dans `debug_code` quand `PHONE_VERIFICATION_DEBUG_RETURN_CODE=True`).
3. **Scanner antivirus** à brancher dans `media/tasks.scan_asset`. **Cloudflare R2** : abstraction dans `media/storage.py`, stockage disque pour l'instant.
4. **Fournisseur e-mail UE** : `EMAIL_URL` (SMTP) ; en local Mailpit. SPF/DKIM/DMARC à configurer.
5. **Analytics sans cookie UE** et **Sentry région UE** à configurer (`SENTRY_DSN`).
6. **Traductions NL/EN** : les fichiers reprennent le FR ; le lint i18n impose l'alignement des clés.
7. Écarts documentés par rapport au SQL du cahier des charges (`docs/schema/README.md`) : enums en `varchar` + choices, colonnes de sécurité sur `users`, tables `one_time_tokens` et `owner_response_stats`, `email` en `varchar` avec index unique partiel plutôt que `citext`.
8. Les clés de préférences de notification côté web utilisent `_` (ex. `application_new`) car next-intl refuse les points ; mapping dans `NotificationPreferences.tsx`.
9. L'étape 2 de la vérification téléphone envoie `{ code }` avec un cast typé côté web (le schéma OpenAPI ne décrit que `{ phone_number }`) ; une amélioration serait deux endpoints distincts.
10. L'onglet « Créateurs » de la découverte est un état vide : il n'existe pas encore d'endpoint public de recherche de profils.
11. Questions ouvertes du cahier des charges à trancher par le product owner : entité juridique éditrice, antériorité de la marque KREO (BOIP, EUIPO, classes 9/41/42, domaines kreo.be / kreo.app), 3 disciplines et partenaires de lancement (INSAS, IAD, La Cambre, ERG, KASK, RITCS…), responsable de modération pendant la bêta, budget mensuel hébergement/médias/e-mails, comptes 16-17 ans plus tard.

---

## 9. Prochaines étapes recommandées (ordre suggéré)

1. Choisir l'hébergeur, créer staging, brancher le job `deploy-staging` et Sentry.
2. Web porteur : formulaire de création de projet et d'annonce multi-rôles, boîte des candidats, écran d'invitation de co-organisateurs, proposition de crédits.
3. Web membre : édition du profil et galerie (upload médias), pièces jointes aux candidatures.
4. Écran de modération (file, actions motivées, annonces à scène intime en attente).
5. SMS, antivirus, R2, e-mail UE, analytics.
6. Parcours E2E Playwright des 6 parcours clés, audit WCAG (axe), Lighthouse CI (LCP ≤ 2,5 s).
7. Test utilisateur avec 5 créateurs et 3 porteurs, puis gate bêta (aucun bug P0).

---

## 10. Historique des commits livrés

| Commit    | Contenu                                                                        |
| --------- | ------------------------------------------------------------------------------ |
| `26dc648` | Socle monorepo, API Django complète pour la bêta, packages partagés, docs      |
| `3054b95` | Déclaration du paquet `@kreo/web`                                              |
| `8cfa402` | Configuration Next.js et composants du design system                           |
| `205866c` | Écrans web de la bêta, CORS `X-Client`, recherche par rôle, backlog mis à jour |

Pour déplacer le code vers un autre dépôt sans perdre l'historique :

```bash
git clone --branch claude/serene-wright-he3s0q https://github.com/Scott-SK2/KREO.git kreo
cd kreo && git remote set-url origin <URL_DU_NOUVEAU_DEPOT>
git branch -M main && git push -u origin main
```
