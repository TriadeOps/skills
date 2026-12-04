---
name: cr-reunion
category: Documents / divers
# Invocation manuelle seulement : un compte rendu se lance quand un humain décide que la séance est finie.
disable-model-invocation: true
description: "Préparer un compte rendu de réunion : interne, annexe confidentielle et version client prête à envoyer."
argument-hint: [séance | meeting_id Attio | repo-mission | follow-up <transcription> [notes]]
allowed-tools: Bash Read Write
---

> **Version publique de ma skill de compte rendu, telle que je m'en sers.** Publiée le 04/12/2026 par [William Bétis](https://www.linkedin.com/in/william-betis/) (Triade Ops).
> Ce que j'ai retiré : les noms de mes clients et de leurs interlocuteurs, quelques détails de mission, un commentaire de réglage interne.
> J'ai aussi retiré les dates et heures des séances, deux chiffres de mission et les phrases dites en séance par mes clients (reformulées).
> Ce que j'ai gardé : toutes les règles, tous les contrôles, toutes les mesures.
>
> **Deux usages.** Le compte rendu d'une séance client en trois parties (interne, annexe confidentielle, version client) : c'est
> l'usage d'origine, éprouvé en mission depuis fin août 2026. Et le **mode follow-up commercial**, après un appel de vente :
> `/cr-reunion follow-up <transcription> [notes]` — ajouté le 04/12/2026, joué une fois sur un de mes appels (§ « Mode follow-up commercial »).
>
> **Ce qu'elle appelle et que ce dépôt ne fournit pas** — à remplacer par tes équivalents, ou à ignorer :
> - **une transcription de l'appel** : celle de ton outil de visio ou de ton CRM, collée ou donnée en fichier ;
> - *Attio*, *Notion*, *Gmail* : mes outils (CRM, notes de séance, messagerie) ; les gestes cités valent pour tout outil qui tient ces rôles ;
> - les renvois en *italique* (*kickoff-seance-client*, *cas interne*…) : des fiches et des cas de ma base de connaissances, non publiés ;
> - « le pilote », « workspace », `ROADMAP.md` : mon organisation de travail à plusieurs sessions ; sans objet si tu travailles seul.

# cr-reunion — le CR en trois parties, et l'envoi n'en fait pas partie

## Pourquoi ce skill existe

Deux CR de séance client ont été produits sur la même mission en trois jours, chacun redécouvrant la
même structure et les mêmes pièges. Le second a été écrit contre le premier **recopié à la main comme
template**, parce qu'un commit citait un skill `cr-reunion` **qui n'existait pas** — cas d'école du
« analysé ≠ récupéré ».

**Ce qu'un CR de séance n'est pas** : un résumé. C'est le document qui transforme des intentions en
échéances, et le seul artefact que le client relira. Sa qualité se mesure à **une seule chose** — le
nombre de lignes sortantes qui portent un propriétaire ET une date.

> ⚠️ **Ce skill ne remplace pas *kickoff-seance-client***, qui couvre la CONDUITE de
> la séance et ses 24 heures d'après (republication de l'artefact, demandes d'accès, score). Ici on
> traite le **livrable écrit**. L'un finit où l'autre commence.

## 🔴 La règle qui prime toutes les autres

**Tu écris. Tu n'envoies pas.** Aucun mail, aucun brouillon créé, aucune publication — l'appui sur
« envoyer » appartient à l'humain, sans exception et sans la demander.
Seule exception : un brouillon dans la messagerie, quand l'humain le demande explicitement — jamais
d'office, et l'envoi reste le sien.

⚠️ **Et le contrôle de cette règle est lui-même piégé** : `search_threads` avec `in:draft` rend
**vide** alors que `list_drafts` rend **14 brouillons** sur le même compte (mesuré sur ma boîte).
Vérifier « aucun brouillon n'a été créé » avec une requête de recherche produit un zéro qui prouve la
cécité de l'instrument, pas l'absence. ⇒ **instrument dédié**, cf. *gmail*.

## Les sources — il y en a presque toujours DEUX

