<p align="center"><img src="images/logo.svg" width="120" alt="AVIZEN"></p>

<h1 align="center">AVIZEN</h1>
<p align="center"><b>Vos avis Google, l'esprit tranquille.</b><br>Le skill Claude gratuit et open source, branché sur GMB Club.</p>

---

## C'est quoi ?

AVIZEN est un skill pour Claude qui répond à vos avis Google à votre place, avec vos règles.

Chaque matin, vous écrivez « AVIZEN » et Claude :
- liste les avis sans réponse de vos fiches Google ;
- fait écrire chaque réponse par l'IA de GMB Club, puis la relit et la corrige (prénom, langue, signature, ton) ;
- publie seul les avis sans risque, si vous le voulez ;
- vous montre avant publication tous les avis délicats (1-2 étoiles, remboursement, hygiène…).

Rien à installer sur votre ordinateur : tout se passe dans Claude.

## Ce qu'il faut

- Un compte **GMB Club**, avec votre fiche Google reliée (le lien est dans la description de la vidéo AVIZEN sur la chaîne YouTube Cap Sur).
- Un compte **Claude** : le gratuit suffit. https://claude.ai

## Installer (5 minutes)

1. Créez votre compte GMB Club et reliez votre fiche Google.
2. Dans GMB Club, copiez l'adresse du connecteur pour Claude.
3. Dans Claude, ouvrez Paramètres > Connecteurs : https://claude.ai/settings/connectors
   Cliquez sur « Ajouter un connecteur personnalisé », collez l'adresse, validez, puis connectez-vous avec votre compte GMB Club.
4. Toujours dans Paramètres, activez « Création et modification de fichiers » (Capacités). Les skills en ont besoin.
5. Téléchargez [`avizen.zip`](avizen.zip), puis dans Claude : menu Skills > Ajouter > Importer, et choisissez le zip.
6. Ouvrez une nouvelle conversation et écrivez :

```
AVIZEN
```

## Première utilisation : 6 questions, une seule fois

Claude vous demande quelles fiches gérer, tutoiement ou vouvoiement, votre signature, le mode (validation ou confiance), les avis à ne jamais toucher et le contact à donner aux clients mécontents.

![Les 6 questions](images/premiere-utilisation.png)

Il vous rend ensuite un bloc « RÉGLAGES AVIZEN » à coller dans Paramètres > Profil > Instructions personnelles. Vos réglages sont retenus pour toutes les conversations.

![Le bloc de réglages](images/reglages.png)

## Ensuite, chaque matin

![La revue du matin](images/revue-du-matin.png)

*Les exemples ci-dessus sont des maquettes (noms et restaurants fictifs).*

## Le contenu du dépôt

- [`avizen/SKILL.md`](avizen/SKILL.md) : le skill lui-même (les consignes données à Claude).
- [`avizen.zip`](avizen.zip) : le même skill, prêt à importer dans Claude.

## Licence

Gratuit et open source, sous licence MIT. Créé par Brice Lacroix (chaîne YouTube Cap Sur).
