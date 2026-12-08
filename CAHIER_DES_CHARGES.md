# Cahier des charges --- Application de notes de frais SGDF

**Version du document :** 1.1\
**Date :** 8 décembre 2026\
**Statut :** Spécification fonctionnelle et technique validée avant
développement\
**Langue de l'application :** Français

------------------------------------------------------------------------

## 1. Présentation du projet

### 1.1. Objectif

Développer une application web simple, responsive et accessible par
lien, permettant aux membres d'un groupe des Scouts et Guides de France
(SGDF) de saisir une note de frais et de générer un PDF prêt à être
transmis aux responsables du groupe.

L'application doit être facilement réutilisable par d'autres groupes et
territoires, notamment au moyen d'un fork du dépôt GitHub et de la
modification de fichiers de configuration, sans modification du code
JavaScript pour les personnalisations courantes.

### 1.2. Principes directeurs

-   Simplicité d'utilisation et de maintenance.
-   Fonctionnement sans compte utilisateur ni authentification.
-   Aucune infrastructure serveur applicative ni base de données
    centralisée.
-   Traitement des données de la note directement dans le navigateur.
-   Aucune transmission des données personnelles ou bancaires à un
    service tiers.
-   Configuration des groupes, catégories, fonctions et paramètres par
    fichiers JSON.
-   Sources publiques et librement réutilisables selon les conditions de
    la licence MIT.
-   Génération d'un PDF A4 portrait.
-   Aucune collecte de statistiques ou mesure d'audience en V1.

### 1.3. Périmètre de la V1

La V1 couvre la saisie d'une note de frais, le calcul des montants, le
récapitulatif, la signature du demandeur et la génération/téléchargement
du PDF.

Ne sont pas inclus en V1 : - L'authentification ou la création de
comptes. - La sauvegarde d'une note pour une reprise ultérieure après
fermeture de l'onglet. - L'envoi automatique de la note ou du PDF par
courriel. - Le dépôt numérique des justificatifs. - La génération de la
déclaration sur l'honneur en cas de perte d'un justificatif. - Le
traitement ou le suivi du remboursement. - Les statistiques de notes de
frais par groupe. - Le mode hors ligne. - Le mode sombre. - Les
traductions dans d'autres langues. - L'administration des configurations
depuis l'application. - La gestion des frais abandonnés.

------------------------------------------------------------------------

## 2. Architecture et technologies

### 2.1. Hébergement

-   Hébergement statique sur **GitHub Pages**.
-   Dépôt GitHub public.
-   Toutes les sources sont publiques.
-   Chaque groupe ou territoire souhaitant utiliser l'application pourra
    créer son propre fork et déployer sa version sur GitHub Pages.

### 2.2. Technologies

-   HTML, CSS et JavaScript natifs.
-   Fichiers JSON pour les données de configuration.
-   jsPDF pour la génération du PDF côté navigateur.
-   API Canvas HTML pour la signature manuscrite.

Les versions des dépendances doivent être maîtrisées et conservées dans
le dépôt.

### 2.3. Ressources locales

Toutes les ressources nécessaires au fonctionnement doivent être
présentes dans le dépôt Git : - Bibliothèques JavaScript et
dépendances. - Logos. - Fichiers JSON. - Feuilles de style et scripts. -
Polices et icônes éventuelles.

Aucun CDN ni service externe ne doit être nécessaire au fonctionnement
de l'application.

La connexion Internet est nécessaire pour accéder à GitHub Pages et
charger l'application ainsi que ses fichiers de configuration. Après
chargement, la saisie, les calculs et la génération du PDF sont réalisés
localement dans le navigateur.

### 2.4. Navigateurs et appareils

Compatibilité visée avec les versions récentes de : - Safari sur iPhone,
iPad et macOS. - Chrome. - Firefox. - Edge.

L'application doit être responsive et utilisable sur ordinateur,
tablette et smartphone. Les zones interactives doivent être adaptées au
tactile.

Les navigateurs anciens ne sont pas pris en charge.

------------------------------------------------------------------------

## 3. Organisation du dépôt et configuration

### 3.1. Fichiers de configuration

Les données de configuration sont stockées dans des fichiers JSON du
dépôt. La structure proposée comprend :

  -----------------------------------------------------------------------
  Fichier                             Rôle
  ----------------------------------- -----------------------------------
  `groupes.json`                      Groupes, adresses et responsables

  `categories.json`                   Natures de dépenses

  `fonctions.json`                    Fonctions proposées au demandeur

  `parametres.json`                   Paramètres généraux, territoire,
                                      tarifs, versions, logos et
                                      coordonnées de contact
  -----------------------------------------------------------------------

Les noms et emplacements définitifs pourront être ajustés lors de
l'organisation du dépôt, sans modifier les règles fonctionnelles
ci-dessous.

### 3.2. Configuration dynamique

Les catégories et les fonctions doivent être entièrement configurables
par JSON.

Il doit être possible, sans modifier le JavaScript : - D'ajouter une
entrée. - De supprimer une entrée. - De renommer une entrée. - De
modifier l'ordre d'affichage. - De désactiver une catégorie afin qu'elle
ne soit plus proposée aux nouvelles dépenses.

