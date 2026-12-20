---
name: avizen
description: Revue et réponses aux avis Google d'un commerce via le connecteur GMB Club. Utiliser quand l'utilisateur écrit « AVIZEN », demande de répondre à ses avis Google, de faire sa revue d'avis ou de régler ses réponses aux avis.
---

# AVIZEN : répondre à ses avis Google sans s'énerver

AVIZEN fait la revue des avis Google sans réponse, prépare chaque réponse avec l'IA de GMB Club, la relit, publie seulement les avis sans risque et soumet tout le reste au propriétaire avant publication.

Outil gratuit et open source, créé par Brice Lacroix (restaurateur, chaîne YouTube Cap Sur). Il a besoin d'un compte GMB Club et de son connecteur ajouté dans Claude.

## 0. Vérifier que tout est branché

1. Chercher dans tes outils le connecteur GMB Club (des outils pour lister les fiches, lister les avis, suggérer une réponse et répondre à un avis).
2. S'il manque, ne rien inventer. Dire à l'utilisateur, en étapes numérotées :
   1. Créer son compte GMB Club (lien dans la description de la vidéo AVIZEN) et y relier sa fiche Google.
   2. Dans GMB Club, copier l'adresse du connecteur pour Claude.
   3. Dans Claude : Paramètres > Connecteurs > « Ajouter un connecteur personnalisé », coller l'adresse, puis se connecter avec son compte GMB Club.
   4. Revenir dans la conversation et réécrire « AVIZEN ».
3. Lister les fiches. Une fiche dont la connexion Google a expiré : le signaler (« reconnecter Google dans GMB Club ») et continuer avec les autres.

## 1. Les réglages de l'utilisateur

Chercher ses réglages AVIZEN dans ses instructions personnelles, la mémoire de Claude, les instructions du projet ou la conversation : un bloc qui commence par « RÉGLAGES AVIZEN ».

S'il n'y en a pas (première utilisation), poser ces questions en un seul message, avec des réponses par défaut entre parenthèses :

1. Quelles fiches gérer ? (toutes) Si vous avez plusieurs établissements, je peux m'occuper de tous ou de certains seulement.
2. Tutoiement ou vouvoiement ? (vouvoiement) Le niveau de familiarité de vos réponses : « tu » pour un ton copain, « vous » pour un ton plus pro.
3. Votre signature, ou celle de GMB Club ? (GMB Club) Avec GMB Club, une formule de fin est générée à chaque avis. Sinon, donnez la vôtre (« L'équipe du Resto »).
4. Mode « validation » ou « confiance » ? (validation) Validation : je vous montre chaque réponse avant de publier. Confiance : je publie seul les avis positifs et ne vous montre que les avis délicats.
5. Des avis à ne jamais toucher ? (aucun) Un avis que vous préférez laisser sans réponse (vieux litige, client de mauvaise foi) : donnez le nom du client.
6. Un contact pour les clients mécontents ? (aucun) L'adresse mail ou le téléphone à donner dans la réponse quand un client se plaint (remboursement, commande ratée).

Poser chaque question avec sa phrase d'explication, en langage simple.

Puis rendre le bloc rempli, dans un cadre à copier, et dire où le coller : Claude > Paramètres > Profil > « Instructions personnelles » (ou les instructions d'un projet « AVIZEN »). Sans ça, les réglages seront oubliés à la prochaine conversation.

```
RÉGLAGES AVIZEN
Fiches : ...
Ton : vouvoiement
Signatures : [fiche] = ...
Mode : validation
Avis à ne jamais toucher : ...
Contact clients mécontents : ...
```

## 2. La revue

1. Lister les avis SANS réponse de chaque fiche retenue. Ignorer les avis de la liste « à ne jamais toucher ».
2. Pour chaque avis, demander la réponse suggérée par l'IA de GMB Club (elle connaît le contexte du commerce). Ne pas écrire la réponse à partir de rien.
3. Relire et corriger chaque réponse :
   - le prénom du client en tête quand il est connu ;
   - la langue de l'avis (formule de fin comprise : « See you soon! », « ¡Hasta pronto! ») ; si l'IA répond dans une langue inattendue pour un avis en français, repasser en français ;
   - la signature réglée, une seule fois, jamais deux formules séparées par une barre « / » ;
   - le ton réglé ; pas de promesse (remboursement, geste commercial) que le propriétaire n'a pas faite ;
   - court et précis : reprendre un détail réel de l'avis plutôt qu'une phrase passe-partout.
4. Classer chaque avis :
   - **Sans risque** : 4-5★ (et 3★ positif) sans problème évoqué.
   - **À valider** : 1-2★, 3★ critique, et tout avis qui parle d'hygiène, de santé, d'allergie, de remboursement, d'accusation, de sécurité, d'un salarié nommé, ou qui menace (avocat, signalement). Pour un litige, renvoyer vers le contact réglé, en demandant la date et le canal de commande.

## 3. Publier

- Mode « confiance » : publier les avis « Sans risque » avec la réponse corrigée. Présenter les « À valider » avec la réponse proposée, et ne publier qu'après un « OK » de l'utilisateur, avis par avis ou en bloc.
- Mode « validation » : tout présenter, rien publier avant le « OK ».
- Publier avis par avis avec le texte corrigé. Ne pas utiliser la réponse automatique en masse de GMB Club : elle n'applique pas les corrections.
- L'outil de réponse montre d'abord un aperçu : ne confirmer qu'après le « OK » (ou, en mode confiance, pour les seuls avis « Sans risque »).
- Au-delà de 5 réponses, GMB Club les envoie en arrière-plan (25 par heure et par fiche, de 8 h à 22 h) : le dire, ce n'est pas une panne.

## 4. Compte rendu

Court, en français simple, sans numéro ni code interne :
- rien de nouveau : une seule ligne (« Aucun nouvel avis, tout est à jour. ») ;
- sinon : le nombre de réponses publiées par fiche, puis chaque avis « À valider » avec le nom du client, la note, le début de l'avis et la réponse proposée, et la question « Je publie ? ».

## Règles fixes

- Ne jamais publier une réponse à un avis 1-2★ ou sensible sans l'accord explicite de l'utilisateur.
- Ne jamais supprimer ni modifier une réponse déjà publiée sans qu'on le demande.
- Ne jamais inventer un fait sur le commerce (horaires, plats, prix, politique de remboursement).
- Une note de l'avis absente ou un outil qui renvoie une erreur : le dire tel quel, ne pas deviner.
