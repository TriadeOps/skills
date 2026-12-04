---
name: pillage
category: Méta / brain
description: "Évaluer une source externe recommandée (repo, article, post ou outil) et décider ce qui mérite une adoption ou une expérimentation."
argument-hint: "[URL de post / repo / outil] [client ou contexte]"
allowed-tools: Read Write Edit Bash WebSearch WebFetch
---

> **Version publique de ma skill de triage, telle que je m'en sers.** Publiée le 04/12/2026 par [William Bétis](https://www.linkedin.com/in/william-betis/) (Triade Ops).
> Ce que j'ai retiré : les noms de mes clients, les éditeurs et personnes audités, les identifiants de posts (tronqués), mes chemins de poste.
> Ce que j'ai gardé : toutes les règles, tous les contrôles, toutes les mesures et leurs dates.
>
> **Ce qu'elle appelle et que ce dépôt ne fournit pas** — à remplacer par tes équivalents, ou à ignorer :
> - *le brain* : ma base de connaissances versionnée (`~/brain`, avec `skills/`, `playbooks/`, `tools/`, `cases/`) ; la tienne peut être un simple dossier de notes ;
> - `scripts/additivite.py` : un script qui cherche des termes dans tout le brain et imprime le nombre de fichiers balayés — un `grep -rniwE` fait le travail ;
> - *unipile* : mon accès à l'API LinkedIn (lecture de posts, commentaires, réactions) ; sans lui, le repli `curl` du § 1 lit un post public ;
> - les renvois en *italique* (*tool-autonomy*, *linkedin-post-sourcing*, *cas interne*…) : des fiches et des cas de mon brain, non publiés ;
> - `gh` (la CLI GitHub) : utilisée par les contrôles du § 3.

# pillage — une source entre, un verdict routé sort

**Le geste** : quelqu'un te recommande quelque chose. Avant d'y consacrer une journée, dire **ce que c'est**
et **où ça part**. Rien d'autre. Ce skill ne source pas, n'enrichit pas, n'écrit pas dans un CRM — il **aiguille**
vers les skills qui possèdent déjà ces gestes.

> **Pourquoi il existe** : le 15/08/2026, une URL de post a produit **12 patterns récupérables, un NO-GO sourcing
> et 3 acteurs à connaître — et zéro lead**. Un pipeline « post → CRM » aurait déclaré l'échec sur une session
> productive, faute d'avoir une place pour deux des trois sorties. Le cas complet et tous les chiffres :
> *cas interne*. **Ne pas recopier ses chiffres ici — les pointer.**

---

## §1 — Hydratation commune, bon marché (la seule partie partagée)

### 🔴 Gate zéro — nommer le JOB TO BE DONE **avant** d'ouvrir la source

Deux questions, deux minutes, **en amont de l'hydratation**. Elles ne coûtent aucun appel et décident du verdict.

**(a) Écrire le JTBD du DESTINATAIRE, en une phrase, avec ses mots.** Sans elle, on juge la source contre
*son propre* cadrage — et le cadrage de l'agent n'est pas celui de l'humain. Mesuré 19/08/2026 sur un outil de
gestion de sessions d'agents : jugé contre le cadrage implicite « orchestrateur d'agents qui produisent des diffs », l'outil
rendait **« marginal, 3 usages étroits »**. Reformulé par le destinataire — *« au lieu d'avoir x fenêtres terminal
ouvertes je les centralise »* — il passe à **« plausiblement utile »**, et **trois affirmations tombent dans
la même passe** :

| affirmation rendue sans le JTBD | réalité vérifiée | où ça se lisait |
|---|---|---|
| « modèle repo-centré, il faut un dépôt » | **faux** — une commande de la CLI crée une session locale, **aucun repo requis** | doc CLI |
| « 20 $/user/mois » | **faux** — tier **free à 0 $**, 1 user, **sans carte** | page pricing |
| « orchestre des agents qui écrivent du code » (donc coût API en sus) | **faux** — il lance le binaire `claude` dans un **PTY** (`claude --resume <session-id>`) : c'est **l'abonnement** qui paie | FAQ : *« [l'outil] doesn't proxy any API calls »* |

🔴 **Leçon de méthode** : un verdict d'outil rendu **sans avoir ouvert la page pricing ni la FAQ** se trompe
sur **le prix, le prérequis et le modèle d'exécution — en une seule passe**. Les trois pages coûtent 3 fetches ;
le verdict faux coûte la source. ⇒ pricing + FAQ + doc CLI sont des **niveaux de la chaîne**
(règle de descente ci-dessous), pas des annexes.

**(b) La douleur est-elle UNE ou TROIS ?** Un énoncé unique se décompose souvent en douleurs qui n'ont pas la
même réponse — et un outil ne se juge que **contre une douleur à la fois**. Mesuré sur le même cas, l'énoncé
*« je me perds dans les worktrees / je ne sais plus où en sont les agents / ai-je dérivé de l'objectif »* :

| douleur | verdict | pourquoi |
|---|---|---|
| se perdre dans les worktrees | **déjà outillé**, au mauvais périmètre | l'outillage existe, il n'est pas branché là |
| ne pas savoir où en sont les agents | **vraie lacune**, comblée à **0 $** | c'est exactement le tier free |
| avoir dérivé de l'objectif | **ne s'achète pas** | preuve : le fichier d'objectif lui-même **n'est pas suivi par git** et dormait depuis **14 j** — aucun outil de fenêtres ne répare une discipline non instrumentée |

⇒ Répondre « l'outil est utile » à un énoncé composite, c'est vendre une solution à la douleur la plus facile
et laisser les deux autres intactes.

🔴 **Et un JTBD INFÉRÉ n'est pas un JTBD — mesuré 29/09/2026 (un podcast).** Aucun besoin donné avec l'URL ;
la passe l'a inféré (« mécanisme pour le harnais interne »), verdict rendu : 1 mécanisme. Le destinataire corrige en
une phrase (« du savoir et de l'opérabilité pour une équipe de GTME à qui je fournirais le brain ») ⇒ même
source, **2 trous de l'offre** absents du corpus (mesure d'adoption, gouvernance multi-auteurs), un verdict
réécrit. ⇒ Quand l'URL arrive nue, **poser LA question avant d'ouvrir la source** (coût nul), ne pas
inférer. Cf *cas interne* § 0.

**Et le JTBD reboucle en SORTIE** : le rapport de triage se termine par « ce que ça change pour le
destinataire », pas par la def-of-done. Mesuré 20/08/2026 : rapport complet rendu (verdict, tableau
routeur, def-of-done remplie) — et le destinataire a dû demander « ok et donc ? » ; les implications
n'ont été produites qu'au second tour. Un verdict sans conséquences n'est pas une sortie.

🔴 **ET CETTE RÈGLE EST INCOMPLÈTE — mesuré le 01/09/2026, en l'ayant OBÉIE.** Triage rendu avec les
**17 lignes de def-of-done remplies**, JTBD écrit avant verdict, et un § « ce que ça change pour le
destinataire ». Premier message suivant : *« j'ai pas compris c'est quoi son système »*. Le rapport
disait ce que l'objet **vaut**, jamais ce qu'il **est**. La description a coûté **une commande** sur un
dépôt déjà sur disque depuis 40 min.
⇒ **Avant le verdict, écrire 5 lignes qu'un lecteur qui n'a pas ouvert la source peut redire** : ce que
c'est, comment ça s'utilise, ce qui en sort. Un jugement sur un objet non décrit n'est pas vérifiable
par son lecteur — il ne peut que le croire.
⚠️ **Volontairement laissé en prose, PAS en cellule de def-of-done** : l'échec est **bruyant et
rattrapable** (le destinataire demande, la réponse arrive en une minute) ⇒ ligne 1 de la grille
d'escalade, pas la dernière. Une 18ᵉ cellule auto-cochée aurait ajouté du rituel sans toucher la cause —
les 17 existantes étaient toutes cochées le jour de l'échec. *Ce qui la ferait monter d'un cran : que
l'échec se reproduise **sans** que le destinataire le signale.*
⚠️ **Cause rivale non écartée** (test **NON JOUÉ**) : c'était le 3ᵉ triage sur cet acteur et l'artefact
était déjà au dossier — la description a pu être sautée par excès de contexte partagé, pas par défaut de
règle. Le test : sur une source **inconnue du destinataire**, écrire les 5 lignes et voir si la question revient.
Prouvé par *cas interne* § 2bis : 17/17 cellules remplies, objet jamais décrit.

Avant de router, obtenir l'objet. Pour un post LinkedIn : `GET /api/v1/posts/{urn}` via *unipile*,
1 appel, fonctionne sur un post jamais vu par le compte. Contrat d'API : `tools/unipile-reference/40-*`.

**Fallback sans Unipile (mesuré 20/08/2026, triage d'un post)** : credentials mission inaccessibles (cas
vécu : la garde de sécurité du mode auto de Claude Code refuse la lecture des `.env` clients) ⇒
hydrater par la page PUBLIQUE du post via Bright Data `scrape_as_markdown` — ce que ça rend et ne
rend pas : *brightdata* § scrape_as_markdown. La règle de décision : suffisant pour un triage
complet quand les branches SIGNAL D'ACHAT (B → § 4) et ACTEURS (C → § 5) du routeur § 2 rendent
no-go ; dès qu'une moisson d'engagers est en jeu, il faut Unipile — le noter comme limite dans le
rapport, pas improviser.
💎 **Premier barreau du fallback, avant Bright Data : un `curl` nu (mesuré 04/11/2026 ; rejoué 10/11/2026 : 200, 193 Ko, JSON-LD complet, 10 commentaires sur 55 — n=2).** Le MCP
Bright Data rendait `HTTP 400` et Firecrawl refuse linkedin.com. `curl -sSL -A "<UA navigateur>"` sur
`linkedin.com/posts/…` a rendu **200, 165 Ko**, avec un `<script type="application/ld+json">`
`SocialMediaPosting` : `articleBody` complet, `datePublished`, les **commentaires** (nom de l'auteur et
texte), les compteurs de réactions et de commentaires, l'URL de l'image jointe, ainsi que les followers de
l'auteur. **Ce qu'il ne rend pas** : les `headline` et la liste des réacteurs, donc la composition (§ 5).
Cf *cas interne*.
🔴 **Ni les IMAGES jointes aux commentaires (mesuré 23/11/2026, n=1).** Le JSON-LD donne le texte du commentaire,
sans aucun champ image. Le HTML brut, lui, porte l'URL (`media.licdn.com/…/comment-image-shrink_…`). Pour la
rattacher à son commentaire, l'id de l'URL encode l'horodatage en millisecondes : 10:40:53.712, contre
10:40:54 pour le `datePublished` du commentaire. Ici, l'image portait le contenu (un organigramme d'agents) et le
texte n'en disait qu'une phrase. ⇒ `grep -o 'comment-image[^"]*'` sur le HTML brut avant de clore les
commentaires. Le JSON-LD ne rendait d'ailleurs que **2 commentaires sur 6**.
Cf *cas interne* § 4bis.
🔑 **Débloquer Unipile (même jour)** : la garde du mode auto a refusé le `find` des `.env`, puis, même
autorisé, la lecture de la clé, tant que l'humain n'avait pas **nommé le fichier**
(« lis la clé de `<mission>/.env` »). Une lecture de veille passe par **son propre compte LinkedIn**, jamais par le
compte d'un client. Demander directement cette phrase évite deux refus.

**Trois pièges qui font perdre un aller-retour chacun** (mesurés) :
- 🔴 **`curl -L` ne suit PAS un `lnkd.in`** — et il en existe **DEUX formes**, qui se lisent à deux endroits
  différents (mesuré 18/08/2026, les deux dans une même source) :

  | forme | comportement | où est l'URL finale |
  |---|---|---|
  | **`lnkd.in/p/{code}`** (post) | vrai `301` | dans le **header `location:`** — `curl -sS -D -` ; ⚠️ un `-o fichier` seul **cache le header** et rend un corps vide qu'on lit comme « source morte » |
  | **`lnkd.in/{code}`** (lien externe) | `200` + interstitielle HTML | **dans le corps**, à extraire par regex, puis filtrer `licdn.com`/`linkedin.com` (chrome de la page) |

  Sans ça, `%{url_effective}` rend le shortlink lui-même — un faux succès silencieux.
  ⚠️ Un `HEAD` sur `lnkd.in` rend **403** : toujours un `GET`.
