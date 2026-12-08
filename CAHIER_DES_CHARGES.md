# Cahier des charges — Application de notes de frais SGDF

**Version du document :** 1.2\
**Date :** 8 décembre 2026\
**Statut :** Spécification fonctionnelle et technique validée avant développement\
**Langue de l'application :** Français

---

## 1. Présentation du projet

### 1.1. Objectif

Développer une application web simple, responsive et accessible par lien, permettant aux membres d'un groupe des Scouts et Guides de France (SGDF) du territoire de saisir une note de frais et de générer un PDF à imprimer, signer et transmettre aux responsables du groupe avec les justificatifs papier.

Le code est libre et consultable (licence MIT). D'autres territoires peuvent le forker, mais cette éventualité n'impose aucune contrainte particulière de conception.

### 1.2. Principes directeurs

- Simplicité d'utilisation et de maintenance.
- Fonctionnement sans compte utilisateur ni authentification.
- Aucune infrastructure serveur applicative ni base de données centralisée.
- Traitement des données de la note directement dans le navigateur.
- Aucune transmission des données personnelles ou bancaires à un service tiers.
- Configuration des groupes, catégories, fonctions et paramètres par fichiers JSON, maintenus par l'éditeur au moyen de commits GitHub.
- Génération d'un PDF A4 portrait.
- Aucune collecte de statistiques ou mesure d'audience en V1.
- L'application est une aide à la saisie : elle ne contrôle pas l'éligibilité des dépenses au remboursement. L'utilisateur est responsable de savoir si sa demande relève de cette note. Le contrôle des pièces et le traitement du remboursement sont manuels.

### 1.3. Périmètre de la V1

La V1 couvre la saisie d'une note de frais, le calcul des montants, le récapitulatif, la signature facultative du demandeur et la génération/téléchargement du PDF.

Ne sont pas inclus en V1 :

- L'authentification ou la création de comptes.
- La sauvegarde d'une note pour une reprise ultérieure après fermeture de l'onglet.
- L'envoi automatique de la note ou du PDF par courriel.
- Le dépôt numérique des justificatifs.
- La génération de la déclaration sur l'honneur en cas de perte d'un justificatif.
- Le traitement ou le suivi du remboursement.
- La gestion d'une avance supérieure ou égale aux dépenses (traitée par un autre canal).
- Les frais de formation au sens du tarif de la formation, pris en charge directement par le groupe.
- Les statistiques de notes de frais par groupe.
- Le mode hors ligne.
- Le mode sombre.
- Les traductions dans d'autres langues.
- L'administration des configurations depuis l'application.
- La gestion des frais abandonnés.

---

## 2. Architecture et technologies

### 2.1. Hébergement

- Hébergement statique sur **GitHub Pages**.
- Dépôt GitHub public ; toutes les sources sont publiques.
- Un territoire souhaitant utiliser sa propre version peut forker le dépôt et la déployer sur GitHub Pages.

### 2.2. Technologies

- HTML, CSS et JavaScript natifs.
- Fichiers JSON pour les données de configuration.
- jsPDF pour la génération du PDF côté navigateur, dans une version précise conservée dans le dépôt.
- API Canvas HTML pour la signature manuscrite.
- Exécuteur de tests natif de Node.js (`node:test`), sans dépendance supplémentaire.

### 2.3. Ressources locales

Toutes les ressources nécessaires au fonctionnement sont présentes dans le dépôt Git : bibliothèques JavaScript, logos, fichiers JSON, feuilles de style, scripts, polices et icônes éventuelles.

Aucun CDN ni service externe n'est nécessaire au fonctionnement de l'application.

La connexion Internet est nécessaire pour charger l'application et ses fichiers de configuration. Après chargement, la saisie, les calculs et la génération du PDF sont réalisés localement dans le navigateur.

### 2.4. Navigateurs et appareils

Compatibilité visée avec les versions récentes de Safari (iPhone, iPad, macOS), Chrome, Firefox et Edge.

L'application est responsive et utilisable sur ordinateur, tablette et smartphone. Les zones interactives sont adaptées au tactile. Les navigateurs anciens ne sont pas pris en charge.

### 2.5. Sécurité côté navigateur