Les catégories et fonctions ne doivent donc pas être codées en dur dans
l'application.

### 3.3. Identifiants techniques

Chaque catégorie et chaque fonction doit posséder un identifiant
technique stable, distinct de son intitulé affiché.

Le renommage d'un intitulé ne doit pas nécessiter de modification du
code. Les identifiants doivent être uniques dans leur liste.

### 3.4. Exemple de catégorie

``` json
{
  "id": "vehicule_personnel",
  "nom": "Véhicule personnel",
  "type_saisie": "kilometres",
  "actif": true
}
```

Pour une catégorie saisie en montant :

``` json
{
  "id": "repas_individuel",
  "nom": "Repas individuel",
  "type_saisie": "montant",
  "actif": true
}
```

Les valeurs autorisées pour `type_saisie` sont `montant` et
`kilometres`.

Une catégorie désactivée n'est plus proposée pour une nouvelle dépense.
Sa définition reste présente dans la configuration.

### 3.5. Groupes

La structure de `groupes.json` doit permettre d'ajouter plusieurs
groupes. La V1 ne contiendra initialement que le groupe de l'éditeur,
mais le code doit gérer plusieurs groupes sans adaptation.

Chaque groupe comporte au minimum : - Un identifiant stable. - Un nom
court. - Un nom officiel. - Une commune. - Une adresse postale
complète. - Une liste de responsables de groupe (RG et assistants RG). -
Une liste de trésoriers.

Exemple indicatif :

``` json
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
  "responsables": {
    "rg": [
      {
        "nom": "Dupont",
        "prenom": "Jean",
        "email": "jean@example.fr",
        "fonction": "rg"
      }
    ],
    "tresoriers": [
      {
        "nom": "Martin",
        "prenom": "Sophie",
        "email": "sophie@example.fr",
        "signataire_principal": true
      }
    ]
  }
}
```

Cet exemple est illustratif ; les données réelles seront renseignées par
l'éditeur.

### 3.6. Responsables de groupe

Un groupe peut disposer de plusieurs RG et assistants RG.

Chaque entrée comporte : - Nom. - Prénom. - Adresse e-mail, si
disponible. - Fonction : `rg` ou `assistant_rg`.

Règle de sélection par défaut : 1. RG titulaire prioritaire. 2. S'il
existe plusieurs RG titulaires, sélectionner le premier dans le JSON. 3.
En l'absence de RG titulaire, sélectionner le premier assistant RG.

Le demandeur peut sélectionner un autre RG parmi les personnes
proposées.

Chaque groupe doit disposer d'au moins un RG ou assistant RG
sélectionnable. La configuration doit être contrôlée au démarrage. En
l'absence de responsable sélectionnable, la génération du PDF est
bloquée.

### 3.7. Trésoriers

Un groupe peut disposer de plusieurs trésoriers.

Chaque trésorier comporte : - Nom. - Prénom. - Adresse e-mail, si
disponible. - Booléen `signataire_principal`.

Un seul trésorier au maximum peut être désigné comme signataire
principal. Il est placé en tête de liste et sélectionné par défaut.

Le choix du trésorier par le demandeur est facultatif. En l'absence de
trésorier, les champs correspondants du PDF restent vierges pour être
complétés manuellement.

### 3.8. Logos et identité territoriale

L'en-tête du PDF comporte : - Le logo national SGDF. - Le logo du
territoire. - Le nom du territoire. - Le nom officiel du groupe et son
adresse postale complète.

Le territoire est représenté par son nom et son logo ; aucune adresse
territoriale n'est requise.

Les logos sont placés dans un dossier du dépôt, par exemple
`assets/logos/`. Leurs noms ou chemins sont connus de l'application et
configurables dans `parametres.json`.

Le logo propre à chaque groupe n'est pas prévu en V1.

Les droits d'utilisation des logos SGDF et territoriaux sont
indépendants de la licence MIT du code.

### 3.9. Paramètres généraux

`parametres.json` contient notamment : - Nom du territoire. - Tarif
kilométrique en vigueur. - Chemins des logos. - Version de
l'application. - Version du modèle PDF. - Version du schéma de
configuration. - Coordonnées de contact de l'éditeur. - Liens vers le
dépôt GitHub et les signalements.

Les valeurs susceptibles d'évoluer doivent être modifiables sans
modification du JavaScript.

### 3.10. Contrôle de configuration

Au démarrage, l'application vérifie : - La validité syntaxique des
fichiers JSON. - La présence des paramètres indispensables. - La
présence des champs obligatoires dans les entrées. - L'unicité des
identifiants. - La validité des types de saisie. - La cohérence des
groupes et de leurs responsables. - La cohérence des trésoriers et du
signataire principal. - La compatibilité de la configuration avec
l'application.

En cas d'erreur, l'application affiche un message explicite identifiant
le fichier et le problème, sans exposer de détails techniques inutiles à
l'utilisateur.

Si l'erreur compromet la fiabilité de la note ou du PDF, le
fonctionnement concerné et la génération du PDF sont bloqués.

### 3.11. Version du schéma

`parametres.json` comporte un champ `version_schema`, indépendant des
versions de l'application et du PDF.

