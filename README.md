# Mon Journal de veille

[google](https.//google.com)
[mdn](https://mdn.com)

## 30/10/2026 - Sécurité de l'Authentifiaction (Site de l'ANSSI)

- **source** : Site gouvernemental de l'ANSSI : https://messervices.cyber.gouv.fr/guides/recommandations-relatives-lauthentification-multifacteur-et-aux-mots-de-passe

**Ce que j'ai appris** :
    **Quels buts** :
        - Analyser les risques lors de la mise en place de l'authentification
        - Privilégier les authentificatitions multifacteurs (double authentifiaction)
        - Privilégier les moyens d'authenfication possédés (e-mail, numéro de téléphones)
        - Adapter la robustesse des mots de passes
        - AVoir un coffre-fort pour stocker les mots de passes
    **Ce qu'il faut faire** :
        - Mémoriser le mot de passe
        - utiliser des mots de passe long (au moins 15 caractère pour un mot de passe fort)
        - Mélanger lettres minuscules, majuscules, chiffres et caractères spéciaux
        - changer régulièrement de mot de passe (tous les 3 à 6 mois)
            - Le changement de mot de passe est à imposer au comptes sensibles
              qui ont des accès à des données ou des fonctionnalités (administrateurs).

**Pourquoi c'est utile en tant que développeur web ?** :
        - La sécurité d'un site, de ses utilisateurs et de son infrastructure, et il faut
          prendre le moins de risques possibles cela passe par des systèmes
          d'authentification robustes.

**Ce que je vais faire et vérifier** : 
        - Garder les mots de passes soit dans ma tête, soit dans un coffre-fort
        - Essayer de modifier régulièrement les mots de passe de mes comptes
        - Suivre les recommandations et créer des mots de passes long et robustes

## 13/11/2026 - Widely available et Newly available : quelle différence ?

**Source: https://developer.mozilla.org/en-US/docs/Glossary/Baseline/Compatibility**

**Ce que j'ai appris**
- Les fonctionnalités répertoriées comme étant largement disponibles bénéficient d'un historique de prise en charge constant dans chacun des navigateurs de référence depuis au moins deux ans et demi.
- Newly avaliable est basée sur la dernière version stable il est possible que cela ne fonctionne pas sur les appareils plus anciens

**Ce qu'il faut faire**

-Vérifier si la fonctionnalité est disponible depuis longtemps sur le navigateur
- Sinon vérifier si la fonctionnalité fonctionne sur l'appareil (à sa dernière version stable)
- Dégager si déprécié

**Pourquoi est-ce utile en tant que développeur**

C'est important de se renseigner sur l'évolution des fonctionnalités (à jour, déprécié etc...)

**Ce que je vais faire et vérifier**

Je doit continuer à vérifier l'évolution des fonctionnalités si accessible ou pas.

# 20/11/2026 : toSorted() sur le site de TC39

**Ce que j'ai appris**

nom : Change Array by Copy

Dans la liste des proposition toSorted() à été accepté dans le but de copier un tableau sans le copier
en même temps que toReverse() et toSplice()

Accepté en 2023

le TC39 est le comité technique d’Ecma International qui fait évoluer ECMAScript ; une proposition passe par des étapes (stages) de 0 à 4 ; au stage 4, elle est terminée et entre dans la norme de l’année.

**Ce qu'il faut faire**

Vérifier l'évolution du code, des fonctions qui peuvent être ajoutées comme toSorted() de faire de la logique métier et de simplifier le code (au lieu de faire cinq lignes de code n'avoir qu'une fonction oare exemple)

**Pourquoi est-ce utile en tant que développeur**

Il faut se renseigner car le code évolue en permanence, des functions peuvent devenir obsolète et être remplacées par de nouvelles function ou déclaration comme var en JS qui n'est plus utilisé on utilise let pour des variables modifiables ou const pour des variables permanentes

**Ce que je vais faire et vérifier**

Regarder sur les sites de W3C ou de TC39 l'évolution des languages de programmation que j'utilise.

# 30/11/2026 : Faille XSS

**Ce que j'ai appris**

1-une injection, c’est une donnée envoyée par l’utilisateur qui est interprétée comme une commande (SQL, système, HTML ou JavaScript) ; le XSS en est une forme, dans le navigateur. 

2-Règles applicables au projet : afficher toute donnée avec textContent (« safe sinks ») ; ne jamais mettre une donnée extérieure dans innerHTML ; valider les saisies.

**Vulnérable si :**

- Les données du l'utilisateur ne sont pas vérifiées ou filtrées
- des données malvveillantes sont potentioellement utilisées ou concaténées, utilisaées


**Ce qu'il faut faire**

Eviter d'utiliser le innerHTML qui pourrais parmettre d'exploiter cette faille.
Ne pas permettre à une commande exterieure d'être utilisée

**Pourquoi est-ce utile en tant que développeur**

La sécurité des utilisateurs et de leurs données est primordiale tout comme les données sensible d'un site (il ne faut pas permettre à qui que ce soit d'accéder à quelconque mot de passe, API de paiement par exemple etc...)

**Ce que je vais faire et vérifier**

NE PAS UTILISER LE innerHTML
Vérifier aux entrées pour les utilisateurs (zones ou l'on pourrais injecter du code) comme les formulaires etc...

# 04/12/2026 : Cookies (traçeurs) reglement de la CNIL et RGPD

**Ce que j'ai appris**

Les cookies sont des données transmise au site notamment le fireprinting (l'identifiant unique de l'utilisatuer selon les paramètres de son navigateur), les pixels invisible ou web bug
mais aussi les cookies HHTP ou flash

Ils sont lus à l'utilisation du site web ou application peut importe son tye (ordinateur, téléphone, tablette etc...) tant qu'elle est connéctée à internet

Il nécessite le consentement préalable de l'utilisateur et à chaque connexion au site ou application c'est-à-dire que si l'utiisateur quitte le site et revient, la demande de consentement doit être faite.
La demande en elle-même doit être visible et simple à comprendre et clairement dire pourquoi elle va être utilisée
Si le consentement est refusé par l'utilisateur, les données ne peuvent être déposés ou lu sur l'appareil de l'utilisateur

Cette obligation s'applique à
- aux responsable du ou des traitements qui déposent les traçeurs (article 82 de la loi informatique et liberté)

- aux éditeurs de sites web et d'applications mobiles ;
- aux régies publicitaires ;
- aux réseaux sociaux qui fournissent des modules de partage sur les réseaux sociaux.

En ce qui concerne les traceurs non soumis au consentement, on peut évoquer :

- les traceurs conservant le choix exprimé par les utilisateurs sur le dépôt de traceurs ;
- les traceurs destinés à l’authentification auprès d’un service, y compris ceux visant à assurer la sécurité du mécanisme d’authentification, par exemple en limitant les tentatives
d’accès robotisées ou inattendues ;
- les traceurs destinés à garder en mémoire le contenu d’un panier d’achat sur un site marchand ou à facturer, à l’utilisateur, le(s) produit(s) et/ou service(s) acheté(s) ;
- les traceurs de personnalisation de l'interface utilisateur (par exemple, pour le choix de la langue ou de la présentation d’un service), lorsqu’une telle personnalisation
constitue un élément intrinsèque et attendu du service ;
- les traceurs permettant l'équilibrage de la charge des équipements concourant à un service de communication ;
- les traceurs permettant aux sites payants de limiter l’accès gratuit à un échantillon de contenu demandé par les utilisateurs (quantité prédéfinie et/ou sur une période limitée) ;
- certains traceurs de mesure d’audience dès lors qu’ils respectent certaines conditions.

**Ce qu'il faut faire**

Toujours afficher une page avec la demande de consentement de l'utilisateur et ce que va faire les traçeurs.

**Pourquoi est-ce utile en tant que développeur**

Nous devons repecter le choix des utilisateurs d'accepter ou non les cookies (traçauers)

**Ce que je vais faire et vérifier**

- Vérifier que mon site ou application demande bien le consentement de l'utilisateur pour l'utilisation de ses données

## 11/12/2026 — Une page HTTPS qui appelle une api

- **Source** : [MIXED CONTENT](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Mixed_content)
- **Ce que j'ai appris** : deux ou trois phrases, avec vos mots.

Mixed content est un mélange entre du HTTP ou des éléménts non sécurisés du HTTP (non sécurisé) et du HTTPS (sécurisé)

Il faut faire un upgrade content qui passe en HTTPS pour chiffrer et sécuriser mais également il existe le blockable content qui créer un canal, les
élements sécurisés sont envoyés dans ce canal ou bloqués ce qui sécurise pour les utilisateurs, évite la casse des pages et bloque absolument tous les élements non sécurisés

Nous pouvons faire une uopgrade content qui passe d'une requête non sécurisée à une requête sécurisée (HTTP au HTTPS)

- **Pourquoi c'est utile pour un développeur web** : une phrase.

Il faut absolument garder les données sécurisés pour l'utilisateur et ne pas utiliser du HTTP ou des élements non sécurisés comme le InnerHTML (cf semaine précédente).
Regrader à ce que des élements non sécurisés ne soit oas dans une page sécurisée.

- **Ce que je vais faire ou vérifier** : une action concrète (réglage, habitude, lecture).

Vérifier si le site est bien en HTTPS (sécurisé) et qu'aucun élements non sécurisés ne soit dans la page

## 18/12/2026 — Fin de version NodeJS (End of Life (EOL))

- **Source** : [End-Of-Life (EOL)](https://nodejs.org/en/about/eol) — site ou auteur (en anglais si possible)
- **Ce que j'ai appris** : deux ou trois phrases, avec vos mots.

Groupe 2 : « When a version reaches End-Of-Life, it means that it will no longer receive updates, including security patches » ; risques : des failles qui ne seront jamais corrigées, des outils qui cessent de fonctionner;
conseil : la section Upgrade to the latest LTS Node.js (OpenJS Foundation, s. d.-b). Liste des mises à jour de sécurité : le 04/12/2026, l’annonce la plus récente (publiée le 02/12) prévoyait des mises à jour pour le mercredi 09/12/2026 : la relire le matin même, avec ses versions concernées (OpenJS Foundation, s. d.-a).
node --version : la version installée en semaine 2 était la 24.21.0 ; un poste en v20 ou plus ancienne est en fin de vie : réinstaller la LTS depuis la page Download (semaine 2), chez soi, après la séance. Revérifier les trois adresses et le tableau avant la séance

- **Pourquoi c'est utile pour un développeur web** : une phrase.

Toujours avoir ses outils de développement à jour est important pour travailler en sécurité 

- **Ce que je vais faire ou vérifier** : une action concrète (réglage, habitude, lecture).

Toujours vérifier que mes outils (NodeJS par exemple) soit à jour