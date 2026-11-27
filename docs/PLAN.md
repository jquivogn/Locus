# Plan : Locus

## But

Locus est un second cerveau personnel exposé en serveur MCP (« MCP second brain »), publié en open source. Il garde pensées, idées, décisions et la construction des projets, et Claude (Code, Desktop, puis claude.ai) peut y lire, y chercher et y écrire. Les notes restent des fichiers Markdown lisibles sans l'application, dans un dépôt git privé et local. L'index de recherche se reconstruit à partir de ces fichiers.

La recherche est déléguée à un moteur derrière une interface propre à Locus. La seule implémentation fournie cible TIE, un moteur d'indexation et de recherche hybride propriétaire, distribué séparément. Pour utiliser Locus, il faut soit TIE, soit implémenter soi-même l'interface.

## Utilisateurs et usages

Un seul utilisateur par installation, sans partage ni rôles. Quatre parcours :

1. **Capture** : depuis Claude (« note ça dans le projet X ») ou, au jalon 2, depuis un champ web. Claude remplit lui-même titre, projet et tags dans l'appel d'outil.
2. **Recherche et synthèse** : Claude interroge Locus, reçoit des passages sourcés et raisonne de son côté.
3. **Reprise de projet** : « où en étais-je sur X ? ». Dernières notes, décisions et documents courants du projet.
4. **Revue hebdomadaire** : notes sans projet ou sans tag à classer, et fusions de variantes de tags proposées.

## Périmètre