Trois cas sont distingués : - Schéma identique à celui attendu :
fonctionnement normal. - Configuration plus ancienne : blocage et
indication qu'une mise à jour de la configuration est nécessaire. -
Configuration plus récente : blocage et indication qu'une version plus
récente de l'application est nécessaire.

L'application ne modifie jamais automatiquement les fichiers JSON.

------------------------------------------------------------------------

## 4. Interface et parcours utilisateur

### 4.1. Présentation

-   Interface moderne, minimaliste et professionnelle.
-   Couleurs SGDF utilisées de manière discrète.
-   Mode clair uniquement en V1.
-   Français uniquement en V1.
-   Interface responsive.
-   Aide contextuelle accessible au survol sur ordinateur et au toucher
    sur mobile, également utilisable au clavier.

### 4.2. Formulaire multiétapes

Le formulaire est organisé en étapes avec une barre de progression
informative et non cliquable.

L'utilisateur avance et revient avec les boutons « Retour » et «
Continuer ». Les validations sont réalisées à chaque étape.

Les champs obligatoires sont marqués par `*`. Les erreurs sont affichées
sous le champ concerné avec un message précis en français.

Parcours : 1. Groupe, demandeur et date de création. 2. Dépenses. 3.
Avance éventuelle. 4. Coordonnées bancaires. 5. Récapitulatif, choix du
RG et du trésorier, déclaration et signature. 6. Génération et
téléchargement du PDF.

Un bouton « Abandonner la note de frais » est accessible pendant la
saisie. Il demande confirmation avant d'effacer les données.

### 4.3. Demandeur

Le demandeur renseigne : - Prénom. - Nom. - Fonction.

Prénom et nom sont deux champs distincts dans le formulaire. Le PDF les
concatène dans un champ unique « Demandeur » sous la forme « Prénom Nom
».

La fonction est choisie dans `fonctions.json`. Une option « Autre »
ouvre un champ libre obligatoire. La valeur libre ne modifie pas le
fichier JSON.

La liste des fonctions et ses intitulés sont entièrement configurables.

### 4.4. Groupe

Le demandeur sélectionne son groupe dans la liste.

Le nom court est affiché dans la liste. Le nom officiel est consultable
au survol ou au toucher. Si plusieurs groupes ont le même nom court, la
commune est ajoutée afin de les distinguer.

Le choix du groupe détermine les coordonnées du groupe, les responsables
et les trésoriers utilisés dans le PDF.

### 4.5. Date de création

La date de création de la note est automatiquement renseignée avec la
date du jour. Elle n'est pas modifiable.

Aucune date de modification ni aucun historique de modifications ne sont
affichés dans le PDF.

------------------------------------------------------------------------

## 5. Dépenses

### 5.1. Principe général

Chaque dépense doit avoir été personnellement avancée par le demandeur
et être imputable à une activité ou à une fonction scoute.

Les dépenses payées directement par le groupe sont exclues de cette
application et suivent un autre traitement.

Une note peut regrouper plusieurs activités et plusieurs mois.

Les frais abandonnés ne peuvent pas être mélangés à des frais
remboursables dans cette application. Ils nécessitent un autre
formulaire.

### 5.2. Ajout des dépenses

Les dépenses sont ajoutées une par une. Chaque ligne doit être validée
avant de pouvoir ajouter la suivante.

Chaque dépense comporte : - Date. - Description libre. - Nature de
dépense. - Montant ou kilométrage selon la nature. - Type de
justificatif.

La date ne peut pas être dans le futur. Aucune ancienneté maximale n'est
imposée par l'application.

### 5.3. Description

-   Texte libre.
-   Minimum 10 caractères.
-   Maximum 150 caractères.

Pour la nature « Autre », un champ de précision supplémentaire est
obligatoire : - Minimum 2 caractères. - Maximum 20 caractères. - Utilisé
uniquement pour la note en cours. - Non enregistré dans le fichier JSON.

### 5.4. Catégories initiales

Les catégories initiales prévues sont :

  ------------------------------------------------------------------------
  Identifiant indicatif    Intitulé                Saisie
  ------------------------ ----------------------- -----------------------
  `vehicule_personnel`     Véhicule personnel      Kilomètres

  `transports_commun`      Transports en commun    Montant
                           (train, avion, bus/car) 

  `peages`                 Péages                  Montant

  `stationnement`          Stationnement           Montant

  `repas_individuel`       Repas individuel        Montant

  `repas_collectif`        Repas collectif         Montant

  `hebergement`            Hébergement (hôtel,     Montant
                           camping, location...)   

  `materiel_fournitures`   Matériel et fournitures Montant

  `activites`              Activités               Montant

  `frais_administratifs`   Frais administratifs    Montant

  `communication`          Communication           Montant

  `autre`                  Autre                   Montant
  ------------------------------------------------------------------------

Ces catégories sont des valeurs initiales de configuration et non une
liste figée dans le code.

Précisions : - Les repas individuels et collectifs sont deux catégories
distinctes. - Aucun nombre de participants n'est demandé pour un repas
collectif. - La catégorie Communication couvre les frais ponctuels ou
récurrents engagés personnellement dans le cadre d'une fonction scoute.
La description doit préciser la période et l'usage. - Les frais
exceptionnels de formation peuvent être déclarés dans « Autre » ; aucune
catégorie « Formation initiale » n'est prévue. - La catégorie « Autre »
nécessite la précision complémentaire décrite ci-dessus.