Un transcript seul mesure **la source, pas l'événement**. Mesuré sur l'atelier 1 : la reconstitution
depuis le transcript faisait 881 lignes ; la fusion avec les **notes tapées en séance** (page Notion,
modifiée 48 min après la fin) l'a portée à **1 056 lignes**, avec **21 champs** que le transcript ne
portait pas — dont deux décisions fermes, le **déclassement d'un flux mesuré par le client**, un
signal accepté, un signal rejeté et le paradoxe qui invalidait une règle d'exclusion.

**Deux des négatifs annoncés sont tombés** à l'ajout de la seconde source : les affirmations
concernées étaient **écrites sur le support projeté**, donc jamais prononcées.
*Un support ne parle pas ; un transcript n'enregistre pas ce qui est affiché.*

> **n=2, un atelier d'une mission, chiffré** : sur **22 décisions** extraites du transcript seul, la
> page Notion a **renversé 1 négatif** (« un point non abordé » — faux : 20 s inaudibles au transcript, une ligne
> nette dans les notes), **corrigé 1 nom propre** (écrit comme il s'entendait) et **expliqué 1 chiffre** (une
> cadence citée sans le cadre qui lui donnait son sens). Le transcript seul aurait publié le
> négatif. La règle tient dans les deux sens : **les notes disent aussi ce qui n'a PAS été décidé** — 11 dates
> à `______`, 0/7 cases « validé » cochées — et c'est cette absence-là qui fait le CR.

| geste | comment |
|---|---|
| chercher la 2ᵉ source | la page de support/notes de la séance, modifiée **pendant ou juste après** — `notion-search` sur le nom de la séance. ⚠️ **Si 0 résultat, la page peut être SANS TITRE** (créée dans une base, propriété-titre vide — mesuré en septembre 2026, 3 recherches par mots du H1 → 0) : lister les pages par `last_edited_time` décroissant, celle éditée pendant la séance est en tête — recette dans *notion-cli-ntn* |
| **marquer la provenance par champ** | `[transcript mm:ss]` · `[notes …]` · `[les deux]` |
| signaler les concordances | deux sources indépendantes qui disent la même chose valent **plus** qu'un verbatim seul — le dire |
| **ne PAS trancher les divergences** | les lister dans la partie B pour arbitrage humain. 7 sur l'atelier 1, aucune tranchée |