**Inclus** : notes Markdown versionnées, capture et recherche via MCP, copie versionnée des docs des projets, conversations claude.ai et Claude Code résumées, enrichissement (titre, tags, projet, liens), vue par projet, interface web légère au jalon 2, accès claude.ai au jalon 3, publication open source (licence, README d'installation générique, `.env.example`).

**Exclu** : mobile (hors claude.ai mobile une fois le MCP public), multi-utilisateur, tâches et agenda, audio et vidéo, édition collaborative, gestion des droits, moteur de recherche libre fourni avec Locus (refus explicite : une seule implémentation, l'adaptateur TIE). Il n'y a pas d'importeur de notes : l'existant se limite aux docs de projets et aux conversations Claude.

**Plus tard** : import Gemini (Google Takeout).

## Fonctionnalités

1. **Coffre de notes** : dépôt git local dédié, privé, jamais mêlé au dépôt du code. Une note = un fichier Markdown avec front-matter YAML (`id`, `title`, `created`, `project`, `tags`, `kind`, `source`, `status`, `links`). Chaque écriture fait un commit. Tags libres mais normalisés (minuscules, sans accents).
2. **Synchronisation vers le moteur** : on compare l'empreinte de chaque fichier à l'état indexé, puis on indexe, réindexe, archive ou supprime ce qui a changé, via l'interface `SearchBackend`. On peut reconstruire tout l'index à partir du coffre.
3. **Serveur MCP** : outils `capture`, `append`, `search`, `get_note`, `list_notes` (par projet, statut, absence de tags), `list_tags` (tags existants et leur fréquence, pour que Claude les réutilise), `sync_projects` (synchro des docs de projets à la demande), `project_brief`, `update_note` et `delete_note` (confirmation explicite requise). L'adaptateur TIE peut en plus exposer `summarize` et `collect` si le moteur les fournit.
4. **Import des conversations** : export claude.ai (JSON) et transcripts Claude Code (dossier configurable, emplacement standard de Claude Code par défaut), résumés automatiquement côté serveur par le LLM d'enrichissement, en une note par conversation (décisions, idées, projet, lien vers la source). Idempotent : une conversation déjà importée n'est pas réimportée.
5. **Copie versionnée des docs de projets** : dans les dépôts git détectés sous les racines configurées, les fichiers qui correspondent aux motifs configurés (par défaut `CLAUDE.md`, `README.md`, `CHANGELOG.md`, `ROADMAP.md`, `docs/*.md`) sont copiés tels quels et marqués comme copies. La synchro passe automatiquement chaque jour et peut aussi se lancer à la demande (outil MCP `sync_projects` ou commande). Une nouvelle version devient `current` et l'ancienne passe `deprecated`.
6. **Enrichissement en lot** : pour les conversations importées et la capture web, le LLM d'enrichissement propose titre, tags (choisis d'abord parmi les tags existants), projet et liens vers des notes proches (voisins trouvés par le moteur). Les propositions sont écrites dans le front-matter et marquées comme suggérées.
7. **Interface web légère** (jalon 2) : capture, liste, vue par projet, revue hebdo, édition d'une note, historique des versions d'un document copié.
8. **Accès public** (jalon 3) : MCP en HTTPS derrière un reverse proxy, avec OAuth 2.1, pour claude.ai web et mobile.

## Architecture

**Composants** (Docker Compose) :

- `locus-api` : FastAPI (Python 3.12/3.13, pydantic-settings, logique dans `services/`). Il gère le coffre (lecture, écriture, commits git), la synchro, l'import, l'enrichissement, la planification, une API REST pour le web, et le serveur MCP (transport HTTP streamable, SDK MCP Python) monté dans la même application.
- **Moteur de recherche** : une instance dédiée à Locus, joignable seulement sur un réseau privé (TIE n'authentifie personne). Locus la trouve par son URL (`TIE_URL`). Un profil compose facultatif peut la lancer, avec l'image et la version données dans `.env`. Le dépôt ne nomme aucun registre et ne contient aucune image.
- `locus-web` (jalon 2) : React 19, TypeScript, Vite, Tailwind.
- Coffre : volume monté contenant le dépôt git des notes.

**Interface `SearchBackend`** : `index(doc)`, `delete(doc)`, `archive(doc)` (passage d'une version en `deprecated`), `search(query, filtres)`, `stats()`. Le reste de Locus (coffre, git, MCP, synchro, versions, tags) ignore tout du moteur. Le moteur est choisi par une variable de configuration (`SEARCH_BACKEND=tie`). Une seule implémentation est construite : l'adaptateur TIE. Il n'y a pas de faux backend : la CI publique ne teste que ce qui ne touche pas la recherche (coffre, git, versions, tags, MCP hors recherche). Les tests qui exercent le moteur (adaptateur TIE) ne tournent que dans l'installation de l'auteur.

**Adaptateur TIE** (limité à ce que la documentation publique de TIE décrit) :

- Un espace par projet (`p-<projet>`), plus `general` pour les notes sans projet. Le `doc_id` est l'`id` de la note (ULID), unique dans son espace et stable même si on renomme le fichier.
- `search` utilise la recherche sans génération (`search_only`) : extraits classés, sans appel au modèle de langage du moteur. C'est Claude qui raisonne.
- `archive` déplace la version dépréciée vers l'espace d'archive du projet (`p-<projet>-archive`), sans la réindexer. La recherche par défaut n'interroge que les espaces courants. `include_deprecated` ajoute les espaces d'archive, et chaque résultat porte son statut. La date du document transmise au moteur est la date de copie, ce qui permet de filtrer par période.
- Locus garde avec chaque document la version du moteur qui l'a indexé, pour ne réindexer après une mise à jour que ce qui en profite.
- Version du moteur épinglée en configuration, et montée de version volontaire. Les tests de contrat stricts contre TIE et la procédure de montée de version relèvent de l'installation de chacun et ne sont pas dans le dépôt public.

**Pas de base propre à Locus au départ.** Front-matter et fichiers suffisent. Un état de synchro (chemin, empreinte, `doc_id`, espace, version du moteur) est tenu dans un fichier SQLite qu'on peut reconstruire. Raison : une seule source de vérité.

**Copies versionnées des docs de projets** :

- Coffre : `copies/<projet>/<nom>/<date>-<empreinte courte>.md`, front-matter `kind: copy`, `source` (dépôt, chemin, commit si connu), `copied_at`, `source_hash`, `status: current | deprecated`, `supersedes` / `superseded_by`. Contenu copié sans réécriture.
- Déclencheur : à la synchro, l'empreinte du fichier source (sha256 du contenu normalisé) diffère de celle de la version `current`. Un changement de date sans changement de contenu ne crée pas de version.
- Dépôts sources : détectés à chaque synchro sous les motifs de `REPO_ROOTS` (montés en lecture seule). Seuls sont retenus les répertoires dont `.git` est un dossier. Les worktrees sont exclus : leur `.git` est un fichier, ou `git rev-parse --git-common-dir` diffère de `--git-dir`. Le nom du projet est le nom du répertoire. Un nouveau dépôt est pris sans configuration. `REPO_EXCLUDE` permet d'en écarter.
- Identité d'un document : (projet, chemin relatif dans le dépôt source). Un renommage côté source crée un nouveau document. On peut le relier à la main par `supersedes`.

**Tags** : normalisés à l'écriture (minuscules, accents retirés, espaces remplacés par des tirets). La description de l'outil `capture` invite Claude à appeler `list_tags`. La revue hebdo détecte les variantes proches (distance d'édition, préfixe commun) et propose de les fusionner. Une fusion réécrit le front-matter des notes concernées en un seul commit.

**Planification** : un planificateur interne (APScheduler) lance chaque jour la synchro des docs de projets, l'import des nouvelles conversations Claude Code et la sauvegarde.

**Enrichissement** : à la capture, c'est Claude client qui fournit `title`, `project` et `tags` (schéma de l'outil MCP). En lot, Locus appelle un LLM compatible OpenAI, configuré par `ENRICH_LLM_URL`, `ENRICH_LLM_MODEL` et `ENRICH_LLM_API_KEY`. Ce peut être un fournisseur en ligne, un proxy LLM local ou un modèle local.

**Accès MCP** : au jalon 1, HTTP sur le réseau local ou un VPN, avec un jeton fixe en en-tête, pour Claude Code et Desktop. Au jalon 3, une URL publique HTTPS (`PUBLIC_URL`) derrière un reverse proxy (par exemple Traefik ou Caddy), OAuth 2.1, et le jeton fixe conservé pour le réseau local.

**Configuration** : tout ce qui dépend d'une installation passe par `.env`, jamais commité. Le dépôt fournit un `.env.example` générique : chemin du coffre et du dépôt de sauvegarde, `REPO_ROOTS`, `REPO_EXCLUDE`, motifs de docs, dossier des transcripts Claude Code, `SEARCH_BACKEND`, `TIE_URL`, image et version du moteur, LLM d'enrichissement, jeton MCP, `PUBLIC_URL`. L'application refuse de démarrer si une variable obligatoire manque.

## Contraintes

- **Publication** : dépôt du code public. Il ne contient ni secret, ni donnée personnelle, ni chemin ou nom d'hôte propre à une installation, ni détail de TIE au-delà de sa documentation publique. `.gitignore` couvre `.env`, le coffre et les états locaux. Un contrôle de secrets (gitleaks) tourne en pre-commit et en CI. Le dépôt des notes reste privé et local.
- **Sécurité** : jeton MCP et clés dans `.env`. Au jalon 3 : OAuth, HTTPS seul, limitation de débit, journal des accès. Modifier ou supprimer une note exige une confirmation explicite.
- **RGPD et confidentialité** : données personnelles d'un seul utilisateur. Le texte envoyé à l'enrichissement part chez le fournisseur LLM configuré, au choix de chacun (un modèle local évite toute sortie). Chacun choisit un fournisseur conforme à ses exigences. Côté Anthropic, rien ne sort au-delà de ce que Claude lit pendant une conversation.
- **Accessibilité** : interface web utilisable au clavier, contrastes suffisants.
- **Performance** : une capture répond en moins de 2 s (commit inclus, indexation asynchrone). Une recherche répond en moins de 2 s sur 10 000 notes.
- **Hébergement** : serveur personnel sous Docker Compose, sans droits root nécessaires. La disponibilité est celle du serveur.
- **Sauvegarde** : push quotidien du dépôt des notes vers un dépôt nu dont le chemin est configurable. Sauvegarde par défaut sur le même disque, ce qui protège des erreurs logiques (suppression, réécriture) mais pas d'une panne ; basculer vers un autre disque en changeant le chemin de sauvegarde. Aucune copie hors site par défaut, possible par configuration. L'index du moteur n'est pas sauvegardé, puisqu'on peut le reconstruire.
- **Coûts** : appels LLM à l'enrichissement en lot seulement. Pas d'appel LLM pendant une recherche.

## Jalons

1. **J1, noyau MCP, docs de projets et publication** : coffre git et sauvegarde quotidienne vers le dépôt nu, interface `SearchBackend` et adaptateur TIE, synchro vers le moteur, outils MCP `capture`, `append`, `search`, `get_note`, `list_notes`, `list_tags`, `sync_projects`, tags normalisés, copies versionnées des docs de projets (statuts, espaces d'archive) avec synchro quotidienne et à la demande. Pour la publication : fichier `LICENSE` (AGPL-3.0), README d'installation générique (qui dit que TIE est requis, ou qu'il faut implémenter l'interface), `.env.example`, `.gitignore`, gitleaks en pre-commit et en CI, CI publique limitée aux tests sans moteur. *Fin* : depuis Claude Code et Desktop sur le réseau local, une note capturée est retrouvée par `search` en moins d'une minute. Les docs de tous les dépôts détectés sont cherchables. Une modification d'un doc source produit une nouvelle version `current`, et l'ancienne n'apparaît plus qu'avec `include_deprecated`. Une reconstruction complète de l'index redonne les mêmes résultats. La sauvegarde du jour existe. La relecture de confidentialité et gitleaks passent sur tout l'historique du dépôt. La CI publique passe sans TIE, et les tests de l'adaptateur passent dans l'installation de l'auteur.
2. **J2, conversations et web** : import des conversations claude.ai et Claude Code résumées (Claude Code inclus dans le passage quotidien), enrichissement en lot, `project_brief`, `update_note`/`delete_note`, interface web légère, revue hebdo avec fusion des variantes de tags. *Fin* : chaque conversation importée donne une note rattachée à son projet, sans doublon au second passage. `project_brief` résume l'état d'un projet. La revue hebdo liste les notes à classer et propose les fusions de tags.
3. **J3, accès public** : MCP en HTTPS public avec OAuth 2.1. *Fin* : claude.ai web et mobile se connectent, lisent et capturent. Un appel sans jeton valide est refusé.
4. **J4, sources supplémentaires** : import Gemini (Google Takeout), autres formats si besoin. *Fin* : une conversation Gemini importée est retrouvée par `search`.

## Risques

| Risque | Probabilité | Parade |
|---|---|---|
| Fuite de détails internes de TIE ou de données personnelles (notes, chemins, noms d'hôtes, noms de dépôts, secrets) dans le dépôt public | moyenne | Relecture de confidentialité avant chaque publication (PR, tag, release), gitleaks en pre-commit et en CI, tout ce qui dépend de l'installation en `.env`, coffre hors du dépôt, fixtures de test synthétiques |
| Écart entre coffre et index (écriture à moitié faite, crash) | moyenne | Synchro idempotente par empreinte, reconstruction complète scriptée, contrôle de cohérence au démarrage |
| Évolution de l'API du moteur entre versions | moyenne | Version épinglée, montée volontaire, adaptateur isolé derrière `SearchBackend`, champs inconnus ignorés, tests de l'adaptateur lancés dans l'installation de l'auteur avant chaque montée |
| Locus peu utilisable par d'autres tant que TIE est requis | élevée | Interface `SearchBackend` documentée dans le README pour qui veut l'implémenter. Choix assumé : pas de moteur libre fourni |
| Exposition publique de données intimes (J3) | moyenne | J3 seulement une fois J1 et J2 stables, OAuth, journal d'accès, accès public qu'on peut couper sans toucher au réseau local |
| Bruit dans la recherche (transcripts, vieilles versions) | élevée | Une note résumée par conversation, versions dépréciées dans les espaces d'archive, filtres par projet et par période |
| Panne du disque qui porte le coffre et sa sauvegarde | moyenne | Sauvegarde par défaut sur le même disque ; basculer vers un autre disque en changeant le chemin de sauvegarde |
| Sinistre touchant le serveur, qui emporte coffre et sauvegardes | faible | Aucune copie hors site par défaut, possible par configuration |
| Prolifération de variantes de tags | moyenne | Normalisation à l'écriture, `list_tags` fourni à Claude, fusions proposées par la revue hebdo |
| Coût ou quota du LLM à l'import initial | moyenne | Import par lots avec reprise, estimation du volume avant lancement |
| Prompt injection via un document importé lu par Claude | moyenne | Outils d'écriture séparés et confirmés, contenu importé marqué `source`, aucune action exécutée depuis une note |
| Spécification MCP et OAuth qui bouge | moyenne | SDK MCP officiel, transport et auth isolés dans un module |

## Décisions

Le 2026-11-27, les décisions ont été reformulées pour publication.

- 2026-11-27 : nom de l'application, Locus. Dépôt du code sur GitHub (`jquivogn/Locus`), dépôt des notes distinct.
- 2026-11-27 : mono-utilisateur, sans gestion des droits. Raison : inutile pour une seule personne.
- 2026-11-27 : source de vérité, Markdown et front-matter YAML dans un dépôt git local. Le moteur n'est qu'un index qu'on peut reconstruire. Raison : durable, lisible sans l'application, versionné.
- 2026-11-27 : instance du moteur dédiée à Locus, un espace par projet plus `general`. Raison : isoler les données personnelles.
- 2026-11-27 : recherche MCP sans génération côté moteur, c'est Claude client qui raisonne. Raison : pas de LLM serveur par requête.
- 2026-11-27 : MCP par étapes, réseau local avec jeton fixe au J1, public HTTPS et OAuth au J3. Raison : valider l'usage avant d'ouvrir une surface d'attaque.
- 2026-11-27 : enrichissement par Claude à la capture, lot serveur par un LLM configurable pour l'import et le web. Raison : la capture ne coûte rien et profite du contexte de la conversation.
- 2026-11-27 : docs de projets copiées telles quelles et versionnées (`current`/`deprecated`). Nouvelle version quand l'empreinte de la source change. Versions dépréciées sorties de la recherche par défaut. Raison : garder l'historique cherchable sans polluer la recherche courante.
- 2026-11-27 : conversations claude.ai et Claude Code résumées en une note par conversation. Gemini reporté au J4.
- 2026-11-27 : écriture MCP en création et ajout. Modification et suppression sur confirmation. Un commit par écriture.
- 2026-11-27 : pas d'interface web au J1, web légère au J2.
- 2026-11-27 : sauvegarde quotidienne du seul dépôt des notes. Indisponibilité du serveur acceptée.
- 2026-11-27 : versions dépréciées déplacées vers un espace d'archive par projet (`p-<projet>-archive`).
- 2026-11-27 : synchro des docs de projets quotidienne et à la demande. Fichiers par défaut : `CLAUDE.md`, `README.md`, `CHANGELOG.md`, `ROADMAP.md`, `docs/*.md`.
- 2026-11-27 : pas d'importeur de notes. Copies versionnées au J1, conversations au J2. Raison : le J1 doit être utile dès sa livraison avec des données réelles.
- 2026-11-27 : tags libres mais normalisés. `list_tags` pour la réutilisation, fusions proposées par la revue hebdo.
- 2026-11-27 : conversations résumées automatiquement côté serveur par le LLM d'enrichissement.
- 2026-11-27 : choix de l'OAuth reporté au J3.
- 2026-11-27 : moteur déployé depuis son image publiée, pas depuis ses sources. Version épinglée, montée volontaire.
- 2026-11-27 : embeddings calculés par le moteur, en local.
- 2026-11-27 : Locus consomme une version épinglée de l'API du moteur, vérifiée par des tests de contrat.
- 2026-11-27 : sauvegarde quotidienne vers un dépôt nu, sur le même disque par défaut, chemin configurable.
- 2026-11-27 : dépôts copiés détectés automatiquement sous des racines configurées, worktrees exclus, sans liste à tenir.
- 2026-11-27 : dépôt du code public, Locus publié en open source (« MCP second brain »). TIE reste propriétaire et distribué séparément.
- 2026-11-27 : moteur derrière l'interface `SearchBackend` (index, delete, archive, search, stats), choisi par configuration. Une seule implémentation, l'adaptateur TIE, sans moteur libre annexe. Le README dit que Locus nécessite TIE, ou d'implémenter l'interface. Raison : publier Locus sans publier TIE, et isoler le reste du code du moteur.
- 2026-11-27 : rien de propre à une installation dans le dépôt (chemins, hôtes, proxy, registre, noms de dépôts) : tout passe en `.env`, avec un `.env.example` générique. Aucun secret commité, gitleaks en pre-commit et en CI dès le J1.
- 2026-11-27 : tests de contrat stricts contre TIE et procédure de montée de version gardés hors du dépôt public, dans l'installation de l'auteur.
- 2026-11-27 : licence, README d'installation générique et `.env.example` livrés au J1.
- 2026-11-27 : licence AGPL-3.0. Raison : un service réseau dérivé de Locus doit publier ses modifications.
- 2026-11-27 : pas de faux backend en mémoire. La CI publique ne teste que ce qui ne touche pas la recherche. Les tests qui exercent l'adaptateur TIE ne tournent que dans l'installation de l'auteur.

## Questions ouvertes

- Fournisseur OAuth du J3 : serveur d'autorisation maison mono-utilisateur, Authelia ou Keycloak ? Et quelle URL publique ? À trancher au J3.