- 🔴 **L'id porté par l'URL de partage N'EST PAS interrogeable — et le 404 ment.** Mesuré 18/08/2026 :
  `.../activity-7495…` → `GET /posts/7495…` = **404 sur 3 comptes distincts**,
  alors que le post **existe** ; son id réel est `7495…` — même milliseconde, id différent.
  Un 404 lu naïvement classe la source « supprimée » et ferme le triage sur une source vivante.
  🔬 **Contre-exemple mesuré le 08/09/2026 (n=1)** : `activity-7501…` → `GET /posts/…` = **200**,
  `social_id` identique au slug. La règle est donc « pas toujours », pas « jamais » : **tenter le GET direct
  d'abord** (1 appel), la parade ci-dessous seulement sur 404. Cf *cas interne* § 5bis.
  ⇒ **Parade (2 appels)** : lister les posts de l'auteur (`GET /users/{provider_id}/posts`) et **apparier par
  timestamp** — l'URN encode le ms epoch : `datetime.utcfromtimestamp((urn >> 22)/1000)`. Détail : *unipile*.
  🔴 **MAIS L'ÉCART N'EST PAS TOUJOURS DE QUELQUES MILLISECONDES — mesuré 19 h le 01/09/2026.**
  `lnkd.in/p/<code>` → `share-7500…` (**31/08 17:06 UTC**), alors que la page canonise vers
  `activity-7500…` (**01/09 12:15 UTC**, recoupé par le « 4h » affiché au scrape). Un appariement
  par timestamp à fenêtre serrée aurait donc rendu **zéro candidat** — et fermé une source vivante, exactement
  l'échec que la parade devait empêcher. ⇒ **apparier sur l'AUTEUR + le texte, la fenêtre temporelle en second
  critère seulement**, et jamais une égalité stricte de timestamp. Cf *cas interne*.
  ⇒ Et **canary d'abord** : avant d'annoncer l'absence, faire rendre un **200 sur un post connu-bon** au même
  endpoint. Sans ce positif, on lit sa propre cécité.
  🔴 **VARIANTE, et elle casse la parade ci-dessus — mesuré 01/09/2026.** Le `301` de `lnkd.in/p/…` porte
  dans son header `location:` un id **`share-7500…`**, alors que la page effectivement
  servie par LinkedIn porte le slug **`activity-7500…`**. Les deux ids sont **dans la
  chaîne de redirection elle-même**, avant tout appel d'API — et ils sont à **19 min 10 s d'écart**
  (06:38:21 vs 06:57:31 UTC), là où le cas du 18/08 les mettait dans **la même milliseconde**.
  ⇒ **L'appariement par timestamp ne rattrape PAS ce cas** avec une fenêtre serrée : prévoir plusieurs
  minutes de tolérance. Et **prendre l'id dans le slug de la page servie** (ou le lien `Follow` du pied
  de page), jamais dans le header `location:`. Cf *cas interne* § 2.
  🔴 **ET L'ÉCART ATTEINT 11,6 JOURS — n=4, l'ordre de grandeur change de nature (mesuré 27/11/2026).**
  `lnkd.in/p/<code>` → header `location:` **`share-7527…`** (15/11 17:29:54 UTC), page
  effectivement servie **`activity-7531…`** (27/11 07:45:47 UTC, = le `datePublished` du
  JSON-LD à la milliseconde). **1 001 754 s d'écart.** La série complète est donc : même ms (18/08) ·
  19 min (01/09) · 19 h (01/09) · **11,6 j (27/11)**. ⇒ **la « tolérance de plusieurs minutes » ci-dessus
  est périmée** : aucune fenêtre temporelle n'est sûre, le timestamp ne sert plus qu'en second critère
  après l'auteur et le texte. Le geste gratuit qui marche à tous les coups : prendre l'id dans le **slug
  de la page servie** — sur un fetch `curl`, le `@id` du JSON-LD le donne sans un appel de plus.
  Cf *cas interne* § 2.
- 💎 **ET CE 404 A UNE CAUSE NOMMÉE, qui le répare en 1 appel — mesuré 29/10/2026.** Les deux cas
  ci-dessus traitent le symptôme ; voici le mécanisme : **un id numérique NU est résolu par Unipile
  comme un `activity:`**. Or `lnkd.in/p/…` livre dans son `location:` un slug `…-ugcPost-<id>-…` —
  tapé nu, cet id **404 sur un post vivant**. Même nombre : `urn%3Ali%3AugcPost%3A<id>` → **200**,
  `urn%3Ali%3Aactivity%3A<id>` → **404**.
  ⇒ **Ordre sur un 404** : (1) GET direct nu ; (2) **re-tenter en `urn:li:ugcPost:{id}` url-encodé** ;
  (3) seulement ensuite la parade par les posts de l'auteur. Le barreau (2) coûte 1 appel et rend
  inutile un appariement qui peut rendre zéro candidat. Tableau des 4 formes : *unipile*.