### 5.5. Montants

Pour les dépenses saisies en montant : - Montant strictement supérieur à
zéro. - Maximum deux décimales. - Point ou virgule accepté. - Saisie et
copier/coller acceptés. - Affichage au format français, par exemple
`12,50 €`.

Le montant déclaré correspond exactement au montant du justificatif.
Aucun remboursement partiel ou calcul au prorata n'est prévu.

### 5.6. Véhicule personnel

Pour cette nature uniquement, les champs suivants sont obligatoires : -
Lieu de départ. - Lieu d'arrivée. - Type de trajet : « Aller simple » ou
« Aller-retour ». - Kilométrage total réellement parcouru.

Le kilométrage : - Peut comporter une décimale au maximum. - Accepte le
point ou la virgule. - Correspond au trajet réellement parcouru,
aller-retour compris le cas échéant. - N'est jamais multiplié
automatiquement par deux.

Le tarif kilométrique actuel confirmé par le territoire est de **0,363
€/km**. Il est stocké dans `parametres.json` et peut être modifié sans
changement du code, notamment lors d'une évolution annuelle.

Le tarif appliqué est affiché dans le PDF.

Le montant est calculé automatiquement à partir du kilométrage et du
tarif configuré.

Les lieux, le type de trajet, les kilomètres, le tarif et le montant
calculé figurent dans le récapitulatif et dans le PDF. Les champs
propres au véhicule sont masqués pour les autres catégories.

### 5.7. Justificatifs

Chaque dépense doit être accompagnée d'un justificatif papier.

Deux types sont proposés : - Justificatif classique. - Déclaration sur
l'honneur en cas de perte du justificatif original.

L'application ne génère pas la déclaration sur l'honneur en V1. Le
demandeur doit fournir une déclaration papier.

Le membre reporte le numéro de pièce définitif sur chaque justificatif
papier.

Les numéros de pièces : - Ne sont ni demandés ni affichés pendant la
saisie. - Sont attribués automatiquement après le tri chronologique. -
Sont affichés uniquement dans le récapitulatif final et dans le PDF. -
Utilisent le format `01`, `02`, `03`, etc.

Le nombre de justificatifs à fournir est rappelé de manière visible dans
le récapitulatif et dans le PDF.

Mention à afficher dans le PDF :

> Justificatifs : veuillez reporter sur chaque pièce le numéro
> correspondant à la dépense dans le tableau et joindre l'ensemble des
> justificatifs papier à la présente note de frais.

L'application ne comporte pas de case de confirmation supplémentaire
concernant les justificatifs : la validation finale de la note vaut
confirmation de la saisie.

Une déclaration sur l'honneur en cas de perte ne garantit pas à elle
seule l'acceptation du remboursement ; celle-ci reste soumise aux règles
de l'association et au contrôle du trésorier.

### 5.8. Tri, modification et suppression

Les dépenses sont triées par date croissante, de la plus ancienne à la
plus récente.

Pour plusieurs dépenses du même jour, l'ordre initial de saisie est
conservé.

Jusqu'à la validation finale, une dépense peut être modifiée ou
supprimée. Toute modification entraîne un nouveau tri et une
renumérotation des pièces.

La suppression demande une confirmation.

------------------------------------------------------------------------

## 6. Avance

Une note peut comporter une avance unique, facultative.

L'avance est indépendante des dépenses individuelles et peut notamment
avoir été versée avant une activité, sans que le détail des dépenses
soit connu.

Si une avance est renseignée, les champs suivants sont obligatoires : -
Date. - Montant. - Mode : virement, espèces ou chèque.

Règles : - Montant strictement supérieur à zéro. - Maximum deux
décimales. - Point ou virgule accepté. - Date non future. - Aucune
ancienneté maximale imposée.

Le montant total des dépenses est comparé à l'avance.

**Solde à rembourser = total des dépenses -- avance.**

Si l'avance est supérieure au total des dépenses, la génération du PDF
est bloquée. Aucun solde négatif n'est accepté.

Le solde n'est affiché qu'au récapitulatif final, pas pendant la saisie
des dépenses.

Le récapitulatif présente : - Total des dépenses. - Avance éventuelle,
avec date et mode. - Solde à rembourser.

------------------------------------------------------------------------

## 7. Coordonnées bancaires

Trois champs sont obligatoires : - Nom du titulaire du compte. - IBAN. -
BIC.

Le titulaire du compte peut être différent du demandeur.

### 7.1. IBAN

-   Un seul champ de saisie, sans seconde saisie de confirmation.
-   Saisie et copier/coller acceptés.
-   Espaces acceptés ou absents.
-   Normalisation avant validation.
-   Vérification du format, de la longueur et de la clé de contrôle MOD
    97.
-   Affichage dans le PDF par groupes de quatre caractères.

### 7.2. BIC

-   Champ obligatoire.
-   Format de 8 ou 11 caractères.
-   Validation du format.

Aucune donnée bancaire n'est transmise à un serveur ou enregistrée dans
le dépôt Git.

------------------------------------------------------------------------

## 8. Choix des responsables et validation

