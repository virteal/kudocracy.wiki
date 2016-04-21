[version anglaise](https://github.com/virteal/kudocracy/wiki/HowTo).

Dans **Kudocracy**, des *Personas* (visiteurs) votent sur des *propositions* pour exprimer une orientation. Soit "_d'accord_", "_pas d'accord_", "_protestation_" (une désapprobation forte, pour signaler des abus/erreurs typiquement), "_blanc_" or "_neutre_".

## Persona

Une persona est un visiteur, doté d'un nom Twitter. Pour l'instant il n'y a pas de contrôle particulier sur qui ces personas sont réellement.

### Alias

Sur la page de connexion, le champ 'alias' est un texte qui sera affiché à coté de votre nom twitter. Ca peut être votre nom complet, un surnom ou ce que vous voulez. Merci d'utiliser _ à la place des espaces éventuels.

## Tags

En plus de voter, les visiteurs peuvent créer des propositions et leur attacher des *tags* pour les classer.

Pour limiter les abus, les visiteurs peuvent émettre des votes de _protestation_. Si de tels protestations dominent, le tag ou la proposition concernée est filtrée. Note : utilisez le tag _#abus_ pour retrouver de tels cas.

## Délégations

Les visiteurs peuvent voter soit directement soit indirectement quand ils délèguent. La délégation n'est pas globale, elle porte sur des propositions à propos de catégories définies par des tags. Par exemple "@pierre #environnement + #fiscal" déléguerait typiquement à Pierre au sujet des propositions à propos des aspects fiscaux des politiques environnementales (en supposant que ces propositions soient taggées correctement).

Il est possible de supplanter un vote indirect par un vote direct, n'importe quand. Il est aussi possible de changer d'avis à n'importe quel moment au sujet d'un vote antérieur.

## Votes

Quand un visiteur émet un vote, le vote est valide pour un certain temps, un an par défaut. Quand ce délai arrive à expiration, le vote expire lui aussi et disparaît.

Quand on organise un "scrutin", il y a généralement un date limite et une liste de qui peut voter. Cette liste constitue "l'électorat".

## Domaines

Un domaine est typiquement un groupe, défini par un profil Twitter. Le nom du domaine est le nom twitter.

Pour créer un domaine, tagger un visiteur avec le tag #domain dans le domaine principal. Ensuite, connectez vous avec le nom twitter du domaine. Dans la page "à votre sujet" il y aura alors un lien "sécurité".

Ce lien pointe vers une page où des autorisations pour les applications Twitter sont spécifiées. Merci de créer l'application twitter (http://apps.twitter.com) pour créer des "tokens". Validez les autorisations en "lecture, écriture et message direct" puis copiez le 4 informations secrètes.

La case à cocher "public" indique qui peut entrer dans le domaine. Quand le domaine est privé, seuls ceux qui sont "suivis" (followers) peuvent entrer.

Pour restreindre qui peut voter (tant dans les domaines privés que publics), merci créer une liste twitter nommée "Kudocracy".

Pour permettre à des curateurs de changer des tags (en sus des auteurs des propositions), merci de créer une liste "Kudocracy curators" (en cours de construction).

## Twitter command line (CLI)

Les membres d'un domaine peuvent envoyer des tweets ou des messages directs pour se connecter, voter ou déléguer. Ces tweets doivent simplement commencer par "kudo" ou "kudocracy".

Exemple:
-  "kudo login" => un message direct avec lien pour se connecter arrive en réponse.
-  "kudo accord #une_prop" => pour voter sur une proposition 
-  "kudo deleger @qqun #untag" => pour établir une délégation

Note: les tweets sont publics, les messages directes sont privés. 

## Astuces

### Commentaire long

Quand un commentaire se termine par **...** la suite n'est affichée que dans la page se concentrant sur la proposition.

### Commentaires internationaux

Pour fournir des commentaires dans plusieurs langues, ajouter **i18n en** devant chaque section. Merci d'utiliser _i18n en_ pour l'anglais, _i18n fr_ pour le français, _i18 it_ pour l'italien, etc. La première section est la section par défaut, elle est utilisée quand aucune section ne correspond à la langue du visiteur.
