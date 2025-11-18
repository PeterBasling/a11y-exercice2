# Corrigé réparation HTML/CSS 

### 1 : Structure de la page

#### x Structure HTML5
x La page ne doit pas contenir les balises html5 navigation main navigation footer

- header 
- nav principale + le lien d'accès rapide
- main 
- footer
- role search

#### x Navigation interne

x ajouter un lien d'accès rapide au contenu au moins

### 2 : Contenu

#### x Réparez les éléments du contenu

On doit trouver : 

* x 3 erreurs dans les titres ;
- "Problématiques du stockage"
- "La pérennité du stockage"
- h1 de la modale
 

* x 3 erreurs de structure de listes ;
- la main nav
- la liste ailleurs sur le web
- les liens des RS

* une erreur sur une image de déco ;
- x `img/header-hard-drive.jpg` : image de déco mal identifiée par de alt ni aucun autre marqueur
- x le svg du menu n'a pas de aria-hidden

* une erreur sur des liens vides ;
- x lien home dans le menu de navigation
- x lien des réseaux sociaux modale

* une erreur sur des liens non explicites.
- x dans "voir ailleurs sur le web", présence d'aria-label="voir d'autres articles sur le web"  sur les trois liens. 

* une erreur sur un tableau de données ;
- x un role présentation et pas de th + scope


#### x Information par la forme

* une information par la forme uniquement
- x langue active

### 3 : Présentation en 320px de large

* faire une mise en page qui n'est pas responsive et qui empêche la bon redimensionnement en 320px.

diminuer la note /5 ? faire exo sur 3 ?

### 4 : Formulaire

Créer un formulaire avec des erreurs : 

- x tous les champs de la page (grand formulaire + formulaire de recherche)

* x absence d'indication de champs obligatoires
- pas de * sur nom et adresse email et pas de passage de texte avant le formulaire 

* x un champ qui attend un format qui n'est pas spécifié 
- email

* x des messages d'erreurs non reliés aux champs (nom et email)

* le message d'erreur email qui ne contient pas d'exemple réel 

* x un bouton avec un intitulé non pertinent, le bouton d'envoi "répondre à l'enquête" (aria-label qui ne reprend pas le nom visible)

* x absence des propriétés autocomplete
- absente sur nom / prénom / email

* x absence au moins d'un regroupement de champs (fieldset)
- aucun regroupement sur les checkboxs

- x message de succès : reprise de focus sur le message de succès

### 5 : JavaScript et ARIA

#### x Mise à jour dynamique de contenu

x le bouton "voir le ombre de répondants actuels" : ajout d'un aria-live polite sur le container qui se met à jour

#### x Disclosure

Créer un composant afficher/masquer : modifier la propriété data-visible par aria-expanded et les valeurs open/close par true/false
+ ajouter fonction pour supprimer aria-hidden=true à l'ouverture (ou supprimer aria-hidden true dans le html)

#### x Fenêtre modale

Créer une fenêtre modale

- x Ajouter un aria-hidden=true sur la modale et ne pas le retirer au chargement
- x Casser l'implé HTML : pas de role dialog ni aria-modal ni aria-labelledby/aria-label
- x reprise de focus sur le bouton d'ouverture this.focusAfterClosed.focus(); dans la fonction de fermeture (ligne 216)