### 8.1. Responsable de groupe

La sélection d'un RG ou assistant RG est obligatoire avant la génération
du PDF.

Le choix par défaut suit les règles décrites dans la section
Configuration. Le demandeur peut sélectionner un autre responsable parmi
les personnes proposées.

Le PDF affiche les informations disponibles du responsable choisi : -
Nom. - Prénom. - Fonction. - Adresse e-mail.

Le nom et l'adresse e-mail ne constituent pas une approbation. Le visa
manuscrit reste distinct.

Le PDF comporte systématiquement un cadre de visa, avec le libellé :

> Bon pour accord -- Visa du Responsable de Groupe

Le cadre doit être suffisamment grand pour permettre une signature
manuscrite après impression. Une date est à compléter manuellement.

### 8.2. Trésorier

La sélection du trésorier est facultative.

Si plusieurs trésoriers sont configurés, le demandeur peut en choisir
un. Le trésorier désigné comme signataire principal est proposé par
défaut.

Si un trésorier est choisi, le PDF affiche : - Nom. - Prénom. -
Fonction. - Adresse e-mail. - Date de remboursement à compléter.

Si aucun trésorier n'est choisi, les champs correspondants restent
vierges afin de permettre une saisie manuelle.

Aucun espace de signature du trésorier n'est prévu.

Aucun statut de traitement (en attente, validée, remboursée, etc.) ni
case de suivi n'est ajouté au PDF.

------------------------------------------------------------------------

## 9. Déclaration et signature du demandeur

### 9.1. Déclaration

La déclaration suivante est obligatoire et doit être acceptée avant la
validation finale :

> Je certifie sur l'honneur l'exactitude des informations figurant dans
> la présente note de frais et atteste que les dépenses déclarées ont
> été personnellement engagées dans le cadre des activités du groupe.

### 9.2. Signature

La signature est dessinée à l'écran à l'aide d'un Canvas HTML, avec
souris ou doigt.

Fonctions : - Dessiner la signature. - Effacer et recommencer. -
Empêcher la validation finale si aucune signature n'a été apposée.

La date de signature est automatiquement renseignée avec la date du jour
de validation.

La signature est intégrée au PDF sous forme d'image.

La signature recueillie dans l'application ne doit pas être présentée
comme une signature électronique qualifiée au sens du règlement eIDAS.

------------------------------------------------------------------------

## 10. Récapitulatif et génération du PDF

### 10.1. Dernier récapitulatif

Avant la génération, l'application affiche un récapitulatif complet et
définitif : - Demandeur et groupe. - Toutes les dépenses, leur nature,
leur date, leur description et leur montant. - Informations de trajet
pour les dépenses de véhicule. - Numéros de pièces attribués. - Nombre
de justificatifs à fournir. - Total des dépenses. - Avance éventuelle. -
Solde à rembourser. - Coordonnées bancaires. - RG et trésorier
sélectionnés. - Déclaration et signature.

Un avertissement indique explicitement :

> La génération du PDF finalise la note de frais. Aucune modification ne
> sera ensuite possible dans l'application.

Le bouton de validation finale est intitulé « Générer la note de frais
».

### 10.2. Calculs et arrondis

Les calculs conservent leur précision complète pendant les opérations
intermédiaires.

Pour garantir la cohérence du PDF : 1. Chaque dépense est arrondie au
centime pour son affichage et son inscription dans le PDF. 2. Le total
est calculé en additionnant les montants individuels ainsi arrondis. 3.
Le solde est calculé en soustrayant l'avance du total ainsi obtenu.

Exemple : `12,5 km × 0,363 € = 4,5375 €`, soit `4,54 €` pour la dépense.

Le total affiché correspond donc toujours à la somme des montants
affichés sur les lignes du PDF.

### 10.3. Contenu du PDF

Le PDF est au format **A4 portrait**, avec une présentation moderne,
épurée et professionnelle, utilisant discrètement l'identité visuelle
SGDF.

Il comporte les sections suivantes :

1.  **En-tête**
    -   Logo national SGDF.
    -   Logo du territoire.
    -   Nom du territoire.
    -   Nom officiel du groupe.
    -   Adresse postale complète du groupe.
    -   Titre « NOTE DE FRAIS ».
2.  **Demandeur**
    -   Prénom et nom concaténés.
    -   Fonction.
    -   Groupe.
    -   Territoire.
    -   Date de création.
3.  **Dépenses**
    -   Numéro de pièce.
    -   Date.
    -   Description.
    -   Nature.
    -   Montant.
    -   Type de justificatif.
    -   Pour un véhicule : départ, arrivée, type de trajet, kilomètres,
        tarif appliqué et montant calculé.
4.  **Récapitulatif financier**
    -   Total des dépenses.
    -   Avance éventuelle, date et mode.
    -   Solde à rembourser.
5.  **Coordonnées bancaires**
    -   Titulaire.
    -   IBAN.
    -   BIC.
6.  **Déclaration du demandeur**
    -   Texte de déclaration.
    -   Date de signature.
    -   Signature dessinée.
7.  **Visa du RG**
    -   Identité et fonction du RG choisi.
    -   Adresse e-mail si disponible.
    -   Cadre vide pour signature manuscrite.
    -   Date à compléter manuellement.