- 🔴 **Il existe DEUX formes de repost, et elles se lisent à des endroits opposés du payload.** Ne jamais
  conclure « source vide » sans avoir vérifié les deux :

  | forme | signature | où est le contenu réel |
  |---|---|---|
  | **repost simple** | `is_repost: true`, `repost_id` = l'URN demandé, **`social_id` = un AUTRE id** | à la racine (`text`) — c'est déjà le post d'origine |
  | **repost commenté** | `is_repost: true`, **`social_id` == `repost_id` == l'URN demandé** | dans **`repost_content`** (objet imbriqué : `text`, `author`, `parsed_datetime`) |

  Sur un repost commenté, lire `text` seul rend **le commentaire du reposteur** — souvent une politesse de
  quelques dizaines de caractères — et on classe la source en « bruit » alors que tout est dans `repost_content`
  (mesuré 16/08/2026 : 96 caractères à la racine, l'article et sa valeur dans le champ imbriqué).
  ⇒ **Toujours `text` + `repost_content.text`**, et la suite (commentaires, réactions) se joue sur le
  `social_id` rendu, jamais sur l'URN d'entrée.
- **`mentions[]` = résolution d'entité exacte et gratuite** — les personnes/pages @-citées, avec leur URL
  LinkedIn désignée par l'auteur lui-même. C'est un candidat *causalement lié à la source*, pas un résultat
  de moteur. Alimente directement le § 5.
- **`UNIPILE_DSN` : le schéma `https://` est présent dans CERTAINS `.env` mission, pas tous** (mesuré 15/09/2026 :
  1 sur 2). Sans lui ⇒ `400` *« plain HTTP request was sent to HTTPS port »* ; en doublon ⇒ `https://https://`.
  Normaliser toujours par le `case` de *unipile* § Gestes courants.

**Archiver le raw AVANT d'extraire** (ELT, cf *linkedin-post-sourcing* § stockage). Le barème de tri
changera plus vite que la source ; re-jouer un tri ne doit jamais re-scraper.

### 🔴 Une source est une CHAÎNE, pas un objet — descendre jusqu'au fond

**Le défaut le plus coûteux de ce skill, mesuré à son 1er run réel** (16/08/2026) : la source a été déclarée
épuisée **au niveau 3 sur 5**. Chaîne réelle rencontrée :

`post` → `repost_content` (post d'origine) → `lnkd.in` → **article de blog** → **`<iframe>` YouTube** → **transcript**

Les deux derniers niveaux ont été ratés, et **le rapport ne portait aucune trace du manque** — il concluait
sur un corpus amputé sans le savoir. Faux succès silencieux, version collecte.

**Règle de descente** : à chaque niveau, chercher les porteurs de contenu du niveau suivant — liens sortants,
**médias embarqués**, pièces jointes, documents cités. **Continuer tant qu'un niveau en produit de nouveaux.**
S'arrêter quand un niveau n'apporte que du déjà-vu ou du hors-sujet — et **journaliser la profondeur atteinte
et la raison de l'arrêt**. « Je me suis arrêté au niveau 3 parce que rien n'y pointait plus » est un résultat ;
s'arrêter sans le dire n'en est pas un.

**Mesurer « du déjà-vu » — la forme est acquise, le seuil non.** Nouveauté = part des **unigrammes de mots
pleins** de l'enfant absents du parent. Mesuré sur un couple réellement redondant contre trois témoins :
**35 % pour le redondant, 61-94 % pour les autres** — la mesure sépare. 🔴 **Les bi/tri-grammes ne séparent
PAS** (90 % contre 93 %) : l'oral paraphrase l'écrit, les séquences diffèrent à fond identique. Toujours
inclure un **témoin** (un document contre lui-même doit rendre 0 %) — sans lui, on ne sait pas si l'on
mesure la redondance ou son propre bug. ⚠️ **n=4 paires : aucun seuil ne s'écrit encore**, on rapporte le
score et on laisse l'humain trancher les cas limites.

🔴 **Le média embarqué est INVISIBLE dans le texte extrait.** Convertir le HTML en texte détruit les `<iframe>`
avant qu'on les regarde. ⇒ **balayer le HTML BRUT d'abord**, puis extraire le texte.

🔴 **Et sur un post, le porteur n'est pas un `<iframe>` — c'est `attachments[]`, et il porte souvent PLUS que
le texte.** Mesuré 25/08/2026 : sur un post de 2 871 caractères décrivant une architecture, l'image jointe
(480×743, 48 Ko) portait **l'arborescence complète**, dont **quatre éléments que le texte ne mentionne nulle
part** — trois fichiers de config et surtout un composant nommé `reconciler` qui était **le mécanisme central
du système décrit**. Un triage qui lit `text` et s'arrête rend un verdict sur ~60 % de la source, sans le savoir.
⇒ **`attachments[]` est un NIVEAU de la chaîne**, au même titre qu'un lien : le télécharger et le **regarder**
(une image se lit, elle ne se grep pas).

🔴 **ET UN CHIFFRE LU SUR L'IMAGE TELLE QU'ELLE ARRIVE EST UN CHIFFRE INVENTÉ — agrandir avant de
compter (mesuré 29/10/2026, triage d'une infographie d'éditeur).** La règle ci-dessus dit de **regarder** la pièce
jointe ; elle ne dit pas à quelle échelle. Les petits textes d'une infographie — justement les
**compteurs**, qui sont ce qu'on vient y chercher pour le gate « compter dans l'artefact » — sont
rendus sous la taille lisible.

| ligne | contenu |
|---|---|
| **COMPTÉ** | GIF 480×591 (9 frames, `ffprobe -count_frames`) lu à sa taille : j'ai lu `MCP · **6** connected` au-dessus de **8** éléments listés, et commencé à écrire la contradiction « l'artefact se contredit sur ses propres compteurs ». Recadré et agrandi ×4 (`ffmpeg -vf "crop=…,scale=…:flags=lanczos"`), le même pixel dit **`8 connected`**. **L'écart n'existait pas** — et les 2 autres compteurs (`8 packs`, `8 active`) étaient justes des deux façons. **1 verdict sur 11 retourné**, par re-mesure, sans réfuteur. |
| **INFÉRÉ** | que le risque porte sur les **chiffres**, pas sur l'image entière : noms, structure et logos de la même frame avaient été lus correctement. |
| **cause rivale** | simple inattention, indépendante de la taille de rendu. **NON écartée** — un seul compteur testé dans les deux conditions. |
| **test discriminant** | relire les 3 compteurs et les 8 intitulés de la même image, à taille native puis au zoom, et compter les écarts. **NON JOUÉ**, ~3 min. |

⇒ **Le geste, 10 secondes** : avant d'écrire un nombre lu dans une pièce jointe, le recadrer et
l'agrandir — `ffmpeg -i f.png -vf "crop=L:H:X:Y,scale=4*L:-1:flags=lanczos" -y zoom.png` — puis le
relire. 🔴 **Et c'est le pire sens de l'erreur** : il fabrique une **contradiction** chez l'audité
(« son infographie ment sur ses compteurs »), c'est-à-dire exactement le défaut que ce skill apprend
à chercher. **Le faux ressemble toujours le plus à ce qu'on cherche.**
⚠️ **Niveau : prose assumée.** L'échec est silencieux (un chiffre faux dans un tableau d'écarts se
lit comme une mesure), ce qui appellerait un script — mais aucun contrôle ne peut savoir qu'un
nombre vient d'une image. Le barreau mécanisable n'existe pas ici ; c'est le seul motif légitime de
rester en bas de l'échelle.

🔴🔴 **MAIS UNE INFOGRAPHIE EST UN SUPPORT DE VENTE, PAS UNE DESCRIPTION — et c'est le retournement du même
cas.** Les repos clients **publics** du même cabinet, trouvés le lendemain par réfutation, **ne contiennent
aucun** des éléments de l'infographie : ni `state.md`, ni `decisions/`, ni `client.yaml`, ni `settings.yaml`,
ni `comms/` (plusieurs repos vérifiés, aucun élément retrouvé) ; ils portent **du code** là où le post affirme qu'il n'y en a
pas ; et ils **n'ont pas la même forme entre eux** là où le post vend une arborescence identique d'un compte
à l'autre.
⇒ **Le média jointe est une pièce à charge sur ce que l'auteur VEUT montrer, jamais une preuve de ce qui
tourne.** Une architecture dessinée se vérifie **contre l'implémentation** ou ne se retient pas : c'est la même
loi que « la démo contredit la revendication », appliquée un cran plus tôt — ici la vérification coûtait
**2 appels d'API gratuits**. Cf *cas interne* § 11.2 (le § 1 du case décrit l'infographie ; c'est le § 11.2 qui la démentit).

🔴 **Et ce balayage ne doit porter AUCUNE sémantique.** Piège mesuré le 16/08/2026 sur le même fichier :
une regex à liste de fournisseurs (`youtube|vimeo|wistia|loom`) rend **2 URL** ; un balayage sans aucune
liste rend **91 URL absolues, 159 valeurs d'attribut, 24 hôtes distincts** — et trouve en prime une balise
`<video>` que la liste ignorait. **Une liste de fournisseurs est incomplète par construction et le restera :
il y aura toujours un Spotify, un Google Slides, un PDF, un Notion.** Le collecteur n'énumère donc pas les
cas — **il n'énumère rien** :

```bash
grep -oE 'https?://[^\s"'"'"'<>\\)]+' page.html | sort -u          # toute forme d'URL
grep -oiE '(href|src|data-src|content|poster|action)="[^"]+"' page.html | sort -u
grep -oiE '<(iframe|video|audio|embed|object|source|track)\b' page.html | sort -u
```

⇒ **Le collecteur sur-collecte au maximum, le juge coupe.** Sur cet article, 91 URL dont l'essentiel est du
CDN, des favicons, `swiper.js`, de l'analytics : le tri est un travail de jugement, pas d'extraction, et il
se fait **après**, en lot, avec le contexte du parent (§ 7).

### 💎 Le NŒUD JACKPOT — chercher un index publié avant de descendre page par page

Mesuré 16/08/2026 sur un site Framer : le balayage a rendu **267 URL absolues et ZÉRO chemin interne**
(routage JS). Une descente par les liens n'aurait trouvé **aucune** page de contenu. Mais le balayage —
parce qu'il n'énumère rien — avait ramassé
`framerusercontent.com/sites/{siteId}/searchIndex-*.json` : **333 Ko, 68 pages, avec `title`, `h1`…`h6`,
`p` (les paragraphes) et `url`**. **Un appel a remplacé 68 fetches.**

🔴 **Règle** : quand un balayage rend beaucoup d'URL mais **zéro chemin interne**, ne pas conclure « site
vide » ni sauter au navigateur. Chercher d'abord un **artefact d'index publié par la plateforme** —
`searchIndex-*.json` (Framer), `sitemap.xml`, `feed.xml` / `rss`, `/api/*.json`, `__NEXT_DATA__`,
`/wp-json/wp/v2/posts` (WordPress), `/api/v1/archive?search=<terme>` puis `/api/v1/posts/{slug}` → `body_html`
(Substack, **marche aussi sur domaine custom** — mesuré 15/09/2026 : 1 appel a rendu les 20 articles candidats
avec date + `wordcount` ; l'original d'un post « crédité » identifié en greppant 6 corps candidats ; ⚠️ l'archive rend un **objet `{"posts": [...]}`**, pas une liste — mesuré 10/11/2026). C'est moins cher, plus complet
et plus stable qu'une descente.

⚠️ C'est aussi le cas « appli rendue en JS » que ce skill disait prédit mais jamais observé : il est
maintenant **observé**, et **le remède n'était pas un navigateur** — c'était un fichier d'index. Ne pas
câbler le navigateur en premier réflexe.

**Couper le bruit : l'intersection inter-pages — puissante sur un cas, cassée sur les deux suivants.**
Sur un blog structuré, une denylist (extensions + hôtes CDN) ne coupe que **39 %** et laisse 56 URL de
chrome, là où **intersecter avec une page SŒUR coupe 94 %** (147 → 9) en préservant le nœud de contenu,
pour **1 fetch**. *Le boilerplate est ce qui se répète d'une page à l'autre.*

🔴 **MAIS CE 94 % EST UN n=1, ET LES DEUX RÉCOLTES SUIVANTES L'ONT CASSÉ — ne pas en faire le filtre
principal :**

| Récolte | Ce qui s'est passé |
|---|---|
| Blog structuré | 94 % coupés, nœud de contenu préservé ✅ |
| Site d'étude chiffrée | 🔴 **la page sœur choisie rend un `301`** — filtre indisponible, repli denylist obligatoire |
| Petit site de portfolio | 🔴 **FAUX NÉGATIF** : les 4 pages de cas ont été coupées **parce que la home les liste aussi**. Sur un petit site, **le contenu se répète autant que le boilerplate** |

⇒ **La sœur doit être du MÊME TYPE** (`/cas-clients/x` contre `/cas-clients/y`), **jamais la home** — et il
faut vérifier qu'elle rend bien un 200. **1 succès sur 3 essais réels.** Traiter l'intersection comme une
**heuristique à valider par récolte**, pas comme une règle : la denylist reste le socle, l'intersection est
un bonus quand une vraie page sœur existe. Cf *cas interne* § 11.1.

⚠️ **Ce que le balayage ne peut PAS atteindre — et c'est là que l'agent est irremplaçable.** Un pointeur
vers du contenu **sans URL dans le DOM**, et tout ce qu'un front rendu en JS n'expose pas dans le HTML brut
(⇒ re-fetch navigateur, sur condition détectable : ratio texte/markup anormalement bas). Aucune regex ne
l'énumérera : c'est une lecture du TEXTE, avec une autre question — *« quel contenu est désigné ici sans
être lié ? »*, pas *« quel lien suivre ? »*.

**Mesuré sur 18 posts LinkedIn réels** (4 seulement portent une URL) : **6 sur 18 désignent un contenu sans
donner son lien**, soit **la moitié des posts sans URL**. La classe est réelle et fréquente. Deux formes,
et elles ne se traitent pas pareil :

| Forme | Part mesurée | Traitement |
|---|---|---|
| **Artefact nommé ou décrit, sans URL** (« ce fichier de 65 lignes » + un auteur nommé ; « quelqu'un a open-sourcé ce système, MIT, Go ») | 2/6 | ✅ **résoluble** par recherche web — devient un nœud normal de l'arbre |
| 🔴 **Comment-gating** (« commente X et je t'envoie le lien en DM ») | **4/6** | 🔴 **NE PAS SUIVRE.** Le contenu n'est livrable qu'en commentant ou en DM — un geste que le § 6 interdit |

🔴 **DÉTECTER ET RAPPORTER, JAMAIS ENGAGER.** Un pointeur comment-gated se note comme nœud de l'arbre
marqué **`atteignable seulement par engagement — décision humaine`**, et la branche s'arrête là. C'est un
résultat, pas un échec : les deux tiers des pointeurs implicites sont hors d'atteinte **par construction**,
et un moteur qui l'ignore finit par commenter des posts au nom d'un compte.

⚠️ **Le 33 % est un PLAFOND** : 16 des 18 posts venaient d'un même auteur, marketeur de contenu pratiquant
le comment-gating — le meilleur cas pour cette classe. Cf *cas interne* § 11.3.

💎 **MAIS AVANT DE FERMER UNE BRANCHE COMMENT-GATED : LIRE LES COMMENTAIRES — le gate est souvent levé par
l'émetteur lui-même.** Mesuré 26/08/2026 : un post promettait la liste complète, la source et le guide
contre un commentaire — branche fermée par la règle ci-dessus… sauf que **l'auteur avait publié
l'URL en clair dans le commentaire n°1**, peu après le post. Le contenu était **public tout en étant vendu comme gated** : le gate sert à capter ceux qui
commentent, le lien sert à ne pas perdre ceux qui lisent. **1 appel `GET /posts/{social_id}/comments`** a
débloqué toute la source — un repo sous licence libre de plusieurs centaines de fichiers, additif 15/15.
⇒ **Le geste ne viole rien** : on lit un commentaire public, on n'en poste pas. La règle « détecter et
rapporter, jamais engager » est intacte ; ce qui change, c'est qu'**« gated » est une affirmation de
l'auteur, pas un fait vérifié** — et elle se vérifie pour le prix de l'appel qu'on fait de toute façon
pour la composition (§ 5). Cf *cas interne* § 1.
💎 **Second endroit où le gate se lève : le SITE de l'auteur (mesuré 14/11/2026, n=1).** Post « commente
SERVEUR et je t'envoie mon guide », aucun lien en commentaire. Le guide était listé sur la page d'index de
son sous-domaine `ressources.` (12 fiches, 1 fetch), trouvé depuis le lien du live posté en commentaire.
⚠️ Le gate n'y est pas levé, il **change de nature** : commentaire → formulaire email. La fiche publique
rend quand même la taille, le format et la liste des fichiers du zip, ce qui suffit souvent au verdict.
Le contenu reste « atteignable seulement par engagement ». Cf *cas interne* § 2.
✅ **n=2 (25/11/2026)** : post « Comment "CLAUDE" and I'll send it over », 0 lien en commentaire (7 lus dans le JSON-LD).
Une recherche web sur le **titre lu dans l'image jointe** a rendu la page du guide sur le site de
l'éditeur : intro + 1 section libres, 10 sections derrière email. Même nature que le n=1 (commentaire → formulaire email), mais trouvé
par le **titre de l'attachment**, pas par un lien du post.

### 🔴 Un `200` ne prouve pas qu'il y a du contenu — mesurer le ratio texte/markup

Mesuré sur 8 nœuds réels : contenu véritable à **1,8 – 5,1 %** de texte sur octets bruts (9ᵉ cas
20/08/2026 : article Next.js réel à **1,4 %** — le contenu peut frôler le seuil, ne pas resserrer la
bande), nœuds sans texte
à **0,0 – 0,2 %**. Un seuil ~1 % détecte « ce 200 ne porte rien ». **2 nœuds sur 8 étaient dans ce cas** :
sans cette vérification, la branche est coupée et enregistrée comme « vide » — le faux succès silencieux
appliqué à la collecte.

🔴 **Mais le ratio SÉPARE sans DIAGNOSTIQUER, et la cause commande le traitement :**

| Cause | Ce qu'on lit dans le peu de texte reçu | Traitement |
|---|---|---|
| **stub de redirection douce** | « You will be redirected in a few seconds… » | **couper** — pas de contenu, la cible est du déjà-vu |
| page média | titre + chrome de la plateforme | pipeline sous-titres (ci-dessous) |
| appli rendue en JS | coquille d'app, marqueurs `__NEXT_DATA__` / `id="root"` | re-fetch navigateur |
| 🔴 **challenge anti-bot** (4ᵉ cause, observée 20/08/2026) | **`403`** + *« Just a moment… Enable JavaScript and cookies to continue »*, ratio **0,01 %** sur **679 Ko** de corps | **couper et journaliser** — ni navigateur, ni retry : le corps est gros (le ratio seul ne le distingue pas d'une app JS), c'est le **texte** qui tranche |

⇒ **Le code FLAGGE (le ratio), l'agent CLASSE (les 100-300 caractères obtenus).** Ne pas câbler « ratio bas
⇒ navigateur » : mesuré, **2 des 3 nœuds à bas ratio étaient des stubs de redirection**, où un navigateur
est pure dépense. 🔴 **Le cas « appli JS » est désormais OBSERVÉ** (31/08/2026) —
**1 655 octets, 22 caractères de texte, ratio 1,33 %, `<body><div id="root"></div>`, bundle `/assets/index-*.js`
(app Lovable/Vite)**. ⚠️ **Et il a failli être mal classé** : à 1,33 % il tombe DANS la bande « contenu réel »
(1,4-5,1 %) — **le ratio ne le sépare pas**, parce qu'un corps minuscule fait un ratio normal. Ce qui l'a
tranché, c'est **le HTML brut** : un `<div id="root">` vide + un bundle JS. ⇒ sur un nœud à corps **petit**
(< ~5 Ko), le ratio ne décide rien : lire la balise racine. Le remède reste optionnel — ici la meta suffisait
à juger le nœud hors périmètre, et **aucun navigateur n'a été câblé**.

**Autres échecs vus sur le même échantillon** : `HTTP 403` sur un asset CDN (hotlink protection — couper,
journaliser) · **le lien de la page vers elle-même** (dédup obligatoire contre les nœuds déjà visités —
oublié dans la 1ʳᵉ implémentation, il se re-fetche tout seul).
**Coût réseau réel** : 8 fetches, médiane ~350 ms, ~3 s au total. **La partie chère d'une descente n'est
pas le réseau** — c'est le jugement. Dimensionner sur les agents, pas sur les requêtes.

### 🔴 GATE « RÉSUMÉ IA » — la surface la plus visible d'un enregistrement est la plus trompeuse

Quand la source est un **enregistrement** (Fireflies, Fathom, Gong, Otter…), la plateforme affiche un résumé
généré. Il est gratuit, structuré, horodaté — et **il transforme systématiquement les aveux en réalisations**.
Mesuré 21/08/2026 sur une session d'une heure, **3 cas sur 3** :

| Ce que dit le résumé IA | Ce que dit le transcript |
|---|---|
| l'outil interne est présenté comme en usage | l'intervenant dit qu'il ne s'en sert presque pas en interne |
| un outil présenté comme un choix d'outillage | l'intervenant dit qu'il n'y a pas de bonne raison à ce choix |
| une fonction présentée comme reposant sur un modèle | l'intervenant dit que c'est un prompt, et qu'elle n'a jamais abouti |

⇒ **DESCENDRE AU TRANSCRIPT OU NE RIEN CONCLURE.** Sans cette descente, on rapporte un acteur **trois crans
plus avancé qu'il ne l'est** — et sur un dossier concurrent, c'est une erreur qui se paie en positionnement.
⚠️ Le résumé reste utile pour **cartographier** (sections horodatées = table des matières gratuite) ; il ne vaut
rien comme **preuve**. Toute citation se prend dans le transcript, et se re-vérifie au `grep -c` avec un canary
négatif (une phrase qui ne doit PAS y être) — sinon on mesure sa propre crédulité.

**Récupérer un transcript Fireflies sans compte** (mesuré 21/08/2026) : la page `/view/…` est une appli Next.js
(ratio texte/markup **0,18 % sur 177 Ko**). Deux artefacts d'index, dans cet ordre — `__NEXT_DATA__` de `/view`
porte **le résumé complet** ; le payload RSC (`self.__next_f.push`) de `share.fireflies.ai/embed/meetings/{id}`
porte **les captions** (mesuré : 888 captions, 10 572 mots). 🔴 **Aucun navigateur n'a été nécessaire** — c'est
la 2ᵉ fois que le cas « appli rendue en JS » se résout par un fichier d'index et non par un navigateur.

**Récupérer un transcript YouTube — les trois pièges, tous rencontrés :**
- `api/timedtext` (les `baseUrl` de `captionTracks`) rend **HTTP 200 avec 0 octet** : gated, et **le 200 ment**.
  Ne jamais lire un `200` comme une réussite sans regarder la taille du corps.
- `yt-dlp` par défaut échoue en `The page needs to be reloaded` ⇒
  `python3 -m yt_dlp --skip-download --write-auto-subs --sub-langs "en.*" --sub-format json3/vtt
  --extractor-args "youtube:player_client=android" -o "v.%(ext)s" <url>` **passe** (testé : `ios`,
  `web_embedded`, `mweb` échouent tous les trois différemment).
- Python 3.9 système plafonne `yt-dlp` à une version ancienne (support 3.9 abandonné) — le `player_client`
  contourne ; si un jour ça casse, c'est la piste à re-tester en premier.
- **(29/09/2026, n=1)** `python3` = Homebrew 3.14 **sans** `yt_dlp` ⇒ `/usr/bin/python3 -m yt_dlp`. Sous-titres `en`
  en **HTTP 429** ; la langue d'origine (`--sub-langs "fr-orig"`) est passée au 2ᵉ essai — demander d'abord
  la langue de la vidéo, la traduction auto est un appel de plus. Et le client `android` sans PO token ne
  rend que le **format 18 (360p)** : le texte des écrans montrés (fiches, dashboards) y est illisible ⇒
  **des captures faites par l'humain aux timestamps des chapitres coûtent moins et rendent plus** qu'un
  téléchargement vidéo. Le transcript seul perd ce qui est montré à l'écran : le dire dans le verdict.

⚠️ **Un niveau peut être redondant — et ça ne se sait qu'après l'avoir récupéré.** Ici le transcript
n'ajoutait que la décomposition du geste montré à l'écran. **« Probablement redondant » n'est pas un motif
de non-collecte** : c'est bon marché, et c'est le seul moyen de le savoir.

---

## §2 — Le routeur : quatre questions NON exclusives

Les poser dans cet ordre, et **ne pas s'arrêter à la première vraie**. Sur les deux cas connus, deux branches
étaient vraies à chaque fois. Une source qui n'en déclenche aucune est **du bruit** — verdict, pas échec.

| # | Question | Si oui → |
|---|---|---|
| A | **ARTEFACT récupérable** — repo, outil, dataset, prompt pack, script : quelque chose qu'on peut cloner, installer, interroger | § 3 |
| A′ | **SAVOIR** — étude de cas, retour d'expérience, article, thread, conférence : un **mécanisme décrit** qu'on ne peut que lire et adapter | § 3bis |
| B | **SIGNAL D'ACHAT** | § 4 |
| C | **ACTEURS** — auteur, engagers, personnes @-citées | § 5 |

> 🔴 **A et A′ ne se confondent pas, et c'est le défaut qui a fait rater une source entière** (16/08/2026).
> Une étude de cas n'est ni un repo, ni un dataset, ni un script — la première version de ce skill la routait
> mécaniquement vers « bruit », alors qu'elle portait **100 % de la valeur de la source**. Les deux branches
> ne partagent aucun gate : A se vérifie par appels d'API sur un dépôt, **A′ n'a rien à interroger** et se
> juge sur qui parle, ce qui est mesuré, et ce qui est réimplémentable.

---

## §3 — Branche ARTEFACT : est-ce réel, vivant, sûr, et additif ?

🔴 **« Nous n'avons pas X » ne s'écrit qu'avec la ligne `corpus scanné` de `scripts/additivite.py`.**

```bash
python3 ~/brain/scripts/additivite.py --mots "<terme>" "<synonyme>"   # exit 0 = déjà là · 1 = absent · 2 = scan partiel
# 🔴 Le <terme> est le vrai gate, pas le drapeau. Chercher le mot de LA SOURCE au lieu du geste sous les
#    formes du CORPUS a produit 4 verdicts d'absence faux sur 4 le 25/08 : `decisions/` (l'arborescence du
#    concurrent) rend 0, quand le brain écrit `DECISIONS_<tache>.md` dans 4 fichiers. Mesuré le 26/08 :
#    `--mots` et le mode défaut rendaient le MÊME verdict 4 fois sur 4 — le drapeau n'y était pour rien.
#    ⇒ traduire le geste AVANT de chercher (2 formes, dont une dans la convention de nommage du brain),
#      et lancer le scan AVANT d'écrire (sinon il trouve vos propres lignes). Cf *anti-blindspot-gates* § Gate 10.
```
<!-- chemin ABSOLU : le relatif `scripts/…` ne résout ni depuis le cwd mission ni depuis
     ~/.claude/skills/pillage/ (Errno 2 payé le 20/08/2026 — le script n'est PAS dans le skill) -->.

Coller sa ligne `corpus scanné : N fichiers` dans le livrable. Sans elle, l'assertion d'absence ne s'écrit pas.

🔴🔴 **ET LE SCAN SE JOUE SUR `~/brain`, JAMAIS SUR LE CWD — un worktree est une PHOTO ANCIENNE
du brain.** Mesuré 20/08/2026 : le **même fichier**, dans deux checkouts du même dépôt, à la même seconde —
un même playbook fait **174 lignes / 14 occurrences d'un terme** sur
`~/brain` (branche de travail), et **73 lignes / ZÉRO occurrence** dans le worktree où
tournait la session. Un triage rendu depuis son propre répertoire de travail aurait donc écrit **« le brain
n'a rien sur ce terme »** — et bâti tout son verdict d'additivité sur cette absence. Le même écart touchait cinq autres fiches.
⇒ **Deux gestes, mécaniques** :
```bash
git -C ~/brain branch --show-current    # la branche qui a produit les chiffres, à écrire dans le livrable
grep -rn "<terme>" ~/brain/skills ~/brain/playbooks   # chemin ABSOLU, jamais relatif
```
**Toute citation ligne-numérotée porte sa branche**, sinon elle est irreproductible d'un checkout à l'autre.
⚠️ Le signal est souvent **déjà affiché au démarrage** (« N worktrees à vider ») — le lire comme une menace
sur la MESURE, pas comme du ménage.

🔴 **Et vérifier que le scan a reçu ses mots.** Mesuré le même jour : `read -a` (inexistant en zsh) a fait
tourner **4 appels sur une liste vide**, qui ont rendu « **DÉJÀ PRÉSENT : 92 627 occurrences dans 424
fichiers** » — un verdict d'apparence normale sur une requête inexistante. Le script affiche la ligne
`terme(s) : …` : **la relire avant de lire le compteur**, sinon on mesure son propre bug.
🔴 **ET LE MÊME BUG EXISTE À L'ENVERS, EN zsh — mesuré 29/10/2026.** Le cas du 18/08 passait une liste
**vide** et rendait un faux « DÉJÀ PRÉSENT » ; celui-ci passe **un seul terme-phrase** et rend de faux
**« absent »** — la direction la plus coûteuse, puisque « on n'a pas ça » est exactement ce que ce gate
protège. Cause : **zsh ne découpe pas une expansion non quotée** (pas de `SH_WORD_SPLIT`), donc
`--mots $mots` avec `mots="hook structure"` passe **UN** argument, compilé en regex de phrase
`\b(?:hook structure)\b` — introuvable. Mesuré : `hook` seul = **84 fichiers** ; `hook structure` =
« absent des 726 fichiers ».
💎 **Le détecteur est gratuit et DÉJÀ IMPRIMÉ** : le script joint ses termes par ` · `
(`scripts/additivite.py:95`). Donc `terme(s) : hook · structure` = 2 termes reçus ;
`terme(s) : hook structure` (espace nue) = **1 seul**, et le scan ne mesure rien. **Lire le
SÉPARATEUR, pas seulement la ligne.**
⇒ Passer les termes **quotés un par un** (`--mots "hook" "structure"`), jamais une variable non quotée.
**Le dénominateur ne se recopie JAMAIS à la main** — mesuré deux fois sur la même faute : le 18/08 un triage
a jugé l'additivité contre `skills/` seul et déclaré « registre absent » une capacité qui était une **offre
productisée**, écrite dans `playbooks/` ; le 19/08 le correctif rédigé pour l'empêcher codait
en dur un total **faux d'un facteur 2,3**, parce qu'un glob `tools/*.md` ne voit pas les sous-dossiers
(63 fichiers sur 185). *Le remède portait la faute qu'il soignait.* Un compteur en prose est faux avant d'être lu.
⚠️ Et lire les hits : `resell` matche dans « **relationship** » — sans `--mots`, ce faux positif a failli
faire jeter une pépite valide le 19/08. **Présence lexicale ≠ même geste.**
Détail : *cas interne* § 5.

🔴 **UN « DÉJÀ PRÉSENT » MASSIF N'EST PAS UNE RÉPONSE — c'est le signal qu'il faut re-scanner par GESTE.**
Distinct du piège ci-dessus (là, le scan tournait sur une liste vide) : ici le scan est **correct** et son
compteur est **vrai**. Mesuré 26/08/2026 sur un artefact HubSpot : `--mots "hubspot"` rend **501 occurrences
dans 106 fichiers** sur un corpus de 449 — verdict brut « on a déjà ça ». **Faux.** Re-scanné **geste par
geste** (dedupe, hard-bounce, lead scoring, tiers ICP, smart lists, round-robin, deal rotting, data decay,
RGPD, permission sets, forecasting, attribution), l'artefact était additif **15 sur 15**. La raison est
structurelle : nos fiches portaient la **méthode d'accès** à l'outil, les leurs un **catalogue de gestes**
sur l'objet — deux axes qui partagent tous leurs mots-clés et **ne se recouvrent presque pas**.
✅ **Deuxième occurrence, même famille d'artefact, 02/09/2026** : sur le CLI officiel HubSpot, le
scan par gestes (`pipeline snapshot`, `briefing quotidien`) a rendu **absent des 488**, alors qu'un
corpus HubSpot était déjà sur disque — parce qu'il portait l'axe *construire des rapports DANS
HubSpot* quand le nouvel artefact portait *sortir les chiffres HORS de HubSpot*. **Deux axes qui
partagent tous leurs mots-clés et ne se recouvrent presque pas.** Prouvé par
*cas interne* § 6.
⇒ **Le nom de l'outil est le PIRE terme de scan quand l'outil est déjà dans notre stack** : il rend toujours
« déjà présent », par construction. Scanner les **gestes** (verbes + objets métier), pas la marque. Et un
compteur à trois chiffres se lit « je n'ai pas encore posé la bonne question », jamais « c'est réglé ».

🔴 **ET LE SCAN SE CONTAMINE LUI-MÊME SI ON L'A LANCÉ APRÈS AVOIR COMMENCÉ À ÉCRIRE.** Mesuré le même jour,
attrapé en relisant les hits : un re-scan élargi a remonté comme preuve d'antériorité **une ligne écrite dix
minutes plus tôt par la session elle-même** (l'énumération des gestes pillés, posée dans la fiche de l'outil
juste avant). Elle était indiscernable d'une entrée du corpus.
⇒ **Faire le scan d'additivité AVANT toute écriture dans le brain** — c'est aussi l'ordre naturel, puisque le
verdict décide de ce qu'on écrit. Si le scan doit être rejoué après coup, **exclure explicitement les
fichiers touchés dans la session** (`git status --short` en donne la liste) ou relire chaque hit.
✅ **REPRODUIT LE 02/09/2026 — et cette fois trouvé par le VÉRIFICATEUR, pas par l'auteur.** Un case
annonçant `corpus scanné : 488 fichiers` en rendait **490** le lendemain de sa propre écriture : ses
deux fichiers neufs étaient entrés dans le corpus qu'ils mesuraient. Rejoué, il rendait « DÉJÀ
PRÉSENT » **sur lui-même** — donc une instruction **non reproductible pour son lecteur**, le défaut
le plus coûteux d'un case et le plus invisible à la relecture. Parade retenue, en plus de l'ordre :
écrire le chiffre **avec sa date de mesure** ET la commande qui l'exclut
(`… | grep -v <slug> | wc -l`). Prouvé par *cas interne* § 6.
⚠️ **Et la commande de rejeu doit matcher comme le script** : `--mots` encadre chaque terme de `\b`
(`scripts/additivite.py:69`), un `grep -rniE` nu non. Mesuré 15/09/2026 : même liste de termes, script
« absent », `grep -E` **1 hit** (« re**définir l'ICP** »), `grep -wE` **0**. ⇒ rejouer avec **`grep -rniwE`**.
Cf *cas interne* § 3.
⚠️ **NIVEAU — geste À FAIRE, pas fait.** L'échec est **silencieux** : un corpus contaminé rend un verdict
d'apparence normale, et rien ne le signale. Par la grille du brain, il appelle donc un **contrôle mécanique**,
pas ce paragraphe : `scripts/additivite.py` devrait imprimer, à côté de son compteur, le nombre de hits vivant
dans un fichier **modifié depuis moins de N heures**. Tant que ce n'est pas écrit, cette règle est rangée un
cran trop bas. Prouvé par *cas interne* § 4.

**Écrire NOTRE stack en une phrase AVANT de regarder l'artefact.** Sans ça, « utile » n'a pas de définition et
tout paraît intéressant. La bonne question n'est jamais « est-ce bon ? » mais **« ajoute-t-il une capacité que
nous n'avons pas ? »** — c'est cette formulation qui a fait tomber 7 artefacts sur 9 sur le cas fondateur.

### 💎 Lire l'ICP de l'artefact en 3 signaux — ~30 s, avant de projeter notre usage

Un outil est bâti pour quelqu'un. Si ce n'est pas nous, l'usage reste possible mais il est **détourné** — et
**on n'a aucune influence sur la roadmap**. Trois signaux suffisent, tous en page d'accueil :

| signal | ce qu'on lit | mesuré sur un outil réel (19/08/2026) |
|---|---|---|
| **témoignages** | qui parle, avec quel titre | **12/12 = ingénieurs ou CTO d'éditeurs** |
| **tâches d'exemple** | ce que le produit se donne à faire | **toutes dev** : fix onboarding crash, billing webhooks, refactor auth flow, bump dependencies |
| **unité de sortie** | ce que le produit rend à la fin | **un diff qui devient une PR** (+393 −42, 5 files) |

**Zéro signal GTM / RevOps / data ops sur les trois** ⇒ verdict : usage **détourné assumé**, et zéro influence
roadmap. Ça ne dit pas « ne pas s'en servir » — ça dit **ne pas compter dessus** pour que le produit évolue
vers notre besoin, et **ne pas l'écrire dans le brain comme un outil de notre métier**.

🔴 **Et un 4ᵉ signal, que les trois autres ne donnent pas : le DIFFÉRENCIANT de l'artefact est-il un besoin du destinataire ?**
Mesuré 30/09/2026 (n=1, un outil de « config as code » pour CRM) : ICP lu « natif » (agences + agents), 4 douleurs vraies appariées,
verdict « à l'essai ». Retourné en **veille** par deux questions du destinataire : *« ce n'est pas ce que je pourrais faire avec une
skill ? »* puis *« qui a besoin de ça sur plusieurs portails ? »*. Les douleurs appariées étaient réelles, mais se couvraient
par un script ; ce que l'outil apporte **en propre** (même modèle synchronisé sur N portails) sert le métier de son auteur,
pas des missions sur mesure. ⇒ avant le verdict, écrire une ligne : **« ce que ça fait qu'un script de 100 lignes ne fait pas »**,
puis demander **qui a ce besoin-là**. Si ce n'est pas le destinataire, c'est de la veille, quelles que soient les douleurs cochées.
⚠️ Laissé en prose : échec bruyant, rattrapé par le destinataire en deux messages. Cf *cas interne*.

### Les gates déterministes, dans l'ordre de coût croissant

Aucun n'est un taux : ce sont des **faits d'API**. C'est pour ça qu'ils s'écrivent à n=1.

1. 🔴 **1 appel avant tout clone** — `gh api repos/OWNER/NAME` → si `size` < 50 Ko **ou** `languages` vide ⇒
   **README-only, stop.** (A tué une « alternative à [outil connu] » à 15 ★ contenant 0 octet de code.)
   ⚠️ **Exception : un pack de SKILLS/prompts n'a pas de langage, par nature** (27/10/2026) —
   sur un pack réel : `size` 38 Ko, `languages` `{}`, et pourtant **2 `SKILL.md` de 18,8 et 47,9 Ko**,
   l'objet entier de la source. Le gate tel qu'écrit l'aurait tué. ⇒ sur `languages` vide, lister les blobs
   (`git/trees/HEAD?recursive=1`) : des `.md` d'instructions substantiels hors README = artefact, pas vitrine.
   🔴 **MAIS `size` SE TRUQUE TOUT SEUL — les assets le gonflent, et le gate passe à côté** (mesuré 20/08/2026,
   sur un dépôt réel) : **3 187 Ko** au compteur — dix fois le seuil — pour **18 Ko de TypeScript
   et 11 fichiers**. Le poids était dans `assets/manifesto/` (6 PNG).
   ⇒ **Ne jamais lire `size` seul.** Le couple qui ne ment pas, 2 appels :
   ```bash
   gh api repos/OWNER/NAME/languages                                    # octets de CODE, pas d'assets
   gh api "repos/OWNER/NAME/git/trees/main?recursive=1" \
     -q '[.tree[]|select(.type=="blob")]|length'                        # FICHIERS, pas entrées d'arbre
   ```
   🔴 **Le `select(.type=="blob")` n'est pas cosmétique** : `.tree|length` compte aussi les répertoires. C'est
   exactement l'erreur qui a fait écrire « 14 fichiers » pour un dépôt qui en a **11** (+ 3 répertoires).
   Quelques dizaines de Ko de code **ou** moins de ~20 fichiers ⇒ README-only **quel que soit `size`**.
   ⚠️ **L'écart `size` ↔ code va bien au-delà du facteur 177 de ce cas** : mesuré 20/08/2026 sur
   un second dépôt, **`size: 513 660` Ko (≈513 Mo) pour 387 Ko de TypeScript** —
   **facteur ~1 300**. Ici le dépôt est bien réel (201 blobs, 50 `SKILL.md`), mais le chiffre qui le dit est
   `languages`, jamais `size`. **`size` ne borne rien, ni par le haut ni par le bas.**

   🔴🔴 **ET SURTOUT — LE PIÈGE QUI A COÛTÉ LE VERDICT ENTIER, mesuré le même jour :** ce gate a rendu
   « dépôt-vitrine, éditeur sans traction ». **Faux.** Le produit vivait ailleurs, sur deux surfaces jamais
   regardées : l'**org GitHub de la société** (monorepo privé — on n'auditait que le compte
   *perso* du fondateur) et **npm**, où le paquet de l'éditeur portait **117 versions, 3 publications dans la
   seule journée, 4 133 téléchargements/7 j**. ⇒ Avant tout verdict de vitalité sur un éditeur :
   ```bash
   gh api users/LOGIN/orgs -q '.[].login'        # l'org société ≠ le compte perso du fondateur
   gh api orgs/ORG/repos  -q '.[].name'
   curl -s "https://api.npmjs.org/downloads/point/last-week/<paquet>"   # la SEULE mesure non déclarative
   ```
   **Les téléchargements npm/PyPI sont le seul chiffre d'usage qu'un éditeur ne rédige pas.** Les chercher
   coûte 30 s et vaut plus que tout le reste de la fiche.

   🔴🔴 **LA SURFACE OUBLIÉE N'EST PAS L'ORG — C'EST LE COMPTE DE L'AUTRE FONDATEUR.**
   Mesuré 25/08/2026, **même mode d'échec que le cas précédent cinq jours plus tôt, règle déjà écrite
   juste au-dessus** : compte perso du dirigeant (des repos morts), les orgs de la société (**0 repo public**), npm
   (**0 paquet**) ⇒ verdict rendu « aucun artefact sur les registres de code ». **FAUX.** Le
   **co-fondateur**, dont le nom était **déjà écrit dans le dossier concurrent produit par le
   même triage** — portait **plusieurs repos PUBLICS** (`private:false`, lisibles **sans authentification**), un par
   client, dont la description disait **exactement l'objet du post audité.**
   ⇒ **Deux appels gratuits qui auraient tout changé**, à passer AVANT d'écrire un négatif :
   ```bash
   gh api "search/code?q=<marque>"            # cherche la MARQUE dans le code de tout GitHub
   curl -s https://api.github.com/users/<cofondateur>/repos   # sans auth : ce que voit n'importe qui
   ```
   💎 **La règle générale** : un négatif ne vaut que pour les surfaces balayées. « 0 sur ces 5 surfaces »
   ne s'écrit **jamais** « aucun artefact » — et la liste des personnes à balayer se prend **dans son propre
   livrable** (l'équipe est déjà résolue dans le dossier acteurs), pas dans sa mémoire.
   ⚠️ Le site de l'éditeur reste une surface à balayer (`grep -oiE 'href="/[^"]*"'`) — ici 31 guides dont deux
   « Claude skills » — mais **email-gated** : *« Get Your Copy → Email Address → download link by email »*.
   Pendant web du comment-gating du § 1, même traitement : nœud marqué **« atteignable seulement par
   engagement — décision humaine »**, branche fermée, **jamais** d'email donné à un concurrent au nom de la
   maison. ⚠️ **Ne pas prendre ce gating pour l'explication du négatif** : c'est cette confusion qui a fait
   corriger dans la mauvaise direction (« l'artefact vit hors des registres ») alors que le trou était sur
   GitHub. Cf *cas interne* **§ 11.1** — ⚠️ le § 3 du case est marqué
   FAUX, ne pas le citer.

6bis. 🔴 **`description` ≠ README ≠ contenu — trois surfaces, trois vérités, et la plus visible est la plus périmée.**
   Mesuré 20/08/2026 : la même erreur commise **4 fois dans un seul livrable**, dont une colonne intitulée
   « citation littérale (README) » remplie **sans qu'un seul README ait été ouvert** — elle citait le champ
   `description` de l'API. Écarts réels constatés sur un même projet : la `description` annonçait « 14 skills
   + Notion template » (périmée de 2 mois, le Notion avait été remplacé par Obsidian), le README disait **19**
   et les nommait, un dépôt voisin disait **10**, l'arbre git en portait **20**. Et le verdict « le README
   survend » visait en réalité la `description` — **le README, lui, était honnête** et posait la frontière
   open/fermé trois fois.
   ⇒ **Une citation ne s'écrit qu'après `gh api "repos/O/N/contents/README.md" -H "Accept: application/vnd.github.raw"`.**
   Sans cet appel, la ligne s'étiquette « champ `description` (métadonnée, potentiellement périmée) », jamais « README ».

6ter. 🔴 **Un CANARY valide l'INSTRUMENT, jamais l'ESPACE DE RECHERCHE.**
   Mesuré 20/08/2026 : quatre noms de paquets npm devinés (quatre variantes plausibles du nom de l'éditeur), quatre 404, conclusion écrite « le paquet n'existe pas ». Un canary avait pourtant été joué
   — un paquet connu-bon rendait 200 — et il avait « validé » la sonde. **La sonde marchait ; c'est la
   requête qui était inventée.** Le vrai nom était **écrit dans la documentation du projet**.
   ⇒ Un identifiant (paquet, endpoint, slug, dataset) **se prend à la source** — commande d'install du README,
   `package.json`, `bin`, repos de l'org — **il ne se devine jamais**. Et une affirmation d'absence fondée sur
   des identifiants devinés ne s'écrit pas : elle se formule « pas trouvé sous les noms X, Y, Z — nom canonique
   non résolu ».

   💎 **Le revers, mesuré le même jour, et il montre à quoi le canary sert VRAIMENT.**
   `grep -rl "UNIPILE" ~/ --include=".env"` a rendu **zéro résultat** sur une machine qui porte **11 `.env`** —
   dont un que je venais d'écrire moi-même à l'instant. Sans canary, la conclusion écrite aurait été
   « pas de credentials sur ce poste » : une affirmation d'absence issue d'une **cécité de l'outil**, pas du
   réel. Le canary l'a attrapée en une commande — on redemande à l'instrument le fichier connu-bon, il ne le
   trouve pas, l'instrument est mort. (Sur macOS, `--include` ne matche pas les fichiers commençant par un
   point ; `find ~ -name ".env"` fonctionne.)
   🔴 **DEUXIÈME MÉCANISME DE LA MÊME CÉCITÉ, mesuré le 16/09/2026 — et `find` seul ne suffit pas.**
   `for f in $(find ~ -name ".env"); do grep -l UNIPILE "$f"; done` a rendu une liste **de fichiers qui ne
   sont pas des `.env`** (des `.md` d'un dossier voisin) et **raté les 4 vrais porteurs**. Cause : la
   substitution de commande **découpe sur les espaces**, et les chemins mission en portent tous
   (`GTM - Client A/.env`, `RevOps - Client B/.env`) — chaque chemin devient 3 arguments, `grep` reçoit des
   répertoires et rend un `exit 2` qu'on lit comme un résultat. ⇒ **`find … -print0 | xargs -0 grep -l`**,
   jamais une boucle sur `$(find)`. La signature à reconnaître : un zéro **accompagné d'une liste de
   fichiers du mauvais type** — l'instrument n'est pas muet, il répond à côté, ce qui est plus trompeur
   qu'un zéro franc. Cf *cas interne* § 2.
   ⇒ **Les deux moitiés de la règle** : le canary attrape un instrument cassé (`grep`), il **n'attrape pas**
   une requête inventée (npm) — parce qu'il valide la sonde, pas ce qu'on lui demande de chercher. Les deux
   pannes rendent le même symptôme, un zéro, et **elles se traitent différemment** : la première par un
   positif connu, la seconde en allant chercher l'identifiant à la source.

   🔴 **TROISIÈME MODE DE PANNE, et il touche le canary LUI-MÊME : le « positif connu » pris dans la DOC
   peut être mort.** Mesuré 26/08/2026 : canary joué sur l'exemple officiel de la documentation Unipile
   (`GET /posts/7332…`) → **404**. Lu naïvement, ce 404 condamne l'endpoint, la clé ou le
   compte — trois diagnostics faux. Le vrai motif : **le post d'exemple de la doc avait été supprimé
   depuis**. La doc est un artefact figé qui pointe vers du contenu vivant ; **son exemple périme sans
   que la doc change**.
   ⇒ **Un canary se prend dans du VIVANT qu'on vient de constater**, jamais dans une page de référence :
   ici, lister les posts de l'auteur (`GET /users/{identifier}/posts`) et taper sur l'un d'eux. Et quand
   le canary échoue, **remonter d'un cran avant de conclure** — `GET /accounts` a rendu `status: OK` sur
   le compte utilisé, ce qui a innocenté l'instrument en un appel et renvoyé le soupçon sur la cible.
   💎 **Les trois pannes rendent le même zéro** : instrument cassé (positif connu), requête inventée
   (identifiant à la source), **référence périmée (canary vivant)**. Le canary ne se contente pas d'être
   joué — **il doit être fraîchement établi**.
2. **`pushed_at == created_at`** ⇒ jamais eu de 2ᵉ commit. Mort à la naissance.
3. **`archived`** + comparer `updated_at` à la **date de la recommandation** — un actif peut être promu *après*
   avoir été archivé. ⚠️ `updated_at` bouge aussi sur d'autres éditions : meilleur signal disponible, **pas une preuve**.
4. **Compter dans l'artefact, jamais dans le README.** Diff en une commande :
   `comm -23 <(grep -oE 'prefix_[a-z0-9_]+' README.md|sort -u) <(grep -rhoE 'prefix_[a-z0-9_]+' src/|sort -u)`.
   Généralise à toute **ASSERTION SUR LE CONTENU** d'un artefact — un compte (« N outils »), mais
   aussi **une description** (« ce fichier est une grille de diagnostic »). 🔴 Le périmètre écrit
   comptait, mesuré le 18/08 : borné aux comptes, il a bien mordu (un nombre de skills annoncé, re-compté trois fois avec trois résultats différents) et a laissé passer **trois descriptions de fichiers jamais ouverts**, écrites
   d'après leur titre et leur taille. La règle n'a pas été violée — elle était trop étroite. 💎 **Et le gate vaut AUSSI quand il ne mord pas : un compte PEUT être exact, et c'est un signal.** Mesuré 26/08/2026 : le nombre de playbooks et de sous-skills annoncé = le nombre de répertoires = le nombre de fichiers, **écart nul** — premier artefact audité qui ne se contredit pas. 🔴 Mais la contradiction s'était déplacée d'un cran : **la page marketing de l'éditeur annonçait un sous-skill de plus qu'elle n'en listait** (un nom dupliqué), là où l'artefact était juste. ⇒ le triptyque `description` ≠ README ≠ contenu se prolonge d'une 4ᵉ surface, **la page produit**, et l'ordre de fiabilité est toujours le même : **plus c'est visible, plus c'est faux**. Ne jamais recompter contre la vitrine. Cf *cas interne* § 2.
   🔴 **5ᵉ surface, et elle est INTERNE au document — mesuré 01/09/2026.** Dans **un seul article**, même
   auteur, même jour : le **sous-titre** annonce un nombre d'impressions sur 30 jours, le **corps** en écrit
   un autre pour la même fenêtre — **deux des trois chiffres identiques**, le troisième presque triplé. ⇒ « l'article dit X » n'est pas
   une source : **dire QUELLE PARTIE de l'article**, parce que la fracture visible/vrai passe aussi
   *à l'intérieur* d'un document. Cf *cas interne* § 4. **Attends-toi à ce que le projet se contredise
   lui-même** : sur le cas fondateur, les 9 portaient **2 à 6 comptes contradictoires d'eux-mêmes**, et un binaire
   publié se trompait sur son propre compte au démarrage.
   🔴 **CAS EXTRÊME DU MÊME GATE — UN CORPUS PEUT ÊTRE FABRIQUÉ — et il le déclare dans ses propres en-têtes.** Mesuré
   20/08/2026 sur un corpus de 675 fichiers / 17 auteurs : **46 fichiers** portaient en tête l'aveu
   d'être des reconstructions écrites « de mémoire » par le récolteur après un **404 ou un 403** sur
   l'URL source. Rien ne les distinguait autrement — le manifeste les typait `synthese` comme les
   authentiques. Conséquences mesurées : un auteur de référence **jamais réellement lu** (7 de ses
   10 fichiers reconstruits), et un framework d'une autrice **attribué à un autre auteur**.
   ⚠️ **Le faux ressemble toujours le plus à ce qu'on cherche** : le fichier `headlines.md` proposait
   des formules d'accroche fabriquées — exactement l'objet du lot. Un agent qui ne lit pas l'en-tête
   les ramène comme du contenu d'expert.
   ⇒ **Trois secondes, AVANT toute extraction** :
   ```bash
   grep -ril "returned 404\|returned 403\|fetch blocked\|reconstructed\|from public memory" <corpus>/
   ```
   ⇒ **Puis re-vérifier les hits UN PAR UN** — non négociable, la règle du gate durci s'applique ici :
   sur ce corpus, 56 correspondances brutes dont **10 faux positifs** (le mot simplement prononcé dans
   un transcript oral ; des notes de redirection « 404 → **résolue vers** l'URL réelle »). Reste 46.
   Un gate qui remonte des faux échecs coûte autant qu'un gate qui valide à tort.
   ⇒ **Et le corollaire économique** : quand la part fabriquée est significative, le corpus ne se
   capitalise pas — il se lit avec un fact-checker branché en permanence, ce qui coûte plus cher qu'il
   ne rend. Sur ce cas : 675 fichiers entrés, **25 gestes sortis**, et les 5 documents de synthèse
   supprimés plutôt qu'archivés (le fact-check adversarial n'y confirmait qu'**1 affirmation sur 12**).
   Cf *conventions* § « aller à la source » ne suffit pas.

5. **La fonctionnalité annoncée existe-t-elle encore ?** `git log` → `status=removed` sur son chemin.
   Deux artefacts sur neuf vendaient une feature **supprimée** avant la recommandation.
6. **L'artefact publié ≠ le HEAD du repo.** Vérifier ce qu'on installe réellement (tarball npm/pypi), pas ce qu'on lit.
7. **Diff bloc env de la CI ↔ quickstart du README** — test le plus rapide de « est-ce que ça démarre comme annoncé ».
8. 🔴 **Scan sécu AVANT toute exécution** — `bypassPermissions` / `Bash(*)` dans un `.claude/settings.json`,
   secrets en dur, absence de LICENSE, scopes OAuth larges. **Un repo qu'on te dit de cloner-puis-lancer est
   du code non revu qui s'exécute chez toi.**

### Ce qui ne se mesure pas, et qu'il ne faut donc pas affirmer
Les **étoiles ne sont pas une validation** — elles mesurent l'accroche, pas le logiciel. La vélocité d'étoiles
est **non mesurable** (endpoint `stargazers` daté en 403/404 sur token standard). Les **forks sont datables** et
portent des signatures (rafale le jour de création vs accrétion mensuelle) — ⚠️ **n=2, hypothèse, pas une règle.**

### Sortie de la branche — un TABLEAU, jamais une liste à puces

🔴 **La forme de la sortie décide de l'observance, et c'est mesuré sur un run unique** (18/08/2026,
même exécutant, même jour, même fichier) : le tableau à colonne `Statut` obligatoire a été honoré
**8 fois sur 8**, dont un auto-flag « DÉCLARATION : aucun n, aucune méthode » ; la liste à puces
libre juste en dessous a rendu **0 sur 3**, et son auteur l'a lui-même étiquetée *« écrits sans
avoir ouvert les fichiers »*. Ce n'est pas le nombre de règles qui a lâché — c'est l'absence de
**cellule à remplir**. ⇒ toute sortie de ce skill qui porte un jugement se rend en tableau.

| artefact | verdict | octets lus | **citation littérale** | ce qu'on en fait |
|---|---|---|---|---|
| chemin exact | adopter / piller / ignorer | ce qu'on a réellement ouvert | une ligne **copiée** du fichier | destination |

💎 **La colonne « citation littérale » est le cœur du dispositif : elle est infalsifiable sans
avoir ouvert le fichier.** Un verdict sans citation est un verdict sur un titre et une taille —
c'est exactement la faute du 18/08. Pas de citation ⇒ la ligne ne s'écrit pas.
Un artefact ignoré peut être pillable — le tri produit sa valeur ailleurs qu'il ne la cherchait.
Sur *adopter* ⇒ passer la main à *tool-autonomy* (provisionner) ou *api-docs-sweep* (documenter).

🔴 **Def-of-done de « piller » — un artefact posé sur disque sans être INDEXÉ est un artefact perdu.**
Mesuré 19/08/2026 : un corpus de 311 fichiers récupéré la veille n'était cité **qu'une seule fois dans
tout le brain**, dans le corps de son case. Trois sessions neuves sur trois l'ont retrouvé — mais aucune
par le harnais : toutes par le même accident, ce case était **le plus récent de `cases/`** et portait le
nom du produit **dans son slug**. Deux conditions qui expirent (45 cases déjà, un renommage suffit).
Et le mode d'échec voisin est pire que l'oubli : interrogé sans le bon mot, un agent a livré un corpus
**jamais cloné** — réponse crédible, sourcée, fausse. ⇒ **Analysé ≠ récupéré ; la présence disque est le
seul critère**, et elle s'écrit.

Tout verdict `piller` / `adopter` qui pose des octets **hors du brain** ne se clôt qu'avec **trois
écritures, chacune relue depuis sa destination** :
1. `{chemin}/PROVENANCE.md` — source, **commit épinglé**, licence, verdict, commande de re-clone ;
2. **une ligne dans `~/refs/INDEX.md`** (l'index survit au renommage du case et à l'usure du temps) ;
3. le **chemin** écrit dans le case, et le case pointé depuis l'index.

Pas les trois ⇒ la branche n'est **pas** terminée, quel que soit l'état du clone.
💎 **Et épingler le SHA prime sur garder la copie** : `~/refs/` est hors git et ne suit pas un clone du
brain, alors qu'un SHA versionné rebâtit l'état audité sur n'importe quel poste. Une copie sans SHA ne
dit même pas *quelle* version a produit les chiffres du case — c'est le défaut des 3 corpus « analysés
seulement » listés dans l'index.

---

## §3bis — Branche SAVOIR : rien à interroger, donc d'autres gates

Un mécanisme décrit, pas un objet livré. Aucun `gh api` ne s'applique. Six questions, dans cet ordre —
les deux premières sont éliminatoires et coûtent une minute.

1. 🔴 **Qui publie, et sur quoi ?** Un fournisseur qui raconte **son propre produit** est du contenu éditorial :
   ça n'invalide rien, ça déplace la charge de la preuve. Distinguer *fournisseur sur lui-même* · *praticien
   sur son propre travail* · *tiers indépendant*. Le premier ne se cite pas, il s'utilise comme direction.
2. 🔴 **Les chiffres portent-ils un n, une méthode, une baseline ?** Sinon ce sont des **déclarations**, pas des
   mesures — quelle que soit leur précision apparente. « 10-15 h/semaine économisées », « 80 % d'adoption » sans
   méthode ne s'écrivent **jamais** dans le brain comme des faits. Les reprendre **avec leur statut attaché**.
   🔴 **Et remonter à l'ÉMETTEUR NOMMÉ — l'attribution fantôme coûte 1 minute à casser.** Mesuré 19/08/2026 :
   la statistique *« 1 400 → 3 000+ offres GTM Engineer »* est attribuée à *« Brookings Register »* — qui est
   un **journal local du Dakota du Sud**, pas la Brookings Institution. L'attribution est recopiée **telle
   quelle** par **deux éditeurs de données connus ET un guide francophone de référence**. ⇒ **Trois sources
   d'apparence sérieuse qui se citent l'une l'autre ne font pas une source.** Avant de citer un chiffre :
   remonter jusqu'à celui qui l'a **produit** (nom + méthode + date), pas jusqu'à celui qui le relaie. Sans
   émetteur nommé, le chiffre ne s'écrit pas — même dans un case, même avec un caveat.
3. **Le mécanisme est-il décrit assez précisément pour être ré-implémenté, ou seulement raconté ?**
   C'est le test qui sépare une source utile d'une belle histoire. Un article qui dit *quoi* sans dire *comment*
   est une brochure ; un article qui nomme les composants, l'ordre et les points de couplage est un plan.
4. 💎 **Notre FORME est-elle la même ?** Le piège dominant de cette branche. Une pratique d'**org produit qui gère
   son propre book** ne transfère pas telle quelle à une **agence qui sert des clients** — les motions, les
   données et les incitations diffèrent. Répondre avant de s'enthousiasmer, sinon on copie une solution à un
   problème qu'on n'a pas.
5. 💎 **Ce qui est récupérable : le CONTENU ou le MÉCANISME ?** **C'est presque toujours le mécanisme.**
   Mesuré 16/08/2026 : sur une étude de cas GTM, aucun des outils décrits ne concernait notre goulot — mais
   **leur unité de livraison** (empaqueter des skills + connecteurs en un plugin installable en minutes)
   répondait directement à une question ouverte du brain. **Le contenu se périme, la forme de livraison non.**
6. 🔴 **L'échec est-il dit ?** Une source qui ne rapporte que ses succès est une brochure ; **le chiffre le plus
   utile d'une étude de cas est presque toujours celui de ce qui n'a pas marché**, parce que c'est le seul que
   personne n'a intérêt à embellir. S'il est absent, le noter comme une limite de la source, pas comme une absence de problème.

**Sortie** : `retenir le mécanisme` / `ranger en veille` / `ignorer` — plus, s'il y a lieu, **la question ouverte
du brain que cette source déplace**. Pas d'artefact téléchargeable ⇒ **ne pas budgéter de temps d'intégration** :
la valeur est un pattern, son coût est une lecture, et sa dette est nulle.
⚠️ **Un savoir retenu se capitalise en `cases/` avec le statut de ses chiffres**, jamais en doctrine dans un skill —
c'est exactement par là qu'un emprunt non mesuré entre dans le corpus opérationnel.

---

## §4 — Branche SIGNAL D'ACHAT : ne rien réécrire, appeler le gate existant

**Ce skill ne possède pas ce gate.** Appliquer les questions de *linkedin-post-sourcing* § GATE
(émetteur = acheteur ? position dans le cycle ? périmètre filtrable ? fenêtre lisible ? même classe d'actif ?).
Sur *go* ⇒ la chaîne d'hydratation et de moisson y est déjà décrite ; sur *no-go* ⇒ § 5, souvent la vraie sortie.

🔴 **Le piège propre à cette branche, et il est de nature économique.** Une moisson d'engagers coûte 2-3 actions
sur les ~100/jour d'un compte — **donc on la fait**. Puis on paie en **temps humain de classification** pour
quelques leads sans budget. **Le coût d'un mauvais signal n'est pas son coût d'API, c'est le temps humain en aval.**

⚠️ **Un défaut structurel à savoir lire** : une source qui distribue du gratuit sélectionne des gens qui
veulent du gratuit — **le filtre sélectionne CONTRE le budget**. Ça ne s'améliore pas avec du volume.

---

## §5 — Branche ACTEURS : la classe décide de la destination

**C'est la branche neuve, et c'est un PROTOCOLE, pas une taxonomie validée.** État : **3 cas, n=54 personnes**
(11 + 24 + 19). Les classes tiennent sur les trois ; le 3ᵉ cas est atteint (18/08/2026,
*cas interne*) — voir ci-dessous ce qu'il autorise à écrire, et ce qu'il n'autorise
toujours pas (*protocole-experimental*).

> **Ce que le 2ᵉ cas a ajouté — la composition se lit avant les personnes.** Sur une source de
> **célébration interne** (un collègue reposte un collègue), **14 des 22 réacteurs appartenaient à
> l'entreprise de l'auteur** : population homogène, 0 acheteur, et la valeur de la source était
> **entièrement dans son contenu**. ⇒ **Compter d'abord la part d'insiders parmi les engagers** (l'employeur
> se lit dans la `headline`, gratuit, aucun appel supplémentaire) : au-delà d'une nette majorité, la branche
> acteurs est close d'avance et le temps va au § 3 / § 3bis.

> 🔴 **Le 3ᵉ cas est tombé, et il dit la même chose : 0 acheteur sur 19 réacteurs — cumul 0 sur 54.**
> Le prédicat était pré-enregistré ici (« aucun seuil ni taux avant un 3ᵉ cas »), donc voici ce qu'il
> autorise, et rien de plus. **Ce qui s'écrit** : sur 3 sources de contenu GTM indépendantes, aucune n'a
> produit un seul acheteur. Ce n'est plus une coïncidence — c'est la **prédiction par défaut**, et elle
> renverse la charge de la preuve : *une source de contenu ne se moissonne pas pour des leads*, il faut
> désormais une raison POSITIVE de croire le contraire avant de dépenser du temps humain de classification
> (§ 4). **Ce qui NE s'écrit toujours PAS** : un taux. « 0 % » sur n=54 non tiré au sort, sur des sources
> toutes choisies parce qu'un praticien GTM les recommandait, décrirait l'échantillon, pas le monde.
> ⚠️ **Et le biais est connu et non corrigé** : les 3 sources viennent du même canal (recommandation dans
> un flux GTM). Le jour où une source d'une AUTRE provenance rend un acheteur, elle ne réfute rien — elle
> mesure le canal, ce que ces 3 cas ne font pas. **La composition reste le geste**, le compteur n'est
> qu'un rappel de ce qu'elle rend d'habitude.
> ⇒ Corollaire déjà exploitable : la sortie normale d'un triage est **savoir + acteurs**, et une source
> qui n'en rend aucun est morte — pas une source qui ne rend « que » 0 lead.

> **4ᵉ cas (20/08/2026) — 0 acheteur adressable sur 18 commentateurs, cumul 0 sur 72.**
> Composition lue à la `headline`, gratuitement : fondateurs d'agences GTM, consultants Clay, GTM engineers.
> Un seul profil acheteur-like (VP of Revenue Operations) — **basé aux US**, pour une offre vendue en France.
> ⚠️ **Ce cas n'ajoute PAS un 4ᵉ point à la même série** : il porte une cause **structurellement différente**
> (source US, audience US, non-adressabilité **géographique**) là où les trois premiers mesuraient un canal.
> Les deux causes se confondraient dans un taux, et c'est une raison de plus de ne pas en écrire un.
> 💎 **Le geste qui rentabilise ce no-go** : la composition se lit en **1 appel** (`/posts/{urn}/comments`), et
> elle suffit à fermer la branche B **avec une mesure** au lieu d'une intuition. C'est 30 s contre une moisson.

> **5ᵉ cas (21/08/2026) — 0 acheteur adressable sur 32, cumul 0 sur 104.** Mais il est d'une autre nature que
> les quatre précédents, et il corrige le geste. Les cas 1-4 rendaient 0 parce qu'**il n'y avait pas d'acheteur
> dans la salle**. Ici il y en a : **7 profils RevOps/GTM in-house** (six chez des éditeurs de logiciels,
> un VP GTM) — la meilleure composition vue à ce jour — et le compte reste **0 adressable**,
> parce que **tous sont hors de France**. Le seul rattaché à un éditeur français est **basé au
> Portugal** (`GET /users/{id}` → `location`, 1 appel).
> 🔴 **CONSÉQUENCE : lire la composition au RÔLE ne suffit pas — il faut la GÉOGRAPHIE, et elle n'est PAS dans
> le payload `/reactions`.** Les `headline` sont gratuites, `location` coûte **1 appel profil par personne**.
> ⇒ Ne payer cette descente **que sur les profils qui ont passé le filtre de rôle** (ici 7 sur 32, dont 1 seul
> avait un indice FR) — pas sur toute la moisson. Un « acheteur » non adressable coûte exactement le même
> temps humain de classification qu'un faux positif.
> ⚠️ Et **3 des 32 étaient de l'audience captive** (2 salariés de l'entité qui publie, mesuré par le JSON-LD
> `worksFor` de leur site, + 1 client identifié sur leur mur de logos) — la part d'insiders ne se lit pas
> toujours dans la `headline` : ici elle s'est lue **sur le site du concurrent**, pas sur LinkedIn.
> Cf *cas interne*.

> 🔬 **LE RACCOURCI GRATUIT QUI N'EN EST PAS UN — le sous-domaine pays d'une URL `linkedin.com/in/`.**
> Sur une page publique scrapée, les profils sortent préfixés : `ch.linkedin.com`, `de.linkedin.com`,
> `www.linkedin.com`. Ce serait la géographie **à zéro appel**, là où la règle ci-dessus la facture
> *« 1 appel profil par personne »*. **Ne pas le câbler.**
> - **COMPTÉ** (01/09/2026, 1 page) : 6 profils — `ch.` ×3, `de.` ×1, `www.` ×1 — **et le même acteur
>   lié DEUX FOIS dans la même page, une fois `www.linkedin.com`, une fois `za.linkedin.com`**
>   (Afrique du Sud), alors qu'il opère depuis l'Europe.
> - **INFÉRÉ** : le sous-domaine mélange au moins deux causes et ne se lit pas comme le pays de la personne.
> - **cause rivale** : géographie du **nœud de sortie du proxy** (Bright Data), pas le pays du profil.
> - **test discriminant** : scraper **la même page** depuis deux géographies de proxy et diffuser les
>   sous-domaines. Stables ⇒ c'est le profil ; ils bougent ⇒ c'est le proxy. **NON JOUÉ**, ~10 min.
>
> ⇒ En l'état : **réfuté comme signal**, gardé comme hypothèse. Deux verdicts d'adressabilité reposent
> déjà sur la géographie (cas 4 et 5 ci-dessus) — un raccourci gratuit et faux les contaminerait tous.
> Cf *cas interne* § 6.

Classer chaque personne exposée par la source :

| Classe | Ce que c'est | Destination |
|---|---|---|
| **acheteur** | peut acheter ce qu'on vend | → pipeline sourcing existant (*data-pipeline*) |
| **pair** | même métier, mêmes problèmes, pas client | → réseau. **Pas de destination outillée aujourd'hui — trou connu** |
| **prescripteur** | ne signe pas, oriente celui qui signe | → à traiter comme une motion à part |
| **fournisseur** | vend un composant qu'on pourrait acheter | → veille outillage |
| **concurrent** | ⚠️ **relation, pas propriété** — dépend du maillon qu'on occupe dans la chaîne de valeur | → **`_veille/concurrent-{nom}.md`** — 4 précédents, la convention existe (en-tête d'avertissement + identité + « où ils sont attaquables »). Cf *find-competitors* pour la *recherche*. **Ce n'est PAS le trou connu : le trou est sur la classe « pair ».** |
| **bruit** | hors sujet | → rien, et c'est la majorité |

🔴 **NE PAS AUTOMATISER CE TRI.** *linkedin-post-sourcing* l'a mesuré : le champ qui décide
« prospect ou concurrent » est rempli 8/8 **mais avec 3 hésitations** — c'est le champ le plus décisif et
le moins fiable. Le skill **prépare** la classification **avec ses preuves** ; un humain valide en une passe.

🔴 **Et ne JAMAIS classer au niveau 1 — la cause de cette non-fiabilité est là.** Mesuré le 16/08/2026 :
un acteur classé **« pair, haute valeur »** sur son dépôt et son profil GitHub s'est révélé
**concurrent direct** deux niveaux plus bas — son site portait notre phrase de positionnement mot
pour mot, et son second site vendait un produit explicitement chiffré *contre* les agences GTM.
⇒ **Ce n'est pas le jugement qui échoue, c'est la profondeur d'information à laquelle on le rend.**

🔴 **Et la profondeur ne suffit pas : AUCUN gate de ce skill ne protège d'un fait RELATIONNEL absent
du corpus.** Mesuré 23/08/2026 (*cas interne*) : triage exécuté à la lettre —
descente niveau 4, npm mesuré, additivité scannée — et classe rendue **fausse** (« concurrent
frontal ») parce que nous étions **partenaire** de l'éditeur, fait écrit nulle part dans le brain
(zéro fiche tool, zéro mention). ⇒ Avant de classer un **fournisseur/éditeur/concurrent**, poser à
l'humain LA question que le corpus ne peut pas trancher : *« avons-nous une relation d'affaires avec
cet acteur (partenariat, revente, client, contrat) ? »* — 1 question, coût nul. Et toute relation
apprise ainsi s'écrit **dans la foulée** en tête de `tools/{acteur}.md` : une relation d'affaires non
écrite refausse toutes les classifications suivantes.

**Deux gestes qui rentabilisent la descente sur un acteur, pour quelques appels :**
- 💎 **Ouvrir le champ `websites` du profil.** C'est le nœud le plus rentable du payload : deux URL ont
  suffi à retourner la classe. Un enrichissement qui n'ouvre pas les sites d'un acteur ne le qualifie pas.
- **Lire ses derniers posts** via son `provider_id` — ils disent le modèle économique (levée ou
  bootstrap, taille, recrutement) que ni le profil ni le site ne formulent.

⚠️ **Ne jamais lire un compteur d'abonnés hors de sa plateforme.** Quelques dizaines d'abonnés GitHub et près de vingt mille abonnés
LinkedIn décrivaient la même personne : l'un est un compte technique récent, l'autre son audience réelle.
Cf *cas interne* § 14.

⚠️ **Auditer l'artefact ne dispense pas de regarder où son auteur est parti.** Sur le cas fondateur, le fil le
plus intéressant sortait du **pire** repo de la liste : l'actif était mort, l'auteur avait bougé et livrait ailleurs.
**Un actif mort peut porter un acteur vivant.**

⚠️ **Un compteur élevé ne fait pas un expert** : sur le cas fondateur, le plus gros producteur de repos du lot
(189 dépôts en 90 jours) était un producteur de volume, et le promoteur de la source ne contribuait à **aucun**
des 9 artefacts qu'il recommandait. **Vérifier la contribution réelle** (`gh api repos/{r}/contributors`) avant
de traiter quelqu'un comme une autorité — c'est 1 appel.

⚠️ **Le lead magnet republié — chercher le doublon EXACT avant de créditer un auteur.** Mesuré 19/08/2026 :
un même guide d'installation a été publié par **deux comptes LinkedIn différents à quelques semaines
d'écart** — **mêmes skills, même ordre, même CTA**. Le second n'a rien produit : il **relaie**. ⇒ la classe
d'acteur change (pas *pair qui produit*, mais **relais**), et avec elle la destination : un relais n'entre pas
au réseau comme un pair, et son actif ne se crédite pas à son nom dans un case. Le test coûte une recherche
sur une phrase littérale de l'actif (un titre de skill, une ligne de CTA) : si elle rend deux posts, l'auteur
n'est pas l'émetteur — cf le geste d'émetteur nommé du § 3bis Q2.

### 🔴 « Localisable » veut dire RÉSOLUBLE, pas « la source l'a écrit » — et l'erreur est asymétrique

Mesuré 25/08/2026, **deux fois dans la même session**, et la seconde **pendant la correction de la
première** (*cas interne*).
🔴 **Et c'est l'HUMAIN qui a attrapé la première, pas l'agent** — d'une phrase en passant, après
livraison. L'auto-supervision de la session n'a rien vu : elle avait produit le tableau, le
compteur et le verdict **sans jamais rouvrir sa propre colonne d'exclus**. C'est pour ça que la
règle ci-dessous ne reste pas en prose et devient la **ligne 9bis de la def-of-done** — une case à
remplir, pas un paragraphe à relire.

| acteur écarté | motif invoqué | réalité, en 1-2 requêtes gratuites |
|---|---|---|
| un bar nommé, **sans ville** dans l'article | « non localisable » | hôtel + arrondissement + **1 600 références au catalogue** — vraisemblablement le **meilleur acheteur de toute la moisson** |
| une personne nommée, **sans établissement** | « aucune entité à résoudre » | 🔴 **la personne EST l'entité** — statut, ex-employeur et site perso trouvés en 2 requêtes |

**Racine commune** : *« la source ne l'écrit pas »* lu comme *« ce n'est pas trouvable »*.
Aggravant mesuré : le critère était appliqué de façon **incohérente** dans la même passe — deux
acteurs dont la ville ne se lisait que dans le corps du texte avaient, eux, été comptés, pour un
coût de résolution identique.

🔴 **La règle, et c'est son asymétrie qui la rend non négociable** : **écarter à tort coûte le
meilleur lead ; garder à tort coûte une requête.** ⇒ **garder et marquer « à résoudre »**, jamais
exclure sur un champ absent. Le seul vrai non-résoluble est l'acteur **non nommé**.
⚠️ Corollaire : tout compteur d'exclusions « non localisable » d'une moisson passée est **suspect
par construction** — il vaut le coût de le rouvrir.
(Ne pas confondre avec le § 1 *pointeur implicite*, qui traite un **contenu** désigné sans URL ;
ici c'est un **acteur** désigné sans attribut.)

### 🔬 HYPOTHÈSE NON PROUVÉE (n=2, test discriminant NON JOUÉ) — à qui s'adresse ce titre de presse pro ?

> ⚠️ **Cette section n'est PAS une règle.** Elle sert à ORDONNER des candidats, jamais à en éliminer
> un. Tant que le test ci-dessous n'est pas joué, aucune source ne se ferme sur ce motif.

Même session, **n = 2 titres, 3 éditions, 39 articles** — 🔴 **et les deux titres ont été choisis
parce qu'ils étaient ACCESSIBLES, pas tirés au sort** : ce qui suit décrit cet échantillon, pas la
classe des titres de presse pro. Sans ce caveat, « 11,5 contre 0 » se lit comme une propriété du
monde ; c'en est une de deux titres. un titre a rendu **11,5 acheteurs
localisables par édition**, l'autre **0 sur 16 articles** — le second employant le nom du canal
visé 3 fois, **toujours comme catégorie générique, jamais comme établissement nommé**.

**INFÉRÉ** : un titre qui parle à **celui qui SERT** doit nommer le lieu où travaille son lecteur
(c'est son identité professionnelle) ⇒ il nomme des **portes** ; un titre qui parle à **celui qui
CONSOMME** nomme des produits ⇒ des **bouteilles**.
**Causes rivales, nommées** : (a) le **sujet** du titre, pas son lectorat — un titre produit nomme
des produits quel que soit son lecteur ; (b) le **format éditorial** — l'un entretient une rubrique
« portrait de lieu » avec adresse postale, l'autre non, et c'est une décision de rédaction.
**Test discriminant — NON JOUÉ** : lire une édition d'un titre dont le lectorat SERT mais dont le
sujet est un PRODUIT. S'il nomme des établissements ⇒ le lectorat prime ; des marques ⇒ le sujet
prime. Coût ~30 min.
⇒ **Tant que le test n'est pas joué : ordonner des candidats avec, jamais en éliminer un.**

**Deux compteurs gratuits qui valent d'être tirés AVANT de lire quoi que ce soit** (mesurés sur
WordPress, `/wp-json/wp/v2/posts`, 1 crédit chacun) : le **débit mensuel** (`X-WP-Total` avec
`after`/`before` sur `per_page=1`) — il a révélé un titre **arrêté depuis 6 semaines** dont la page
d'accueil, le sitemap et 3 870 archives répondaient parfaitement `200` ; et la **concentration** —
mesuré, **2 articles sur 10 portaient 100 % des acheteurs** d'une édition. ⇒ **un stock n'est pas un
flux, et ça ne se déduit jamais d'un `200`.**

⚠️ **Et un paywall ne disqualifie pas une source d'acteurs tant qu'on n'a pas regardé OÙ il tombe** :
mesuré, 7 articles tronqués sur 39 — le mur coupait **l'analyse**, jamais **les adresses**. Zéro
acteur perdu.

---

## §6 — Sorties, et les deux lignes rouges

| Branche | Sort vers | Écrit ? |
|---|---|---|
| Artefact (§3) | brain (`cases/`, puis pointeurs dans les skills concernés) · sur *adopter* → *tool-autonomy* | oui, c'est du savoir |
| Savoir (§3bis) | `cases/` **avec le statut des chiffres attaché** · nommer la question ouverte du brain que la source déplace | oui, jamais en doctrine |
| Signal d'achat (§4) | pipeline de sourcing existant | **non — prépare** |
| Acteurs (§5) | classification + preuves + brouillon éventuel | **non — prépare** |

🔴 **Ligne rouge 1 — aucune écriture CRM, jamais.** Règle #4 du protocole : *aucun push/écriture CRM sans go
explicite*. « Embaser » = préparer dans Airtable, pas pousser. Ce skill **stage une ligne**, il ne la pousse pas.

🔴 **Ligne rouge 2 — aucun envoi LinkedIn (invitation, message).** Ça consomme le quota **et la santé du compte** :
la limite comportementale est plus basse que le plafond nominal, et un incident sur un compte **client** est une
catastrophe relationnelle, pas un incident technique (cf *unipile* § doctrine T0/T1/T2). Un brouillon se produit
**avec le tier de compte arbitré par écrit** ; l'envoi est un geste séparé, explicite, humain.

Et un brouillon ne se rédige pas sans sa classe : **on n'écrit pas à un pair comme à un acheteur.**
Le message se livre **avec les preuves sur lesquelles il est bâti** (quelle source, quelle ligne, quel contexte partagé).

---

## §7 — Chaînage : ce qui est déterministe et ce qui ne l'est pas

- **Chaînage par le modèle** (ce skill → les skills de branche) : suffisant ici, parce que les branches sont
  **exclusives à l'exécution** — une erreur d'aiguillage se voit immédiatement.
- 🔴 **Mais le chaînage model-driven échoue en SILENCE.** Si ce skill dit « puis invoque X » et que le modèle ne
  le fait pas, **rien ne lève d'erreur** : on obtient un rapport plausible sur une chaîne amputée. Famille
  « faux succès silencieux ». ⇒ toute étape qui **ne doit pas** sauter porte une **def-of-done rapportée
  explicitement** (« j'ai appelé X, voici son verdict »), ou passe en `Workflow` déterministe.
- 🔴 **PLANCHER D'ORCHESTRATION — avant tout `Workflow`, estimer le temps que l'humain mettrait à le faire LUI-MÊME.**
  Si c'est de l'ordre de quelques minutes (lire un corpus court, trier une liste courte), on répond directement.
  Mesuré 23/08/2026 : demande de lire les **17 commentaires** d'un post LinkedIn pour de la veille → `Workflow` à
  3 lentilles + vérification adversariale + recherche terrain, pour une lecture de 2 minutes. Coupé net :
  *« si ça prend plus de temps à faire que moi à lire, je le fais hein »*. Cause : ultracode était actif et le
  réflexe d'orchestration a couvert le signal réel de la demande (veille légère, pas audit). ⚠️ Les règles
  ci-dessous disent quand il FAUT orchestrer ; celle-ci est leur plancher, et c'est elle qui se perd sous
  ultracode. Réserver le `Workflow` au corpus large, aux angles de vérification réellement indépendants, ou à
  une demande explicite de creuser.
- **La branche artefact avec N ≥ 3 artefacts se met en `Workflow`** : c'est du fan-out pur, un agent par artefact,
  plus une passe de vérification adversariale. Mesuré sur le cas fondateur : **la vérification a réfuté 4 audits
  sur 9** — et à ce stade, aucun sur son verdict, tous sur des preuves de soutien. D'où la formule d'alors :
  *« le vérificateur protège de la fausse précision, pas du mauvais verdict »*.
  🔴 **CORRIGÉ LE MÊME JOUR, en re-mesurant à la main** : sur un des 9 artefacts, le vérificateur avait
  **retourné le verdict principal lui-même** (une claim classée `DEFLATED` était `CONFIRMED`, et le dépôt
  classé `mixed` était du code) — et la mesure directe lui a donné raison contre l'auditeur.
  ⇒ **Le vérificateur protège des DEUX.** Ce qu'il ne remplace pas, c'est la re-mesure à la main :
  **un audit d'agent non re-mesuré reste une hypothèse, y compris quand un second agent l'a validé.**
- 🔴 **La vérification adversariale doit être SYMÉTRIQUE — sinon elle ne vérifie rien.** Mesuré
  18/08/2026 : un audit de 8 artefacts déclenchait le réfuteur **uniquement sur un verdict positif**.
  Les 8 verdicts étant négatifs, **le réfuteur n'a jamais tourné** et le « 0 sur 8 » est resté non
  vérifié. Aggravant : le prompt d'évaluation disait *« sois DUR, la majorité ne vaut rien »* —
  **juges biaisés vers le rejet, contrôle branché seulement sur les acquittements**, les deux
  erreurs dans le même sens. ⚠️ Et la synthèse a **inventé une cause** au silence du réfuteur
  (« il a validé par défaut ») au lieu de constater qu'il n'avait pas été appelé.
  ⇒ Brancher le réfuteur sur **tous** les verdicts, ou à défaut **re-mesurer les rejets à la main** —
  ici, vérifier l'existence des fichiers que les agents citent contre l'artefact (5/5 confirmés)
  a été le seul contrôle réellement joué. Cf *cas interne* § 5.
- 🔴 **LE RÉFUTEUR DOIT ATTAQUER LES PREUVES, PAS SEULEMENT LES CONCLUSIONS — c'est là que ça casse.**
  Mesuré 20/08/2026 sur 5 verdicts d'additivité soumis symétriquement : **1 conclusion retournée**, mais
  **3 verdicts sur 5 avaient la bonne conclusion et des preuves FAUSSES**. Les trois défauts sont de la même
  famille et aucun n'était visible depuis le verdict : une **cellule de tableau** citée comme une prescription
  (le fichier *refusait* explicitement de concevoir la chose, deux lignes plus bas) · une ligne qui dit **le
  contraire** de ce qu'on lui fait dire (elle documentait « 16 s/profil », soit **1 appel par profil**, et elle
  était citée comme preuve de *batching*) · une affirmation **mono-axe** généralisée à tous les axes.
  💎 **La colonne « citation littérale » ne protège donc PAS à elle seule** : une citation exacte **sortie de
  son contexte** est indiscernable d'une preuve. ⇒ le réfuteur reçoit, pour chaque verdict, **la citation ET la
  question « cette ligne prescrit-elle ce geste, ou décrit-elle son contraire / une exception / une définition ? »**
  Et il rend **la meilleure preuve disponible**, pas seulement un verdict sur celle qu'on lui donne — sur ce cas,
  les vraies preuves existaient ailleurs dans le corpus et étaient **plus fortes** que celles qu'on avait citées.
- ⚠️ Fan-out > 5 agents à sortie riche : **prévoir la projection** (table compacte d'abord, détail à la demande),
  sinon la sortie dépasse la fenêtre de lecture et doit être re-parsée.

---

## Def of done — à REMPLIR, pas à relire

Une phrase à séparateurs `·` ne se coche pas : elle se relit en hochant la tête. Ce qui suit se
remplit. **Une cellule vide est un travail non fait**, et c'est le seul état qui se voie.

| # | À produire | Ma valeur |
|---|---|---|
| 1 | Les **4** questions du routeur répondues par écrit, **y compris les « non »** | A: _ · A′: _ · B: _ · C: _ |
| 2 | `text` **et** `repost_content.text` lus avant tout verdict de vacuité | _ / _ car. |
| 3 | **Profondeur de chaîne atteinte + raison de l'arrêt** ; HTML brut greppé à chaque niveau | niveau _ , arrêt car _ |
| 4 | Notre stack en une phrase, écrite **avant** tout jugement d'artefact | _ |
| 4bis | 🔴 **JTBD du destinataire** écrit **avant** d'ouvrir la source, + douleurs **décomposées** (1 verdict par douleur) | JTBD: _ · _ douleurs / _ verdicts |
| 4ter | Artefact : **ICP lu en 3 signaux** (témoignages · tâches d'exemple · unité de sortie) ⇒ usage natif ou détourné ? | _ |
| 5 | 🔴 Sortie du § 3 en **tableau avec citation littérale** par artefact | _ lignes, _ citations |
| 6 | Chaque **chiffre ET chaque description** repris d'un README re-compté, ou marqué non-vérifié **avec la raison** | _ / _ |
| 6bis | Chaque statistique citée remontée à son **émetteur nommé** (pas au relais) | _ / _ chiffres |
| 6ter | 🔴 **Corpus** : grep des marqueurs de fabrication (`returned 404/403 · fetch blocked · reconstructed · from public memory`) passé AVANT extraction, **hits re-vérifiés un par un** | _ hits / _ vrais / _ faux positifs |
| 7 | 🔴 Tout « **nous n'avons pas X** » accompagné de la ligne `corpus scanné : N fichiers` de `scripts/additivite.py` | _ |
| 8 | Savoir : **forme comparée à la nôtre** + « contenu ou mécanisme ? » tranché | _ |
| 9 | Acteurs classés **avec preuves**, tri **non automatisé** | _ classés |
| 9bis | 🔴 **Liste des acteurs ÉCARTÉS pour « non localisable », rouverte et recomptée AVANT tout verdict.** `à_résoudre` est un STATUT, pas une exclusion : un acteur **nommé** ne sort jamais du lot. | _ écartés · _ rouverts · _ récupérés |
| 10 | Audit multi-artefacts : `verdicts _ | soumis au réfuteur _ | retournés _` — **soumis == verdicts, sinon le contrôle n'a pas eu lieu** | _ |
| 11 | Rien d'écrit dans un CRM, rien d'envoyé sur LinkedIn | ✅ / ❌ |
| 12 | 🔴 **La sortie est ROUTÉE, pas seulement écrite** (ci-dessous) | _ edits appliqués |

### 🔴 Un triage n'est pas fini quand le case est écrit — il est fini quand les edits ont atterri

Mesuré le 19/08/2026, 24 h après un triage : **0 des 7 pépites** identifiées n'avait atteint sa
destination, alors que chaque edit faisait 1 à 3 lignes. Le skill avait grossi de 16 lignes, le
brain gagné **0**. Un case est un **inventaire d'intentions** ; personne ne vient les chercher.

- **Les pépites** ⇒ appeler *capitalisation* et **rapporter fichier + ligne par destination**.
  Tant que ce n'est pas rapporté, le triage n'est pas fini. (Le case reste, mais il ne suffit pas.)
- **Les acteurs et les REX** ⇒ `_veille/`, qui a son contrat d'admission — pas un `cases/` de plus.
- **Ce qui est retenu** ⇒ `cases/` avec des **pointeurs** dans les skills concernés, jamais des
  recopies, jamais de la doctrine bâtie sur un emprunt.

🔴 **Routé ≠ trouvable : le pointeur va dans le fichier que la session CONSOMMATRICE charge seule** (27/10/2026,
triage d'un pack de skills de design). Pointeur posé dans le README d'un dossier voisin — juste,
relu, poussé. Question suivante de l'humain : *« on pourra retrouver ces skills si on bosse le design du site ? »*
**Non** : une session « site » s'ouvre dans le dossier du site et charge **son** `CLAUDE.md`, qui ne
citait ni le repo ni ce dossier voisin (grep : 0). Corrigé en ajoutant 3 lignes à ce `CLAUDE.md`.
⇒ Avant de déclarer la sortie routée : nommer **la session qui en aura besoin, son `cwd`, le `CLAUDE.md` qu'elle
charge**, et y poser le pointeur. Un README voisin est lu par qui le cherche déjà.
⚠️ Échec bruyant ici (rattrapé par une question), d'où la prose.
Cf *cas interne*.

## Quand NE PAS lancer ce skill

**Ne pas lancer ce skill** si : (a) la décision d'adopter est **déjà prise** — va directement à *tool-autonomy*
ou *api-docs-sweep* ; (b) la source est un **site d'entreprise** à profiler → *site-profiling* ; (c) c'est une
**liste de contacts** à juger contre un barème → *qualify-leads-llm* ; (d) tu cherches à **construire une liste**,
pas à trier une source → *salesnav-list-sourcing* ou *event-sourcing-machine*.

**Et s'arrêter en cours de route** si les branches artefact ET savoir rendent « ignorer » ET que la branche
acteurs ne sort que du bruit : la source est morte, l'écrire en une ligne et fermer. Continuer à creuser une
source vide est le mode d'échec de ce skill.

⚠️ **Mais ne jamais déclarer une source vide sans avoir lu `repost_content`** (§ 1) : le seul faux « vide »
rencontré à ce jour venait de là, pas d'une source réellement pauvre.

---

Cf *cas interne* (le cas et TOUS les chiffres) · *linkedin-post-sourcing* (le gate signal,
la chaîne de moisson) · *unipile* (comptes, quotas, tiers) · *tool-autonomy* / *api-docs-sweep* (la suite,
sur *adopter*) · *qualify-leads-llm* (le juge) · *protocole-experimental* (le prédicat avant les chiffres) ·
*self-supervision-protocol* (GROUND, MESURER, CHEAP-FIRST).