Les données saisies (notamment l'IBAN) restent dans le navigateur ; elles doivent être protégées contre l'injection de script :

- Politique de sécurité de contenu (CSP) déclarée par balise `<meta>`, limitant les sources de scripts, styles et images à l'origine de l'application.
- Aucune insertion de saisie utilisateur par `innerHTML` ; utilisation de `textContent` ou d'un échappement systématique.
- Aucune bibliothèque tierce chargée depuis l'extérieur.

---

## 3. Organisation du dépôt et configuration

### 3.1. Fichiers de configuration

| Fichier | Rôle |
| --- | --- |
| `groupes.json` | Groupes, adresses, responsables et trésoriers |
| `categories.json` | Natures de dépenses |
| `fonctions.json` | Fonctions proposées au demandeur |
| `parametres.json` | Paramètres généraux : territoire, tarif kilométrique, logos, versions, contact de l'éditeur, liens |

Les noms et emplacements définitifs pourront être ajustés lors de l'organisation du dépôt, sans modifier les règles fonctionnelles ci-dessous.

### 3.2. Configuration dynamique

Les catégories et les fonctions sont entièrement configurables par JSON. Il doit être possible, sans modifier le JavaScript, d'ajouter, supprimer, renommer et réordonner une entrée, et de désactiver une catégorie afin qu'elle ne soit plus proposée aux nouvelles dépenses.

Seule exception : l'identifiant réservé `autre` (catégorie et fonction) déclenche l'affichage d'un champ de description libre (voir §4.3 et §5.3). Cet identifiant doit être documenté dans le README.

### 3.3. Identifiants techniques

Chaque catégorie, fonction et groupe possède un identifiant technique stable, distinct de son intitulé affiché et unique dans sa liste. Le renommage d'un intitulé ne nécessite aucune modification du code.

### 3.4. Exemples de catégories

```json
{
  "id": "vehicule_personnel",
  "nom": "Véhicule personnel",
  "type_saisie": "kilometres",
  "actif": true
}
```

```json
{
  "id": "repas_individuel",
  "nom": "Repas individuel",
  "type_saisie": "montant",
  "actif": true
}
```

Les valeurs autorisées pour `type_saisie` sont `montant` et `kilometres`. Une catégorie désactivée n'est plus proposée pour une nouvelle dépense ; sa définition reste dans la configuration.

### 3.5. Groupes

`groupes.json` contient l'ensemble des groupes du territoire (une vingtaine à terme), ajoutés au fur et à mesure des demandes par commit.

Chaque groupe comporte : un identifiant stable, un nom court, un nom officiel, une commune, une adresse postale complète, une liste de responsables (RG et assistants RG) et une liste de trésoriers.

Exemple indicatif :

```json
{
  "id": "groupe-exemple",
  "nom_court": "Les Aventuriers",
  "nom": "Groupe Scouts et Guides de France Les Aventuriers",
  "commune": "Exempleville",
  "adresse": {
    "ligne1": "12 rue des Scouts",
    "ligne2": "",
    "code_postal": "33000",
    "commune": "Exempleville"
  },
  "responsables": [
    {
      "nom": "Dupont",
      "prenom": "Jean",
      "email": "rg@example.fr",
      "fonction": "rg"
    }
  ],
  "tresoriers": [
    {
      "nom": "Martin",
      "prenom": "Sophie",
      "email": "tresorier@example.fr",
      "fonction": "Trésorière",
      "signataire_principal": true
    }
  ]
}
```

Les adresses e-mail renseignées sont des adresses liées à la fonction (et non des boîtes personnelles). Cette consigne figure dans le README.

### 3.6. Sélection du groupe

Le demandeur commence par choisir son groupe dans une liste déroulante triée par ordre alphabétique du nom court. Le sélecteur est toujours affiché, même s'il n'existe qu'un groupe.

- Le nom officiel est consultable au survol ou au toucher.
- Si plusieurs groupes ont le même nom court, la commune est ajoutée pour les distinguer.
- Le choix du groupe détermine l'adresse, les responsables et les trésoriers utilisés dans le PDF.

### 3.7. Responsables de groupe

Chaque entrée de `responsables` comporte : nom, prénom, adresse e-mail (si disponible) et fonction (`rg` ou `assistant_rg`).

Règle de sélection par défaut :

1. RG titulaire prioritaire ;
2. s'il y a plusieurs RG titulaires, le premier dans le JSON ;
3. en l'absence de RG titulaire, le premier assistant RG.

Le demandeur peut choisir un autre responsable parmi ceux proposés. Un groupe sans aucun responsable sélectionnable ne permet pas la génération du PDF.

### 3.8. Trésoriers

Chaque entrée de `tresoriers` comporte : nom, prénom, adresse e-mail (si disponible), fonction (texte affiché dans le PDF) et le booléen `signataire_principal`.

Un seul trésorier au maximum est signataire principal ; il est placé en tête de liste et sélectionné par défaut. Le choix du trésorier est facultatif. En l'absence de trésorier, les champs correspondants du PDF restent vierges pour être complétés à la main.

### 3.9. Logos et identité territoriale

L'en-tête du PDF comporte le logo national SGDF, le logo du territoire, le nom du territoire, le nom officiel du groupe et son adresse postale complète. Le territoire est représenté par son nom et son logo ; aucune adresse territoriale n'est requise.

Les logos sont placés dans un dossier du dépôt (par exemple `assets/logos/`) et leurs chemins sont configurés dans `parametres.json`. Le logo propre à chaque groupe n'est pas prévu en V1.

Les droits d'utilisation des logos SGDF et territoriaux sont indépendants de la licence MIT du code.

### 3.10. Paramètres généraux

`parametres.json` contient :

- le nom du territoire ;
- le tarif kilométrique unique, `tarif_km`, stocké comme nombre avec point décimal (`0.363`) ;
- les chemins des logos ;
- `version_app`, `version_pdf` et `date_mise_a_jour`, renseignées par l'éditeur à chaque publication ;
- les coordonnées de contact de l'éditeur ;
- les liens vers le dépôt GitHub et les signalements.

Les valeurs susceptibles d'évoluer sont modifiables sans toucher au JavaScript.

### 3.11. Chargement de la configuration

L'application ne contrôle pas le contenu des fichiers JSON : l'éditeur est seul à les modifier et vérifie ses changements avant publication.

Si un fichier de configuration ne peut pas être chargé ou lu, l'application affiche un message simple (« Impossible de charger la configuration. Réessayez plus tard ou signalez le problème. »), propose de réessayer et fournit le lien de signalement. La saisie est alors bloquée.

---

## 4. Interface et parcours utilisateur

### 4.1. Présentation

- Interface moderne, minimaliste et professionnelle ; couleurs SGDF utilisées discrètement.
- Mode clair et français uniquement en V1.
- Interface responsive.
- Aide contextuelle accessible au survol sur ordinateur et au toucher sur mobile, également utilisable au clavier.

### 4.2. Formulaire multiétapes

Le formulaire est organisé en étapes avec une barre de progression informative et non cliquable, doublée d'un texte (« Étape 2 sur 6 »). L'utilisateur avance et revient avec « Retour » et « Continuer ». Les validations sont réalisées à chaque étape.

Les champs obligatoires sont marqués d'un `*`. Les erreurs sont affichées sous le champ concerné avec un message précis en français.

Parcours :

1. Groupe, demandeur et date de création.
2. Dépenses.
3. Avance éventuelle.
4. Coordonnées bancaires (facultatives).
5. Récapitulatif, choix du RG et du trésorier, déclaration et signature facultative.
6. Génération et téléchargement du PDF.

Un bouton « Abandonner la note de frais » est accessible pendant la saisie ; il demande confirmation avant d'effacer les données.

### 4.3. Demandeur

Le demandeur renseigne son prénom, son nom et sa fonction.

- Prénom et nom sont deux champs distincts (2 à 40 caractères chacun) ; le PDF les concatène sous la forme « Prénom Nom ».
- La fonction est choisie dans `fonctions.json`. L'option dont l'identifiant est `autre` ouvre un champ libre obligatoire (2 à 40 caractères), utilisé uniquement pour la note en cours et jamais enregistré.

### 4.4. Date de création

La date de création est renseignée automatiquement avec la date du jour et n'est pas modifiable. Aucun historique de modifications n'est affiché dans le PDF.

### 4.5. Limites de saisie

Pour préserver la mise en page du PDF :

| Champ | Longueur |
| --- | --- |
| Prénom, nom | 2 à 40 |
| Fonction libre | 2 à 40 |
| Description d'une dépense | 10 à 150 |
| Précision « Autre » (nature) | 2 à 20 |
| Lieux de départ et d'arrivée | 2 à 50 chacun |
| Titulaire du compte | 2 à 80 |

---

## 5. Dépenses

### 5.1. Principe général

Chaque dépense doit avoir été personnellement avancée par le demandeur et être imputable à une activité ou à une fonction scoute. La note ne tient pas compte du contexte de la dépense (formation, camp, réunion…) : les natures de dépenses sont indépendantes les unes des autres.

Sont exclus : les dépenses payées directement par le groupe, les tarifs de formation (pris en charge par le groupe) et les frais abandonnés, qui nécessitent un autre formulaire. Une note peut regrouper plusieurs activités et plusieurs mois.

### 5.2. Ajout des dépenses

Les dépenses sont ajoutées une par une ; chaque ligne doit être validée avant d'ajouter la suivante. Chaque dépense comporte : date, description, nature, montant ou kilométrage selon la nature, et type de justificatif.

La date ne peut pas être dans le futur. Aucune ancienneté maximale n'est imposée.

### 5.3. Description et précision « Autre »

- Description libre de 10 à 150 caractères.
- Pour la nature dont l'identifiant est `autre`, un champ de précision de 2 à 20 caractères est obligatoire. Il apparaît uniquement dans le PDF, dans la colonne Nature sous la forme « Autre : précision », et n'est pas conservé après la note.

### 5.4. Catégories initiales

| Identifiant indicatif | Intitulé | Saisie |
| --- | --- | --- |
| `vehicule_personnel` | Véhicule personnel | Kilomètres |
| `transports_commun` | Transports en commun (train, avion, bus/car) | Montant |
| `peages` | Péages | Montant |
| `stationnement` | Stationnement | Montant |
| `repas_individuel` | Repas individuel | Montant |
| `repas_collectif` | Repas collectif | Montant |
| `hebergement` | Hébergement (hôtel, camping, location…) | Montant |
| `materiel_fournitures` | Matériel et fournitures | Montant |
| `activites` | Activités | Montant |
| `frais_administratifs` | Frais administratifs | Montant |
| `communication` | Communication | Montant |
| `autre` | Autre | Montant |

Ces catégories sont des valeurs initiales de configuration, non une liste figée dans le code. Précisions :

- Repas individuels et collectifs sont deux catégories distinctes ; aucun nombre de participants n'est demandé.
- Il n'existe aucune catégorie de formation : le tarif des formations est pris en charge par le groupe ; un déplacement, un repas ou un hébergement lié à une formation se déclare dans sa nature propre.
- La catégorie Communication couvre les frais ponctuels ou récurrents engagés personnellement dans le cadre d'une fonction scoute ; la description précise la période et l'usage.

### 5.5. Montants

Pour les dépenses saisies en montant :

- montant strictement supérieur à zéro, avec deux décimales au maximum ;
- point ou virgule accepté ; saisie et copier/coller acceptés ;
- affichage au format français (`12,50 €`).

Le montant déclaré correspond exactement au justificatif ; aucun remboursement partiel ni prorata n'est prévu.

### 5.6. Véhicule personnel

Pour la catégorie de type `kilometres`, les champs suivants sont obligatoires : lieu de départ, lieu d'arrivée, type de trajet (« Aller simple » ou « Aller-retour ») et kilométrage total réellement parcouru.

Le kilométrage comporte au plus une décimale, accepte le point ou la virgule, correspond au trajet réellement parcouru (aller-retour compris le cas échéant) et n'est jamais multiplié automatiquement par deux.

Le tarif kilométrique est unique pour toute l'application : **0,363 €/km**, stocké dans `parametres.json`. Il est affiché dans le PDF. Le montant est calculé automatiquement (voir §10.2). Les champs propres au véhicule sont masqués pour les autres catégories.

### 5.7. Justificatifs

Chaque dépense est accompagnée d'un justificatif papier. Trois types existent :

- **Justificatif classique** ;
- **Déclaration sur l'honneur** en cas de perte du justificatif original (non générée en V1 : le demandeur fournit une déclaration papier) ; non proposée pour le kilométrique ;
- **Capture d'itinéraire**, obligatoire et appliquée automatiquement aux dépenses kilométriques.

**Numéros de pièce.** Le numéro de pièce est le numéro de la ligne dans le PDF (`01`, `02`, `03`…). Il est attribué automatiquement après le tri chronologique, n'est ni demandé ni affiché pendant la saisie et apparaît uniquement dans le récapitulatif final et dans le PDF.

Le demandeur reporte ce numéro à la main sur chaque justificatif, pour faciliter le traitement manuel :

- un justificatif couvrant plusieurs lignes porte tous les numéros concernés (par exemple « 01 & 02 ») ;
- une ligne appuyée par plusieurs justificatifs : le même numéro est reporté sur chacun.

L'application n'affiche aucun nombre de justificatifs, la correspondance entre lignes et pièces n'étant pas de 1 pour 1. Le contrôle des pièces est manuel.

Mention à afficher dans le PDF :

> Justificatifs : veuillez reporter sur chaque pièce le ou les numéros correspondant aux dépenses du tableau et joindre l'ensemble des justificatifs papier à la présente note de frais.

Il n'y a pas de case de confirmation supplémentaire concernant les justificatifs. Une déclaration sur l'honneur en cas de perte ne garantit pas l'acceptation du remboursement, qui reste soumise aux règles de l'association et au contrôle du trésorier.

### 5.8. Tri, modification et suppression

Les dépenses sont triées par date croissante ; pour une même date, l'ordre de saisie est conservé. Jusqu'à la génération, une dépense peut être modifiée ou supprimée (la suppression demande confirmation) ; toute modification entraîne un nouveau tri et une renumérotation.

---

## 6. Avance

Une note peut comporter une avance unique, facultative, indépendante des dépenses individuelles. Si elle est renseignée : date (non future), montant (strictement positif, deux décimales au maximum, point ou virgule) et mode (virement, espèces ou chèque) sont obligatoires.

**Solde à rembourser = total des dépenses − avance.**

Le solde doit être strictement positif. Le contrôle s'effectue à l'étape 3, puis de nouveau au récapitulatif et à la génération si les dépenses ont été modifiées. Deux messages distincts sont affichés :

- avance supérieure au total : « Une avance supérieure aux dépenses ne peut pas être traitée avec cette application. Contactez le trésorier de votre groupe. » ;
- avance égale au total : « L'avance couvre l'intégralité des dépenses : aucune note de frais n'est à établir. »

Le solde n'est affiché qu'au récapitulatif final. Le récapitulatif présente le total des dépenses, l'avance éventuelle (avec date et mode) et le solde à rembourser.

---

## 7. Coordonnées bancaires

Les coordonnées bancaires sont facultatives : le demandeur peut saisir un IBAN ou joindre un RIB papier.

- Si un IBAN est saisi, le nom du titulaire du compte est obligatoire (il peut différer du demandeur).
- Le BIC n'est pas demandé.

**IBAN :**

- un seul champ, sans seconde saisie ; saisie et copier/coller acceptés ; espaces acceptés ou absents ;
- IBAN français uniquement (préfixe `FR`, 27 caractères) ; comptes en euros uniquement ;
- normalisation avant validation, vérification du format, de la longueur et de la clé MOD 97 ;
- affichage dans le PDF par groupes de quatre caractères.

Si aucun IBAN n'est saisi, le PDF affiche la mention « RIB à joindre à la présente note de frais ». Aucune donnée bancaire n'est transmise à un serveur ni enregistrée dans le dépôt Git.

---

## 8. Choix des responsables

### 8.1. Responsable de groupe

La sélection d'un RG ou assistant RG est obligatoire avant la génération. Le choix par défaut suit le §3.7 ; le demandeur peut en choisir un autre.

Le PDF affiche nom, prénom, fonction et adresse e-mail du responsable choisi, ce qui ne vaut pas approbation. Il comporte systématiquement un cadre de visa :

> Bon pour accord — Visa du Responsable de Groupe

Le cadre est assez grand pour une signature manuscrite après impression ; la date est à compléter à la main.

### 8.2. Trésorier

La sélection du trésorier est facultative ; le signataire principal est proposé par défaut. Si un trésorier est choisi, le PDF affiche nom, prénom, fonction, adresse e-mail et une date de remboursement à compléter. Sinon, ces champs restent vierges. Aucun espace de signature du trésorier ni statut de traitement n'est ajouté au PDF.

---

## 9. Déclaration et signature du demandeur

### 9.1. Déclaration

La case de déclaration suivante est obligatoire et doit être cochée avant la génération :

> Je certifie sur l'honneur l'exactitude des informations figurant dans la présente note de frais et atteste que les dépenses déclarées ont été personnellement engagées dans le cadre de mes activités ou fonctions scoutes.

### 9.2. Signature

La signature dessinée à l'écran est **facultative**. Elle est réalisée dans un Canvas HTML, avec la souris ou le doigt, et propose un bouton pour effacer et recommencer.

- Si une signature est dessinée, elle est intégrée au PDF sous forme d'image et la date de signature est la date du jour de génération.
- Sinon, le PDF contient un cadre de signature vide et une date à compléter à la main, pour permettre l'impression puis la signature manuscrite.

La signature recueillie dans l'application ne doit pas être présentée comme une signature électronique qualifiée au sens du règlement eIDAS.

Le Canvas n'est pas utilisable au clavier ni avec un lecteur d'écran. Cette limite est acceptée, la signature étant facultative et pouvant être apposée à la main après impression.

---

## 10. Récapitulatif et génération du PDF

### 10.1. Récapitulatif

Avant la génération, l'application affiche un récapitulatif complet :

- demandeur et groupe ;
- toutes les dépenses (nature, date, description, montant), avec les informations de trajet pour le kilométrique ;
- numéros de pièces attribués ;
- total des dépenses, avance éventuelle et solde à rembourser ;
- coordonnées bancaires, ou mention du RIB à joindre ;
- RG et trésorier sélectionnés ;
- déclaration et signature éventuelle.

Le récapitulatif permet de **revenir à la saisie** pour corriger n'importe quelle information. Toutes les règles de validation sont réappliquées à la génération.

Un avertissement indique explicitement :

> La génération du PDF finalise la note de frais. Aucune modification ne sera ensuite possible dans l'application.

Le bouton de validation finale est intitulé « Générer la note de frais ».

### 10.2. Calculs et arrondis

Tous les calculs sont réalisés en nombres entiers, sans nombres décimaux flottants.

1. Les montants saisis sont convertis en centimes.
2. Pour une dépense kilométrique, le montant exact est calculé à partir du kilométrage (en dixièmes de kilomètre) et du tarif (en millièmes d'euro), puis arrondi au centime le plus proche, la moitié étant arrondie vers le haut.
3. Le total est la somme des montants individuels arrondis.
4. Le solde est le total moins l'avance.

Exemple : `12,5 km × 0,363 € = 4,5375 €`, soit `4,54 €` pour la dépense. Le total affiché correspond donc toujours à la somme des lignes du PDF.

### 10.3. Contenu du PDF

Le PDF est au format **A4 portrait**, avec une présentation moderne, épurée et professionnelle, utilisant discrètement l'identité visuelle SGDF. Il comporte :

1. **En-tête** : logo national SGDF, logo et nom du territoire, nom officiel et adresse du groupe, titre « NOTE DE FRAIS ».
2. **Demandeur** : prénom et nom concaténés, fonction, groupe, territoire, date de création.
3. **Dépenses** : numéro de pièce, date, description, nature (avec la précision éventuelle), montant, type de justificatif ; pour le kilométrique : départ, arrivée, type de trajet, kilomètres, tarif appliqué et montant calculé.
4. **Récapitulatif financier** : total des dépenses, avance éventuelle (date et mode), solde à rembourser.
5. **Coordonnées bancaires** : titulaire et IBAN, ou mention « RIB à joindre à la présente note de frais ».
6. **Déclaration du demandeur** : texte de la déclaration, signature dessinée ou cadre vide, date.
7. **Visa du RG** : identité, fonction et e-mail du RG choisi, cadre vide pour la signature manuscrite, date à compléter.
8. **Partie trésorier** : nom, prénom, fonction, e-mail, date de remboursement à compléter ; champs vierges si aucun trésorier n'est choisi.

Le PDF contient aussi la mention sur les justificatifs (§5.7) et la mention :

> Le remboursement sera effectué par virement bancaire sur le compte dont les coordonnées sont indiquées ci-dessus ou sur le RIB joint.

### 10.4. Pagination

Le PDF tient sur une page lorsque c'est lisible, sinon sur plusieurs, sans limite arbitraire. En cas de pagination, l'en-tête des pages suivantes est simplifié, le tableau des dépenses se poursuit sans rupture de numérotation, les descriptions longues passent à la ligne et le récapitulatif financier ainsi que les blocs de déclaration et de visa sont regroupés à la fin.

### 10.5. Nom du fichier

Format : `Note_de_frais_Nom_Prenom_Groupe_Date.pdf`. Les caractères spéciaux sont normalisés, les espaces remplacés par `_` et la date exprimée au format `YYYY-MM-DD`.

### 10.6. Aperçu et téléchargement

Après génération, le PDF est présenté dans un aperçu intégré, avec un bouton « Télécharger le PDF ».

Sur les navigateurs qui n'affichent pas correctement un PDF intégré (notamment Safari sur iPhone et iPad), l'aperçu intégré est remplacé par un bouton « Ouvrir le PDF dans un nouvel onglet » et par le bouton de téléchargement.

Le téléchargement utilise le mécanisme standard du navigateur ; l'application ne choisit pas le dossier de destination et ne détecte pas la fin du téléchargement.

La note est finalisée dès la génération réussie. Aucune modification ni régénération n'est ensuite possible ; en cas d'erreur constatée, une nouvelle saisie est nécessaire.

### 10.7. Écran de confirmation

Après génération réussie, l'écran de confirmation indique que le PDF a été généré, affiche le nom du fichier, propose les boutons « Télécharger le PDF » et « Télécharger à nouveau », et rappelle de joindre les justificatifs papier numérotés.

Le PDF et les données de la note restent en mémoire (jamais dans `sessionStorage`) tant que cet écran est affiché. Un bouton explicite « Nouvelle note » les efface et ramène à l'écran initial. Aucun bouton d'impression directe n'est proposé ; l'utilisateur imprime le PDF téléchargé avec les outils de son appareil.

---

## 11. Confidentialité et stockage temporaire

### 11.1. Principes

Aucune donnée personnelle ou bancaire saisie dans une note ne doit être transmise à un serveur applicatif ou à un service tiers, enregistrée dans le dépôt Git, ni collectée à des fins statistiques ou publicitaires. Aucun outil publicitaire, statistique ou analytique n'est intégré.

### 11.2. Sauvegarde temporaire

L'application utilise `sessionStorage` pour sauvegarder temporairement la saisie au fil du parcours et permettre sa restauration après une actualisation accidentelle (demandeur, dépenses, avance, coordonnées bancaires, choix des responsables, déclaration et signature).

`sessionStorage` reste local au navigateur, n'est pas chiffré par l'application, est accessible au JavaScript de la page, ne constitue pas une sauvegarde durable et est normalement supprimé à la fermeture de l'onglet. La V1 ne propose aucune fonction « enregistrer pour plus tard ».

Lors d'une restauration, si la configuration a changé et qu'une saisie référence un groupe, une catégorie, une fonction ou un responsable devenu absent ou désactivé, la saisie est conservée, la référence invalide est signalée et l'utilisateur doit la sélectionner de nouveau.

### 11.3. Avertissement de sortie

Pendant une saisie, l'application utilise le mécanisme standard du navigateur pour avertir l'utilisateur avant une fermeture ou une navigation hors de la page, lorsque le navigateur le permet. Son texte ne peut pas être personnalisé.

### 11.4. Abandon

Après confirmation du bouton « Abandonner la note de frais » : toutes les données de la note, la signature et les données bancaires sont effacées, la sauvegarde `sessionStorage` est supprimée et l'application revient à l'écran initial.

### 11.5. Finalisation

Après génération réussie du PDF, la sauvegarde `sessionStorage` est supprimée. Le PDF et les données restent en mémoire jusqu'à l'action « Nouvelle note » (§10.7).

---

## 12. Mises à jour et maintenance

### 12.1. Gestion par Git

La configuration et son historique sont gérés dans Git par l'éditeur : modification des fichiers JSON et des ressources, enregistrement par commits, branches et pull requests si besoin, retour à une version antérieure par l'historique. L'application ne comporte aucun outil d'administration.

### 12.2. Deux catégories de mises à jour

1. **Mise à jour de configuration** : modification des JSON, logos et paramètres, sans changement de code.
2. **Mise à jour de l'application** : modification du HTML, CSS, JavaScript ou des dépendances.

### 12.3. Versions

`version_app`, `version_pdf` et `date_mise_a_jour` sont définies dans `parametres.json` et mises à jour par l'éditeur à chaque publication. La rubrique « À propos » les affiche.

### 12.4. Cache et vérification des mises à jour

Un versionnement des ressources (par exemple `app.js?v=version_app`) évite qu'un navigateur conserve des fichiers obsolètes. Au démarrage, l'application récupère `parametres.json` sans utiliser le cache (`cache: 'no-store'`) et compare `version_app` à celle chargée.

Une mise à jour ne doit jamais interrompre une saisie en cours :

- aucune note en cours : la nouvelle version peut être chargée automatiquement ;
- note en cours : la mise à jour est différée ;
- après abandon ou après « Nouvelle note » : la mise à jour peut être appliquée ;
- écran de confirmation affiché : la mise à jour attend l'action « Nouvelle note ».

L'implémentation reste compatible avec l'hébergement statique GitHub Pages, sans backend.

---

## 13. Gestion des erreurs

### 13.1. Erreurs de saisie

Les erreurs utilisateur sont affichées dans le formulaire, à proximité du champ concerné, avec un message précis en français (champ obligatoire manquant, montant invalide, IBAN incorrect, date future, avance supérieure ou égale au total, etc.).

### 13.2. Erreurs techniques

Les erreurs techniques (fichier JSON inaccessible, erreur JavaScript, échec de génération du PDF) donnent lieu à un message général compréhensible et, lorsque c'est pertinent, à une possibilité de réessayer.

Un bouton « Copier les détails techniques » permet de copier des informations de diagnostic pour un signalement. Ces détails contiennent uniquement la version de l'application, le navigateur, le fichier en cause et le message d'erreur, **jamais de donnée saisie** (nom, IBAN, montants, signature).

### 13.3. Journalisation

Aucune journalisation distante n'est mise en place : aucune erreur n'est envoyée automatiquement à GitHub ou à un service tiers. La transmission des détails techniques ne peut se faire qu'à l'initiative de l'utilisateur.

---

## 14. Accessibilité

Le niveau visé correspond aux bonnes pratiques de base, sans audit ni déclaration formelle de conformité à un référentiel :

- formulaire entièrement utilisable au clavier, avec un focus visible ;
- chaque champ associé à un `<label>`, et chaque message d'erreur relié à son champ (`aria-describedby`) et annoncé aux lecteurs d'écran ;
- barre de progression doublée d'un texte (« Étape X sur 6 ») ;
- contrastes de texte suffisants (ratio de 4,5:1 au minimum), y compris avec les couleurs SGDF ;
- zones tactiles d'au moins 44 px ;
- information jamais portée par la couleur seule ;
- limite connue : la signature dessinée (§9.2).

---

## 15. Support et rubrique « À propos »

### 15.1. Signalement d'un problème

Un lien « Signaler un problème » est disponible dans le pied de page et dans la rubrique « À propos ». Deux moyens sont proposés :

1. **GitHub Issues** : pour les utilisateurs possédant un compte GitHub ; les tickets sont publics.
2. **Courriel (`mailto:`)** : ouvre la messagerie de l'utilisateur, sans compte GitHub, avec destinataire et objet préremplis.

Des modèles GitHub Issues sont prévus : **Bug** (description, étapes pour reproduire, résultat attendu et obtenu) et **Amélioration** (fonctionnalité souhaitée, besoin, intérêt). L'adresse de contact de l'éditeur est distincte de celles des responsables et trésoriers, et renseignée dans `parametres.json`.

### 15.2. Rubrique « À propos »

Elle présente : nom et objectif de l'application, version de l'application, version du modèle PDF, date de dernière mise à jour, territoire, contact de l'éditeur, lien vers le dépôt GitHub, lien vers les signalements et licence.

Mention à afficher :

> Pour toute question relative à une note de frais, à son remboursement ou à son traitement, veuillez contacter les responsables de votre groupe. Les coordonnées de l'éditeur concernent uniquement le fonctionnement technique de l'application.

Mention d'indépendance :

> Cette application est un outil indépendant, développé à l'initiative de bénévoles. Elle n'est ni éditée ni maintenue officiellement par l'association nationale des Scouts et Guides de France.

---

## 16. Licence et réutilisation

Le code source est distribué sous licence **MIT** : il peut être forké, modifié, redistribué et utilisé, y compris dans un contexte commercial, à condition de conserver la notice de copyright et le texte de la licence. La licence MIT ne confère aucun droit sur les logos SGDF ou territoriaux, dont l'utilisation doit respecter les règles applicables.

---

## 17. README et documentation du dépôt

Le `README.md` explique : l'objectif et les fonctionnalités de l'application ; son fonctionnement ; le déploiement sur GitHub Pages (y compris pour un fork) ; la configuration des groupes (et comment en ajouter un), des catégories, des fonctions, des paramètres et des logos ; l'identifiant réservé `autre` ; la consigne de n'utiliser que des adresses e-mail liées à la fonction ; les dépendances embarquées et leur gestion ; la génération du PDF ; l'exécution des tests ; les moyens de signaler un problème ; la licence et les limites relatives aux logos.

Le présent cahier des charges est ajouté au dépôt (`CAHIER_DES_CHARGES.md` à la racine ou dans `docs/`).

---

## 18. Tests

Les règles de calcul et de validation sont couvertes par des tests unitaires exécutés avec l'exécuteur natif de Node.js, sans dépendance supplémentaire (`node --test tests/`). Ils portent au minimum sur :

- la validation de l'IBAN français (format, longueur, clé MOD 97, normalisation) ;
- les calculs en entiers, les arrondis et le montant kilométrique ;
- le tri des dépenses et la numérotation des pièces ;
- les règles de l'avance (supérieure, égale, inférieure au total) ;
- le formatage des montants et la normalisation du nom de fichier.

---

## 19. Règles fonctionnelles récapitulatives

| Sujet | Règle retenue |
| --- | --- |
| Accès | Public, sans compte |
| Hébergement | GitHub Pages, sans backend ni base de données |
| Configuration | Fichiers JSON dans Git, maintenus par l'éditeur |
| Groupes | Liste triée, jusqu'à une vingtaine, un seul territoire |
| Données de note | Navigateur uniquement ; `sessionStorage` pour la restauration |
| Langue, thème | Français, mode clair |
| PDF | A4 portrait, téléchargement standard du navigateur |
| Envoi par e-mail, impression directe | Non |
| Justificatifs | Papier, numéros de ligne reportés à la main ; capture d'itinéraire pour le kilométrique |
| Tarif kilométrique | Unique, dans `parametres.json` |
| Avance | Facultative ; solde strictement positif |
| IBAN | Facultatif (ou RIB joint) ; France, euros ; titulaire obligatoire si IBAN saisi |
| Signature demandeur | Facultative |
| Visa RG | Cadre manuscrit dans le PDF |
| Choix RG / trésorier | Obligatoire / facultatif |
| Après génération | Saisie terminée ; nouvelle saisie en cas d'erreur |
| Statistiques, publicité | Aucune |
| Accessibilité | Bonnes pratiques de base |
| Licence du code | MIT |

---

## 20. Éléments à renseigner avant la publication

- Nom exact du territoire.
- Logo du territoire et logo national SGDF autorisé à l'usage.
- Données réelles de chaque groupe : nom officiel, adresse et commune.
- Responsables et trésoriers (adresses liées à la fonction) et désignation du trésorier signataire principal.
- Liste initiale des fonctions dans `fonctions.json`.
- Tarif kilométrique : `0.363`.
- Adresse e-mail de contact technique de l'éditeur.
- URL du dépôt GitHub et des signalements.
- Numéros initiaux `version_app` et `version_pdf`.

---

## 21. Critères d'acceptation de la V1

La V1 est conforme lorsque les points suivants sont vérifiés :

1. L'application est accessible publiquement depuis GitHub Pages sans authentification.
2. Elle fonctionne sur les navigateurs récents ciblés et sur ordinateur, tablette et smartphone.
3. Les groupes, catégories, fonctions et paramètres sont chargés depuis les JSON.
4. L'ajout, la suppression, le renommage et la réorganisation des catégories et fonctions ne nécessitent aucune modification du JavaScript.
5. Un message simple s'affiche si la configuration ne peut pas être chargée.
6. Le parcours de saisie respecte les règles de validation et de navigation définies.
7. Les dépenses sont triées et numérotées correctement ; le justificatif d'une dépense kilométrique est automatiquement une capture d'itinéraire.
8. Les montants, kilomètres, avances et soldes sont calculés en entiers conformément aux règles d'arrondi.
9. Une avance supérieure ou égale au total est refusée avec le message approprié.
10. L'IBAN, s'il est saisi, est validé localement ; le titulaire est alors obligatoire ; sans IBAN, le PDF indique qu'un RIB est à joindre.
11. La déclaration est obligatoire ; la signature est facultative et le PDF reste imprimable et signable à la main.
12. Le choix du RG est obligatoire et celui du trésorier facultatif.
13. Le récapitulatif permet de revenir à la saisie.
14. Le PDF contient toutes les informations et zones de visa prévues.
15. Le PDF est prévisualisable (ou ouvrable dans un nouvel onglet sur iOS) puis téléchargeable, y compris une seconde fois depuis l'écran de confirmation.
16. Les données temporaires sont restaurées après actualisation et supprimées après abandon ou génération.
17. Aucune donnée personnelle ou bancaire n'est transmise à un service tiers, et aucune statistique, publicité ou mesure d'audience n'est intégrée.
18. Les détails techniques copiables ne contiennent aucune donnée saisie.
19. Les mises à jour ne peuvent pas interrompre une saisie en cours ni compromettre le téléchargement du PDF.
20. La rubrique « À propos », les liens de signalement et les mentions d'indépendance sont présents.
21. Les bonnes pratiques d'accessibilité du §14 sont respectées.
22. Les tests du §18 passent.
23. Le dépôt comporte le README, le présent cahier des charges, la licence et toutes les ressources nécessaires.

---

**Fin du cahier des charges — V1.2**