8.  **Partie trésorier**
    -   Nom.
    -   Prénom.
    -   Fonction.
    -   Adresse e-mail.
    -   Date de remboursement à compléter.
    -   Champs vierges si aucun trésorier n'a été sélectionné.

Le PDF contient également la mention suivante :

> Le remboursement sera effectué par virement bancaire sur le compte
> dont les coordonnées sont indiquées ci-dessus.

Le nombre de justificatifs à fournir est indiqué clairement.

### 10.4. Pagination

Le PDF tient sur une page lorsque cela reste lisible et raisonnable. Il
peut comporter plusieurs pages si nécessaire, sans limite arbitraire.

En cas de pagination : - L'en-tête des pages suivantes est simplifié. -
Le tableau des dépenses se poursuit sans rupture de numérotation. - La
pagination est automatique. - Le récapitulatif financier et les blocs de
déclaration/visa sont regroupés à la fin. - Les descriptions longues
peuvent s'étendre sur plusieurs lignes.

### 10.5. Nom du fichier

Le nom suit le format :

`Note_de_frais_Nom_Prenom_Groupe_Date.pdf`

Les caractères spéciaux sont normalisés, les espaces remplacés par des
`_` et la date exprimée au format ISO `YYYY-MM-DD`.

### 10.6. Aperçu et téléchargement

Après génération, le PDF est présenté dans un aperçu intégré à
l'application.

L'utilisateur dispose d'un bouton « Télécharger le PDF ».

Le téléchargement utilise le mécanisme standard du navigateur : -
L'application déclenche le téléchargement. - Le navigateur et l'appareil
appliquent leurs propres préférences de téléchargement. - L'application
ne choisit pas le dossier de destination. - L'application ne cherche pas
à détecter la fin effective du téléchargement.

Le PDF généré est conservé temporairement en mémoire jusqu'au
déclenchement du téléchargement.

La note est considérée comme finalisée dès la génération réussie du PDF.
Aucune modification ou régénération n'est ensuite possible dans
l'application.

### 10.7. Écran de confirmation

Après génération réussie, un écran de confirmation indique : - Que le
PDF a bien été généré. - Le nom du fichier. - Le bouton « Télécharger le
PDF ». - Un rappel de joindre les justificatifs papier numérotés.

Après le déclenchement du téléchargement, les données temporaires de la
note sont effacées et l'utilisateur peut démarrer une nouvelle note.

Aucun bouton d'impression directe n'est proposé. L'utilisateur peut
imprimer le PDF téléchargé avec les outils de son appareil.

------------------------------------------------------------------------

## 11. Confidentialité et stockage temporaire

### 11.1. Principes

Aucune donnée personnelle ou bancaire saisie dans une note ne doit : -
Être transmise à un serveur applicatif. - Être envoyée à un service
tiers. - Être enregistrée dans le dépôt Git. - Être collectée à des fins
statistiques ou publicitaires.

Aucun outil publicitaire, statistique ou analytique n'est intégré à la
V1.

### 11.2. Sauvegarde temporaire

L'application utilise `sessionStorage` pour sauvegarder temporairement
la saisie au fil du parcours et permettre sa restauration après une
actualisation accidentelle.

Peuvent notamment être concernés : - Informations du demandeur. -
Dépenses et avance. - Coordonnées bancaires. - Choix des responsables. -
Déclaration et signature.

`sessionStorage` : - Reste local au navigateur. - N'est pas chiffré par
l'application. - Est accessible au JavaScript exécuté sur la page. -
Permet une restauration après actualisation. - Ne constitue pas une
sauvegarde durable. - Est normalement supprimé à la fermeture de
l'onglet.

La V1 ne propose aucune fonction « enregistrer pour plus tard ».

### 11.3. Avertissement de sortie

Pendant une saisie, l'application utilise le mécanisme standard du
navigateur pour avertir l'utilisateur avant une fermeture ou une
navigation hors page lorsque le navigateur le permet.

Le texte de cet avertissement dépend du navigateur et ne peut pas être
entièrement personnalisé.

### 11.4. Abandon

Un bouton « Abandonner la note de frais » est disponible pendant la
saisie.

Après confirmation : - Toutes les données de la note sont effacées. - La
signature temporaire est effacée. - Les données bancaires temporaires
sont effacées. - La sauvegarde `sessionStorage` est supprimée. -
L'application revient à l'écran initial.

### 11.5. Finalisation

Après génération et déclenchement du téléchargement : - Les données de
saisie sont effacées. - La sauvegarde temporaire est supprimée. - Le PDF
généré reste disponible pour le téléchargement déclenché. -
L'utilisateur peut commencer une nouvelle note.

------------------------------------------------------------------------

## 12. Mises à jour et maintenance

### 12.1. Gestion par Git

Toute la gestion de la configuration et de son historique est réalisée
dans Git : - Modification des fichiers JSON et des ressources dans le
dépôt. - Enregistrement des changements par commits. - Utilisation de
branches et de merge requests pour proposer et valider les
modifications. - Possibilité de revenir à une version antérieure grâce à
l'historique Git.

L'application ne comporte aucun outil d'administration ou d'édition de
configuration.

### 12.2. Deux catégories de mises à jour

