# Skills Triade Ops

Les skills Claude Code que j'utilise en mission, publiées telles que je m'en sers.
[William Bétis](https://www.linkedin.com/in/william-betis/) — [Triade Ops](https://triadeops.com)

## pillage — un lien entre, un verdict sort

Quelqu'un te recommande un post, un outil, un dépôt, une vidéo. Avant d'y passer une journée, la skill te dit ce que c'est et ce que tu en fais.

Tu lui donnes un lien, elle s'occupe de :
1. Te demander à quoi ça doit te servir avant d'ouvrir quoi que ce soit, et vérifier si ton besoin est un problème ou trois.
2. Descendre jusqu'au fond : le post, le post d'origine, le lien, l'article, la vidéo dedans, sa transcription.
3. Trier ce qu'elle trouve en quatre : quelque chose à récupérer, quelque chose à apprendre, un signal d'achat, des gens à connaître.
4. Ce qu'il y a à récupérer (dépôt, outil, pack de prompts) : est-ce réel, vivant, sûr, et nouveau par rapport à ce que tu as déjà.
5. La sécurité avant de lancer quoi que ce soit : licence, accès demandés, secrets en dur.
6. Ce qu'il y a à apprendre : qui parle et ce qu'il vend, si les chiffres ont une méthode ou sont de simples déclarations, si c'est refaisable chez toi.
7. Remonter un chiffre jusqu'à celui qui l'a produit, pas jusqu'à celui qui le relaie.
8. Le signal d'achat : est-ce que l'auteur ou ses lecteurs sont des acheteurs pour toi.
9. Qui c'est : l'auteur, son entreprise, son associé, ses autres dépôts.
10. Les commentaires et les réactions du post : qui a réagi, classés (acheteur, pair, concurrent, collègue de l'auteur), en comptant d'abord la part de collègues.
11. Un brouillon de message pour les personnes qui valent le coup, avec les preuves sur lesquelles il s'appuie.
12. Le verdict en tableau, avec une citation copiée de la source à chaque ligne : pas de citation, pas de ligne.
13. Le rangement : la source gardée avec sa version exacte, sa licence et la commande pour la retrouver.
14. Ce qu'elle refuse de faire seule : écrire dans un CRM, envoyer un message LinkedIn.

### Installer

```bash
git clone https://github.com/TriadeOps/skills.git ~/triade-skills
mkdir -p ~/.claude/skills
ln -s ~/triade-skills/pillage ~/.claude/skills/pillage
```

Puis, dans Claude Code : `/pillage <lien>`.

### Ce qui ne marchera pas tel quel chez toi

La skill est écrite pour mon poste. Elle appelle des choses que ce dépôt ne fournit pas :

- **ma base de connaissances** (« le brain ») : la comparaison « est-ce que j'ai déjà ça ? » cherche dedans. Chez toi, pointe-la vers ton dossier de notes, ou réponds à la question toi-même ;
- **un script de recherche** (`scripts/additivite.py`) : un `grep -rniwE` sur ton dossier fait le même travail ;
- **un accès à l'API LinkedIn** (Unipile) : pour lire un post, ses commentaires et ses réactions. Sans lui, la skill lit un post public par `curl` (§ 1), ou tu lui colles le contenu ;
- **la CLI GitHub** (`gh`) : pour les contrôles sur un dépôt (§ 3). Elle est gratuite ;
- **des fiches et des cas internes**, cités en *italique* : non publiés.

Ce qui marche partout : les questions avant d'ouvrir la source, la descente de lien en lien, les quatre tris, les contrôles sur un dépôt, le verdict à citation obligatoire.

### Ce que j'ai retiré

Les noms de mes clients, les éditeurs et les personnes que j'ai audités, les identifiants de posts, mes chemins de poste. Les règles, les contrôles, les mesures et leurs dates sont ceux de ma version de travail.

## cr-reunion — le compte rendu, et le mail de suivi après un appel de vente

Deux usages dans la même skill.

**Après une séance client** : un compte rendu en trois parties — l'interne complet avec citations et minutages, l'annexe qui ne part pas, la version client prête à relire.

**Après un appel de vente (`follow-up`)** : tu lui donnes la transcription, elle te rend
1. ce que ton prospect veut et ce qui le bloque, dans ses mots, avec le minutage ;
2. qui décide, qui d'autre est dans la boucle, quel budget, pour quand — et pour chacun : dit, dit en partie, ou non dit pendant l'appel ;
3. ce que tu as promis, mot pour mot, et lesquelles de ces promesses n'ont pas de date ;
4. ses objections, mot pour mot ;
5. le mail de suivi : 150 mots au plus, la suite proposée en premier, chaque étape avec un nom et une date, une seule question fermée ;
6. un contrôle avant de rendre : rien d'interne (prix, marge, autres clients, doutes) n'est passé dans le mail.

Elle n'invente rien : une date non prononcée s'écrit « date à confirmer ». Elle n'envoie rien : ni mail, ni brouillon.

### Installer

```bash
git clone https://github.com/TriadeOps/skills.git ~/triade-skills   # si ce n'est pas déjà fait
mkdir -p ~/.claude/skills
ln -s ~/triade-skills/cr-reunion ~/.claude/skills/cr-reunion
```

Puis, dans Claude Code : `/cr-reunion follow-up <chemin de ta transcription>`.

### Ce qu'il faut savoir

- Il te faut **une transcription** de l'appel (ton outil de visio ou ton CRM en produit une).
- Le compte rendu de séance est éprouvé en mission depuis fin août 2026. **Le mode follow-up date du 04/12/2026 et a été joué une fois, sur un de mes appels** : 6 promesses relevées, aucune datée ; un mail de 125 mots. Un essai n'est pas une validation.
- La skill cite mes outils (CRM, notes, messagerie) et mon organisation de travail : l'encadré en tête du fichier dit quoi remplacer.

## Licence

MIT — voir `LICENSE`.