> ### 🔴 MESURÉ : une source unique ne se trompe pas sur le DÉTAIL, elle se trompe sur les DÉCISIONS
>
> Le § ci-dessus chiffrait l'apport de la 2ᵉ source en **volume** (21 champs, 881 → 1 056 lignes) — ce
> qui se lit « on gagne en complétude ». **Faux, et l'écart a été mesuré pour de vrai** :
> même séance, deux rédactions, la v1 sur la seule page de notes (connecteur de transcription tombé),
> la v2 après son retour une heure plus tard.
>
> **3 affirmations RÉFUTÉES · 2 requalifiées · 11 faits ajoutés · 4 asks du tableau final déjà résolus
> en séance et reposés au client à tort.** La plus chère portait sur la **population d'une campagne** :
> la note donnait un seuil d'inactivité, le transcript montrait ce seuil corrigé en séance
> soixante secondes plus tard — une population plus de deux fois plus grande.
>
> | ligne | contenu |
> |---|---|
> | **COMPTÉ** | 3 réfutations, 2 requalifications, 11 faits, 4 asks reposés à tort. Une population plus que doublée |
> | **INFÉRÉ** | **une note tapée en séance capture le DÉBUT d'un échange, pas sa conclusion** — on note la première réponse, puis on écoute au lieu d'écrire. ⚠️ **Inféré d'UNE réfutation sur trois** (celle du seuil) : les deux autres ont des causes différentes — un fait que la page ne pouvait pas porter (la présence d'un participant), et une note trop courte pour désigner son sujet. **Ne pas lire ce mécanisme comme l'explication des trois.** |
> | **cause rivale** | ma prise de notes de cette séance-là était mauvaise (j'animais et je saisissais en même temps) ⇒ chiffre non généralisable |
> | **test discriminant** | rejouer la double rédaction sur une 3ᵉ séance, même personne aux notes, et voir si le taux tient. **NON JOUÉ** |
>
> ⇒ **On REJOUE, on ne rapièce pas.** Un CR rapiécé garde les conclusions de la source manquante, et
> ce sont exactement celles-là qui sont fausses. Réécrire coûte ~30 min ; garder une réfutation coûte
> une campagne construite sur la mauvaise population.
> ⇒ **Et le symétrique de « une case vide ne prouve rien » manquait : une case REMPLIE n'est pas la
> décision.** Elle se lit comme un arbitrage alors qu'elle peut n'être qu'un fragment d'échange. C'est
> le plus traître des deux, parce qu'une case vide alerte et qu'une case remplie rassure.
> ⚠️ **Niveau** : l'échec est **silencieux** — personne ne voit passer un CR faux, et personne ne le
> corrige à la lecture. La table de niveau appellerait donc un
> **contrôle mécanique** ; aucun n'est possible ici (juger si une note est une conclusion demande de
> lire l'autre source). ⇒ reste au cran **skill**, et c'est un choix, pas un oubli.
> Prouvé par *cas interne*.

⚠️ **Deux sources PHONÉTIQUES ne sont pas indépendantes** (transcription automatique + oreille) : leur
concordance ne prouve rien sur un nom propre. Un nom épelé à voix haute a été recopié fidèlement, avec
son erreur, par un CR puis par un brief. **Aucun nom de marque, société ou domaine dans un livrable
client sans résolution au registre.** Sinon : « nom à confirmer ».

⚠️ **Un locuteur de transcript est une source audio, pas une personne** — moins d'étiquettes que de
personnes présentes, mesuré deux séances de suite. Avant toute attribution nominale, appliquer
le **test du dialogue** de *attio*. Et quand une étiquette est disqualifiée : **marquer
« attribution incertaine », jamais réattribuer** — deviner est pire que signaler.

## La structure — trois parties, éprouvée deux fois

```
# Compte rendu — <séance> · <client>
## ⚠️ N avertissements de lecture, avant tout le reste     ← sources, statut, ce qui n'est PAS tranché

# PARTIE A — COMPTE RENDU                                  ← interne, complet, verbatim + timecodes
  1. En-tête            date/heure réelles · présents · sources · qui tient le fichier
  2. Ce qui est ACQUIS  chaque point = verbatim + timecode ; marquer les ✅✅ à deux sources
  3. Ce que le client a CORRIGÉ dans ce qu'on croyait savoir   ← la section la plus rentable
  4. Ce qui reste OUVERT — et qu'on n'escamote pas
  5. Le défaut qui se répète, s'il y en a un
  6. Prochaines étapes — chaque ligne a un PROPRIÉTAIRE et une DATE

# PARTIE B — ANNEXE INTERNE · 🔴 NE PART PAS AU CLIENT
  B1. Argent et périmètre        B2. Delta proposé au pilote (on ne l'écrit pas soi-même)
  B3. Risques et signaux faibles B4. Divergences entre sources, NON tranchées
  B5. Contrôle de fuite de la partie C, avec ses motifs et ses canaris

# PARTIE C — CR CLIENT, PRÊT À ENVOYER · ⚠️ NON ENVOYÉ
## PARTIE C bis — ✅ CE QUI EST RÉELLEMENT PARTI, et ce que l'humain a changé   ← à remplir APRÈS
```

**La partie C bis est ce qui rend le skill mesurable** : l'écart entre ce qu'on a rédigé et ce qui est
parti est la seule donnée qui améliore le CR suivant.

> ✅ **Première C bis réellement remplie — et la mesure est brutale (une mission, remplie deux semaines après l'envoi).**
> **COMPTÉ** — le CR est parti le lendemain de la séance ; le texte envoyé (relu depuis Gmail, `get_message` PLAIN_TEXT) reprend
> **0 ligne sur 88** de la partie C rédigée (761 l., fuite jouée, 48 motifs) — similarité de séquence **0,03**.
> L'humain a **tout réécrit** : 9 rubriques en puces, pas de tableau de dates, un point que la partie C avait retiré
> remis comme proposition à valider plus tard.
> **INFÉRÉ** — la valeur de la partie C n'est pas son texte : c'est la **liste des acquis et des points ouverts** que
> l'humain réordonne dans sa propre voix. Rédiger 761 lignes prêtes à envoyer a coûté une session pour 0 ligne utile.
> **cause rivale** — l'humain n'a pas lu la partie C (elle n'était pas dans son outil de messagerie) ; ou la partie C
> était trop longue pour être collée. **NON écartées** — l'humain n'a pas été interrogé.
> **test discriminant** — au prochain CR, livrer la partie C en **deux formats** (texte prêt + liste d'acquis en 20 lignes)
> et regarder lequel est repris. **NON JOUÉ.**
> ⇒ Deux gestes dès maintenant : **C bis se remplit depuis la boîte d'envoi** (`search_threads` puis `get_message`),
> jamais depuis le souvenir ; et l'écart se **mesure** (lignes reprises / similarité), il ne se raconte pas.

## 🔴 Le défaut qui revient, et le seul chiffre qui compte

Mesuré **deux séances consécutives** sur la même mission :

| séance | lignes sortantes | avec une date |
|---|---|---|
| première séance | 12 décisions | **3** |
| séance suivante | tout le bloc « next steps » | **0** |

Et la page de support de l'atelier l'écrivait elle-même : *« une ligne sans date n'est pas une
prochaine étape, c'est une intention. »*

> ### 🔴 « Il n'y a pas de devoirs de maison » — le bloc dates n'a pas sauté, il a été ANNULÉ
>
> Le tableau ci-dessus compte le symptôme depuis deux séances. Une **troisième** l'a rejoué —
> 12 cellules, 0 remplie — et cette fois le transcript donne la cause, qu'aucune relecture de notes ne
> pouvait donner. Le dispositif était en place : bloc DATES verrouillé dix minutes dans l'ordre du jour
> (*« le bloc 5 ne se coupe jamais »*), et la page **projetée à l'écran** portait la phrase *« une
> ligne sans date n'est pas une prochaine étape, c'est une intention »*. Clôture réelle, par moi :
>
> > *« Je vous fais parvenir le CR […] mais globalement, **il n'y a pas de devoirs de maison**. »*
>
> ⇒ **Les cellules vides sont un enregistrement fidèle.** Le bloc n'a pas été coupé faute de temps
> (la séance a fini à l'heure, à quelques minutes près) : il a été **annulé à voix haute**, par moi, avec de bonnes
> intentions — ne pas surcharger le client.
>
> 🔴 **Et c'est le CLIENT qui est allé chercher les dates**, après les au revoir : une question sur la
> date du prochain rendez-vous, puis une seconde sur une échéance technique.
> **Les deux seules échéances d'une heure et demie de séance ont été produites par ses
> questions à lui.**
>
> ⇒ Renversement du diagnostic porté depuis deux séances : **le problème n'est pas que le client ne
> donne pas de dates, c'est qu'on ne les demande pas.** Trois conséquences, appliquées :
> 1. **La phrase « il n'y a pas de devoirs de maison » ne se prononce pas** tant que le tableau n'a pas
>    été parcouru ligne à ligne. C'est la seule règle de conduite que ce défaut ait jamais produite.
> 2. **Les dates sortent de la séance** : le CR arrive **avec ses échéances proposées**, chacune
>    marquée comme telle, plus le **statut réel** de chaque ligne — `engagement pris` (dit à voix
>    haute, avec sa référence) · `proposée` (par nous) · `jamais abordé` (vérifié par recherche dans le
>    transcript, avec canari positif). Le client répond *oui / non / autre date*.
>    ⚠️ **Déviation assumée de la def-of-done ci-dessous** (« date à confirmer ») : le geste prescrit a
>    échoué trois fois. **Critère de réfutation posé** : si le client ne répond à aucune date proposée,
>    la déviation ne vaut rien et se retire. À mesurer en partie C bis.
> 3. **Le bloc dates passe en OUVERTURE de la séance suivante**, sur les lignes que le CR a ramenées.
>    Un bloc placé en dernier saute : trois séances le prouvent.
> Prouvé par *cas interne*.

⇒ **Le tableau final se remplit en séance, pas après**, et une date non prononcée s'écrit
**« date à confirmer »** — jamais une date inventée. Un champ non répondu s'écrit **« non dit en
séance »** — jamais vide et jamais deviné : *un gabarit rempli d'inférences plausibles est pire qu'un
gabarit vide, parce qu'il se lit comme de la donnée.*

⚠️ **FAIT ≠ OBTENU** (*self-supervision-protocol*) : un CR envoyé n'est pas un CR
qui a produit son effet. Mesuré — un CR parti, puis compté « fait » sur ma carte de suivi : personne, moi compris, ne
regardait s'il avait produit son effet.
Écrire l'effet attendu **et sa date de constat**, pas seulement l'envoi.

## La FORME de la partie C — un gabarit, parce que la retrouver coûte deux réécritures

Mesuré : la partie C a été rédigée **trois fois** — longue (1 656 mots, 19 lignes de
tableau, auto-notée **5/10**), courte (700 mots), puis dans la **forme maison**, obtenue seulement
quand l'intervenant a collé son CR précédent dans le fil. Cette forme existait, elle avait déjà servi,
et elle n'était **consignée dans aucun gabarit**. Deux réécritures pour la retrouver.

```
Objet : CR — <séance> (<jour date>)

Bonjour à tous,
Je vous partage le compte rendu de <la séance>.
N'hésitez pas à corriger / amender si besoin.

**Participants** : Nom (rôle, société), … — l'intervenant en dernier, avec son périmètre.

### <Section thématique>
**Label** : la phrase. Une ligne par fait, le label en gras devant, deux-points, la phrase.
**Label** : …

### Actions & Prochaines Étapes
☐ **Nom** : ce qu'il fait. **Jour date**
☐ **Nom** : … **Jour date**

### Calendrier
**date** — jalon ✅ (si passé)
**date** — jalon à venir

<une ligne d'invitation à revenir + le canal qui marche>
<prénom>
```

**Les trois règles de forme, et la première est contre-intuitive :**
- **Zéro tableau.** Un tableau se lit mal sur téléphone et se colle mal dans un client mail. Les
  actions sont des **cases à cocher**, une par ligne — c'est ce qui rend la relance possible.
- **Le label en gras porte l'information**, la phrase la développe. Un lecteur qui parcourt ne lit que
  les labels et doit s'y retrouver.
- **La recommandation qui décide passe en PREMIER**, avant le compte rendu. Le défaut noté 5/10 n'était
  pas la longueur : c'était d'avoir enfoui en milieu de document le seul paragraphe qui choisissait la
  campagne. Un CR n'est pas un procès-verbal chronologique.

⚠️ **Et la forme du client-facing n'est pas celle du dossier interne.** Les parties A et B de ce même
CR faisaient 570 lignes de tableaux et de timecodes, et elles étaient justes. Le défaut mesuré était
de **traiter le client comme le destinataire du dossier interne**.
Prouvé par *cas interne*.

## Le contrôle de fuite — mécanique, et REJOUÉ par un second lecteur

La partie C est le seul bloc qui sort de la maison. Elle se contrôle, elle ne se relit pas.

1. **Isoler la partie C** dans un fichier temporaire — on ne grep pas le document entier, les parties
   A et B contiennent légitimement ce qu'on traque.
2. **Compter une liste fermée de motifs internes** : TJM · marge · BDC · avenant · le donneur d'ordre
   présenté comme tel · noms de workspaces et de branches · noms de sondes · outils internes · autres
   clients · notes /10 · graphies non vérifiées · **timecodes** (0 attendu côté client).
3. **Deux canaris, pas un** : un **positif** (un mot certainement présent — si le grep ne le voit pas,
   il est aveugle) **et un négatif** (un motif bidon — sinon un motif trop large donnerait les mêmes
   bons chiffres).
4. **Expliquer chaque occurrence restante** plutôt que de la faire disparaître.

🔴 **Et un second lecteur rejoue le contrôle avec SES PROPRES motifs.** Mesuré : producteur **35
motifs** (34 à zéro, 1 expliquée), relecteur **39 motifs de son choix**, tous à zéro, 0 timecode,
canaris positifs francs. **Reprendre la liste du producteur ne teste que ce que le producteur avait
déjà pensé.**

## Mode follow-up commercial — après un appel de vente

Même skill, autre destinataire : un prospect, pas un client en mission. On l'appelle avec
`/cr-reunion follow-up <transcription> [notes]`. Les règles du reste de la skill tiennent toutes ;
ce mode dit seulement ce qui change.

### Ce qui ne change pas
- **Tu écris. Tu n'envoies pas.** Aucun mail envoyé, aucun brouillon créé dans la messagerie.
- **Deux sources si elles existent** : la transcription ET les notes prises pendant l'appel. Une note
  capture le début d'un échange, pas sa conclusion ; la transcription ne voit pas ce qui était à l'écran.
- **Rien d'inventé** : une date non prononcée s'écrit « date à confirmer », un point non abordé
  s'écrit « non dit pendant l'appel ». Jamais de case remplie par déduction. Un mois ou une période
  prononcés (« en janvier ») s'écrivent tels quels, jamais convertis en jour.
- **Un nom propre entendu n'est pas un nom vérifié** (société, outil, personne) : « nom à confirmer »
  tant qu'il n'est pas retrouvé à l'écrit. Dans le mail, une personne dont le nom n'est qu'entendu
  s'écrit par son rôle (« votre DG »).
- **Chaque point retenu porte sa citation et son minutage** dans la partie interne. Pas de citation,
  pas de ligne.

### Ce que le mode rend — trois parties, dans un seul fichier

**PARTIE A — ce que l'appel a établi (pour toi, complet)**
1. En-tête : date, durée, présents, sources lues. La durée est le temps de parole (du premier au
   dernier échange), pas la durée de l'enregistrement.
2. Ce qu'il veut obtenir, dans ses mots (citation + minutage).
3. Ce qui le bloque aujourd'hui, dans ses mots.
4. Qui décide, qui d'autre doit être dans la boucle, avec quel argent et pour quand — et pour chacun
   de ces quatre points : `dit` (citation), `dit en partie` (citation + ce qui manque : « une logique
   de budget, aucun montant »), ou `non dit pendant l'appel`.
5. Ce que TU as promis pendant l'appel : chaque promesse, mot pour mot, avec son minutage.
6. Ce qu'IL a promis.
7. Les objections et les hésitations, mot pour mot.

**PARTIE B — interne, ne part pas au prospect**
- B1. Ce que tu as dit sur le prix, la remise, ta marge, tes doutes, tes autres clients.
- B2. Ce qui manque pour avancer (les `non dit` de A4) : les questions à poser au prochain échange.
- B3. Les promesses de A5 sans date : c'est la liste de ce que tu vas oublier.
- B4. La mise à jour du CRM proposée (étape, montant, prochaine action, date) — proposée, pas écrite.
- B5. Le contrôle de fuite de la partie C (voir plus bas), avec son résultat.

**PARTIE C — le mail de suivi, prêt à relire** (titre du fichier : `# PARTIE C`, en début de ligne)
Forme imposée, parce qu'elle se lit sur un téléphone :
```
Objet : <le sujet de l'appel, dans ses mots> — suite de notre échange

Bonjour <prénom>,
<une phrase : la suite proposée, en premier>

Ce que j'ai retenu de votre situation
- <label> : <une phrase, avec ses mots à lui>     (3 à 5 lignes, pas plus)

Prochaines étapes
☐ <Nom> : <ce qu'il fait>. <jour date | date à confirmer>
☐ <Nom> : …

<une question fermée, une seule : celle qui fait avancer>
<prénom>
```
- **Zéro tableau, zéro minutage, zéro pièce jointe annoncée qui n'existe pas.**
- **La suite proposée passe en premier**, avant le résumé.
- **Chaque ligne de « Prochaines étapes » a un nom ET une date**, ou « date à confirmer ».
- **Pas d'accord par défaut** : jamais « sans retour de votre part, je lance ». On demande le mot.
- **Tutoiement ou vouvoiement : celui de l'appel**, relevé dans la transcription.
- **« Ses mots à lui »** : on raccourcit sa phrase, on n'y ajoute aucun mot qu'il n'a pas dit.
- **La question fermée peut proposer une échéance**, à condition de la présenter comme une proposition.
- **Un prix dit pendant l'appel ne revient pas dans le mail**, sauf si tu le demandes.
- **Signature : ton prénom, comme tu signes d'habitude.**
- **150 mots au plus**, hors objet, cases et signes de ponctuation non comptés.

### Le contrôle de fuite, avant de rendre
Isoler la partie C (tout ce qui suit la ligne qui commence par `# PARTIE C`) et y chercher, mot par
mot : prix, remise, marge, noms d'autres clients, noms de tes outils internes (donne ta liste une fois,
elle se garde), doutes de B, minutages. Les outils du prospect ne sont pas une fuite. Attendu : 0. Vérifier d'abord que la
recherche voit un mot qu'on sait présent dans C (sinon elle est aveugle). Chaque phrase de C qui
promet ou propose se confronte à A5 : une promesse écrite dans le mail doit avoir été dite pendant l'appel.

### Fini quand
- [ ] trois parties, la C isolable
- [ ] chaque ligne de A porte une citation et un minutage
- [ ] chaque prochaine étape a un nom et une date, ou « date à confirmer »
- [ ] contrôle de fuite joué, résultat écrit en B5
- [ ] aucun envoi, aucun brouillon

> ✅ **Joué une fois pour de vrai (décembre 2026)** — un de mes appels de découverte (989 lignes de
> transcription automatique, une seule source), par un agent Opus sans autre contexte que ce mode. **COMPTÉ** : mail de
> 125 mots, 6 promesses du vendeur relevées mot pour mot (0 avec une date), 6 objections, « qui décide » et le montant
> du budget rendus `non dit` ; 4 citations revérifiées par grep contre la transcription (4/4, témoin négatif à 0) ;
> le tarif dit pendant l'appel est resté hors du mail. **Huit trous de consigne remontés par l'agent et corrigés dans
> le texte ci-dessus** (statut `dit en partie`, durée, mois prononcé, nom entendu → rôle, « ses mots », prix dit,
> liste des outils internes, marqueur de la partie C). **NON MESURÉ** : la reprise du mail par l'humain (partie C bis),
> un appel à deux sources, un second appel. n = 1, ce n'est pas une validation.

## Frontières, quand plusieurs workspaces travaillent

- **Le CR sort du périmètre de la filière qui anime la séance** — consommateur différent (le client),
  contrainte différente (fuite). Ce n'est pas le même métier que préparer un atelier.
- **On n'écrit pas dans `ROADMAP.md`** : on propose un delta en partie B, le pilote l'écrit.
- **Un défaut trouvé dans le fichier d'un autre workspace se RENVOIE, il ne se corrige pas.** Mesuré :
  le signaleur en voyait **1**, le propriétaire en a trouvé **4** — dont 2 dans des fichiers que le
  signaleur ne connaissait pas. Le propriétaire sait où son affirmation vit ailleurs ; pas le voisin.
- **Démarrer sur une capture déjà fusionnée** : un CR lancé sur une source unique rate ce que la 2ᵉ
  portait. Vérifier avant d'écrire, avec un canari.

## Def-of-done

```bash
grep -c -E '\[[0-9]+:[0-9]{2}\]' <CR>        # décisions ancrées (60 sur l'instance 2)
sed -n '/^# PARTIE C/,$p' <CR> > partie_c.txt
grep -c -E '\[[0-9]+:[0-9]{2}\]' partie_c.txt # 0 — aucun timecode côté client
grep -c 'date à confirmer' <CR>              # aucune date inventée
grep -n 'PARTIE A\|PARTIE B\|PARTIE C' <CR>  # les trois parties existent
```

- [ ] Trois parties, la C isolable mécaniquement
- [ ] Chaque décision : **verbatim + timecode** ; provenance marquée si deux sources
- [ ] Tableau final : **chaque ligne a un propriétaire ET une date** (ou « date à confirmer »)
- [ ] Contrôle de fuite joué **avec ses deux canaris**, résultat écrit dans la partie B
- [ ] Divergences entre sources **listées et non tranchées**
- [ ] **Aucun envoi, aucun brouillon** — vérifié à l'instrument dédié
- [ ] Partie C bis créée (vide), à remplir après l'envoi réel

**Annoncer ≠ avoir fait** : écrire → relire **depuis la destination** → puis annoncer.

## Maintenance

Prouvé sur deux missions, même intervenant — **échantillon favorable, ce n'est pas une validation**.
La partie C bis a été remplie trois fois (une fois plus haut, deux fois ci-dessous) : l'écart entre le
rédigé et le parti est mesuré, de 0 ligne reprise à 24 sur 30. Ce qui reste à mesurer : le mode
follow-up commercial, dont la partie C bis n'a jamais été remplie.

> ✅ **C bis n=2, et cette fois le texte a été repris (autre mission, un point hebdo, mesuré le lendemain).** Deux mails rédigés
> par le skill dans la même session, relus depuis `in:sent` :
> - mail d'échantillon (9 lignes proposées la veille au soir) → **0 ligne reprise** : le pilote a recadré en
>   une matière de test (38 lignes, plus de matière que le CR n'en avait) ;
> - réponse à un go écrit du client (13 lignes) → **8/13 reprises telles quelles, similarité 0,89**. Ce que l'humain
>   a changé est instructif : il a remplacé mon **go par défaut** (lancer sauf retour avant une échéance)
>   par une **demande expresse** (confirmer expressément que le livrable est validé et figé), gardé
>   le go par défaut pour les trois points secondaires, et adouci la date (« ETA espéré »).
> **COMPTÉ** : 0/9 puis 8/13 · **INFÉRÉ** : la reprise monte quand le brouillon est une **réponse courte à un mail
> précis** (liste de points fermés), et tombe à zéro quand il précède une livraison que le pilote reformule ·
> **cause rivale** : le second mail a été écrit après que j'ai dicté sa correction en séance (« ne dis pas sauf
> retour, dis confirmez-moi ») — la reprise mesure aussi la négociation du texte, pas seulement sa qualité initiale.
> **NON écartée** · **test discriminant** : au prochain CR, mesurer le CR hebdo lui-même (long + format court de
> 15 lignes, les deux dans le fichier — c'est le test « deux formats », **toujours NON JOUÉ** : ce CR
> n'est pas encore parti).
> ⇒ Deux règles de rédaction qui sortent de la mesure : **un go par défaut n'est pas un go — demander le mot
> (« validée », « figée ») quand la décision engage un lot payant** ; et **mettre en premier le chiffre que le client
> compte réellement** (celui sur lequel il juge le livrable, pas celui qu'on a produit).

> ✅ **C bis n=3 — le CR hebdo lui-même, repris à 24/30 (même mission, un point suivant, mesuré le jour même).** Deux sources
> (transcript Attio + page Notion projetée), partie C rédigée, auto-notée **6,5/10** à la demande de l'humain, réécrite
> (v2), puis amendée sur sa dictée (v3 : retirer la mention d'une personne absente), brouillon Gmail créé
> **sur demande explicite**, envoyé par l'humain 1 h plus tard.
> **COMPTÉ** : 30 lignes rédigées → **24 reprises telles quelles**, similarité **0,96** ; format long retenu, format court
> inutilisé (test « deux formats » : **joué, le long gagne** — n=1). Changements humains : une nuance ajoutée
> (une exception à une règle de tri) ; **4 actions client fusionnées en 1 « date à confirmer »**, deux
> questions de détail retirées (deux critères de tri de la base) — **volontairement, motif donné par l'humain :
> un niveau de détail trop fin** ; ses propres dates gardées ; préfixe d'objet maison, signature « Will ».
> ⚠️ J'avais d'abord lu la disparition comme une **perte accidentelle par fusion** — faux, corrigé par l'humain :
> **un retrait n'est pas une perte ; demander le motif avant de l'interpréter.**
> **Règle de niveau** : le CR client reste au niveau des **livrables, décisions et échéances** ; les critères de détail
> (un seuil, un cas particulier) ne font pas une ligne d'action — ils vivent dans le fichier de travail
> ou se règlent à l'oral. **Cause rivale** de la reprise haute : trois itérations dictées dans la même session. **Non écartée.**
> ⇒ Trois gestes : (1) **l'auto-revue adverse AVANT le brouillon** a trouvé ce que le contrôle de fuite ne voit pas —
> une contradiction B↔C (pistes hors mission « à ne pas engager » en B, **proposées** en C), un statut non sourcé côté
> client (un avancement tiré de NOTRE support, contredit par le transcript), un compte de séances inventé ;
> le contrôle de fuite cherche des MOTS, pas des engagements ⇒ **ajouter au contrôle : chaque phrase de C qui
> propose/engage se confronte à B.1** ; (2) **une absence se confirme avant d'écrire le nom de l'absent dans C** —
> l'humain a retiré les mentions de la personne absente ; (3) **filtrer le « micro » avant d'écrire C** : une action
> client = un livrable ou une décision de périmètre, pas un critère de détail.
> Piège outil mesuré au passage : `update_draft` sans `to`/`subject` **conserve** les modifs faites à la main par
> l'humain entre-temps (objet, destinataires) — relire le brouillon complet après, ne pas présumer la version.