1.  **Mise à jour de configuration** : modification des fichiers JSON,
    logos et paramètres, sans changement du code.
2.  **Mise à jour de l'application** : modification du HTML, CSS,
    JavaScript ou des dépendances, publiée sur la branche principale
    selon le processus Git retenu.

### 12.3. Versions

Les versions de l'application et du modèle PDF sont indépendantes et
configurables dans `parametres.json`.

La rubrique « À propos » affiche : - Version de l'application. - Version
du modèle PDF. - Date de dernière mise à jour de l'application.

La date de dernière mise à jour est renseignée automatiquement lors de
la publication.

### 12.4. Cache et vérification des mises à jour

Un mécanisme de versionnement des ressources doit éviter qu'un
navigateur conserve des fichiers obsolètes après une publication.

Au démarrage, l'application vérifie si une nouvelle version est
disponible au moyen d'une ressource distante indiquant la dernière
version publiée.

Une mise à jour ne doit jamais interrompre une saisie en cours : - Si
aucune note n'est en cours, la nouvelle version peut être chargée
automatiquement. - Si une note est en cours, la mise à jour est
différée. - Après abandon de la note, la mise à jour peut être
appliquée. - Après génération du PDF, la mise à jour attend le
déclenchement du téléchargement. - Le rechargement est automatique
lorsqu'il peut être réalisé sans risque pour les données ou le PDF.

L'implémentation doit rester compatible avec l'hébergement statique
GitHub Pages et ne doit pas dépendre d'un backend.

------------------------------------------------------------------------

## 13. Gestion des erreurs

### 13.1. Erreurs de saisie

Les erreurs utilisateur sont affichées dans le formulaire, à proximité
du champ concerné.

Exemples : - Champ obligatoire manquant. - Montant invalide. - IBAN
incorrect. - Date future. - Signature absente. - Avance supérieure au
total des dépenses.

Les messages sont précis et rédigés en français.

### 13.2. Erreurs techniques

Les erreurs techniques comprennent notamment : - Fichier JSON
inaccessible ou invalide. - Configuration incompatible. - Erreur
JavaScript. - Échec de génération du PDF.

Elles donnent lieu à un message général compréhensible et, lorsque cela
est pertinent, à une possibilité de réessayer.

Un bouton « Copier les détails techniques » permet à l'utilisateur de
copier les informations utiles au diagnostic pour les joindre
volontairement à un signalement.

Aucun détail technique sensible ne doit être exposé directement dans le
message destiné à l'utilisateur.

### 13.3. Journalisation

Aucune journalisation distante n'est mise en place : - Aucune erreur
n'est envoyée automatiquement à GitHub. - Aucun service tiers ne reçoit
les erreurs. - Les détails techniques sont conservés localement et
temporairement. - Leur transmission ne peut intervenir qu'à l'initiative
de l'utilisateur, par exemple lorsqu'il les copie pour un signalement.

------------------------------------------------------------------------

## 14. Support et rubrique « À propos »

### 14.1. Signalement d'un problème

Un lien « Signaler un problème » est disponible dans le pied de page et
dans la rubrique « À propos ».

Deux moyens sont proposés :

1.  **GitHub Issues** : pour les utilisateurs possédant un compte GitHub
    ou souhaitant en créer un. Les tickets sont publics.
2.  **Courriel (`mailto:`)** : ouvre le logiciel de messagerie de
    l'utilisateur, sans exiger de compte GitHub. L'objet et le
    destinataire sont préremplis.

Des modèles GitHub Issues sont prévus : - **Bug** : description, étapes
pour reproduire, résultat attendu et résultat obtenu. - **Amélioration**
: fonctionnalité souhaitée, besoin auquel elle répond et intérêt.

L'adresse e-mail de contact de l'éditeur est distincte des adresses des
responsables de groupe et du trésorier. Elle sera renseignée dans
`parametres.json`.

### 14.2. Rubrique « À propos »

La rubrique concerne exclusivement l'éditeur et le fonctionnement
technique de l'application. Elle présente : - Nom et objectif de
l'application. - Version de l'application. - Version du modèle PDF. -
Date de dernière mise à jour. - Territoire. - Coordonnées de contact de
l'éditeur. - Lien vers le dépôt GitHub. - Lien vers les signalements. -
Licence.

Elle ne doit pas être confondue avec les coordonnées du trésorier ou des
responsables du groupe.

Mention à afficher :

> Pour toute question relative à une note de frais, à son remboursement
> ou à son traitement, veuillez contacter les responsables de votre
> groupe. Les coordonnées de l'éditeur concernent uniquement le
> fonctionnement technique de l'application.

Mention d'indépendance :

> Cette application est un outil indépendant, développé à l'initiative
> de bénévoles. Elle n'est ni éditée ni maintenue officiellement par
> l'association nationale des Scouts et Guides de France.

------------------------------------------------------------------------

## 15. Licence et réutilisation

Le code source est distribué sous licence **MIT**.

Les utilisateurs peuvent : - Forker le dépôt. - Modifier le code. -
Réutiliser l'application. - Redistribuer leur version. - Utiliser le
code y compris dans un contexte commercial.

La notice de copyright et le texte de la licence MIT doivent être
conservés.

La licence MIT portant sur le code ne confère aucun droit particulier
sur les logos SGDF ou les logos territoriaux. Leur utilisation doit
respecter les droits et règles applicables.

------------------------------------------------------------------------

## 16. README et documentation du dépôt

Le dépôt comporte un `README.md` expliquant : - L'objectif de
l'application. - Ses principales fonctionnalités. - Les prérequis et le
fonctionnement. - Le déploiement d'un fork sur GitHub Pages. - La
configuration des groupes. - La configuration des catégories. - La
configuration des fonctions. - La configuration des paramètres et des
logos. - Les dépendances embarquées et leur gestion. - Le fonctionnement
de la génération PDF. - Les moyens de signaler un problème. - La licence
et les limites relatives aux logos.

Le présent cahier des charges doit être ajouté au dépôt Git et
consultable depuis celui-ci, par exemple sous le nom
`CAHIER_DES_CHARGES.md` à la racine ou dans un dossier `docs/`.

------------------------------------------------------------------------

## 17. Règles fonctionnelles récapitulatives

  Sujet                                     Règle retenue
  ----------------------------------------- -----------------------------------------
  Accès                                     Public, sans compte ni authentification
  Hébergement                               GitHub Pages
  Backend                                   Aucun
  Base de données                           Aucune
  Données de configuration                  Fichiers JSON dans Git
  Données de note                           Navigateur uniquement
  Sauvegarde temporaire                     `sessionStorage`
  Mode hors ligne                           Non
  Langue                                    Français
  Thème                                     Clair uniquement
  Appareils                                 Ordinateur, tablette, smartphone
  PDF                                       A4 portrait
  Téléchargement                            Mécanisme standard du navigateur
  Impression directe depuis l'application   Non
  Envoi automatique par e-mail              Non
  Justificatifs                             Papier, numérotés par l'utilisateur
  Dépôt numérique des justificatifs         Hors V1
  Signature demandeur                       Dessinée à l'écran et intégrée au PDF
  Visa RG                                   Cadre manuscrit dans le PDF
  Choix trésorier                           Facultatif
  Frais abandonnés                          Hors application
  Statistiques                              Aucune en V1
  Analytics / publicité                     Aucun
  Gestion configuration                     Git, commits et merge requests
  Licence du code                           MIT

------------------------------------------------------------------------

## 18. Éléments à renseigner avant la publication

Les éléments suivants sont des données de configuration ou de contenu à
fournir par l'éditeur ; ils ne remettent pas en cause les règles
fonctionnelles validées :

-   Nom exact du territoire.
-   Logo du territoire et fichier du logo national SGDF autorisé à
    l'usage.
-   Données réelles du groupe : nom officiel, adresse et commune.
-   Noms, prénoms, fonctions et adresses e-mail des RG, assistants RG et
    trésoriers.
-   Désignation du trésorier signataire principal.
-   Liste initiale des fonctions dans `fonctions.json`.
-   Tarif kilométrique actuel : `0,363`.
-   Adresse e-mail dédiée au contact technique de l'éditeur.
-   URL du dépôt GitHub et URL des Issues.
-   Numéros initiaux de version de l'application, du modèle PDF et du
    schéma de configuration.

------------------------------------------------------------------------

## 19. Critères d'acceptation de la V1

La V1 pourra être considérée comme conforme lorsque les points suivants
seront vérifiés :

1.  L'application est accessible publiquement depuis GitHub Pages sans
    authentification.
2.  Elle fonctionne sur les navigateurs récents ciblés et sur
    ordinateur, tablette et smartphone.
3.  Les groupes, catégories, fonctions et paramètres sont chargés depuis
    les JSON.
4.  L'ajout, la suppression, le renommage et la réorganisation des
    catégories et fonctions ne nécessitent aucune modification du
    JavaScript.
5.  Les erreurs de configuration sont détectées et signalées.
6.  Le parcours de saisie respecte les règles de validation et de
    navigation définies.
7.  Les dépenses sont triées et numérotées correctement.
8.  Les montants, kilomètres, avances et soldes sont calculés
    conformément aux règles d'arrondi.
9.  Les coordonnées bancaires sont validées localement.
10. La déclaration et la signature du demandeur sont obligatoires.
11. Le choix du RG est obligatoire et celui du trésorier facultatif.
12. Le PDF contient toutes les informations et zones de visa prévues.
13. Le PDF est prévisualisable puis téléchargeable avec le mécanisme
    standard du navigateur.
14. Les données temporaires sont restaurées après actualisation et
    supprimées après abandon ou finalisation.
15. Aucune donnée personnelle ou bancaire n'est transmise à un service
    tiers.
16. Aucune statistique, publicité ou mesure d'audience n'est intégrée.
17. Les erreurs techniques ne sont pas journalisées à distance.
18. Les mises à jour ne peuvent pas interrompre une saisie en cours ni
    compromettre le téléchargement du PDF.
19. La rubrique « À propos », les liens de signalement et les mentions
    d'indépendance sont présents.
20. Le dépôt comporte le README, le présent cahier des charges, la
    licence et toutes les ressources nécessaires au fonctionnement.

------------------------------------------------------------------------

**Fin du cahier des charges --- V1.1**
