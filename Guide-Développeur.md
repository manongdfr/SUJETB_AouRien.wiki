# Arborescence

Ce répositoire est composé de plusiueurs dossiers, dont:

**- ListeExamens**: 
Ce dossier contient tous les fichiers GIFT crées à l'aide du programme, ainsi qu'un autre fichier, ListToQ.txt avec l'ensemble des questions contenues dans le dossier SujetB_data.

**- ListeGraphs**: 
Ce dossier contient tous les graphs crées à l'aide du programme, en format HTML en utilisant la librairie vega-lite.

**- ListeVCARD**: 
Ce dossier contient tous les fichiers VCARD crées à l'aide du programme.

**- SPEC_GL02**: 
Ce dossier contient tout le nécessaire pour que le programme fonctionne:

![image](https://github.com/manongdfr/SUJETB_AouRien/assets/117841149/2ae4affa-f59e-4622-913d-dba9eaa6a2cb)

`main.js` est le fichier à executer avec node pour initier le programme.
Ce programme utilise jasmine pour les tests de qualité.

**- SujetB_data**: 
Ce dossier contient la banque d'examens, contenant tous les documents à parser.

# Structure
`main.js` est le fichier principal à executer.

Il fonctionne grâce à l'utilisation d'un switch/case, dans la fonction traiterOption().
Cette fonction déclenche une fonction contenue dans un autre fichier du programme, selon sa spécification.

Par exemple, entrer "2" fait déclencher select_question(), situé dans le fichier select_question.js. Ceci est fait grâce à un export à la fin de ce fichier, qui est importé dans le fichier `main.js`: 
`module.exports = select_questions;`


# Fonctions
### `traiterOption(ChoixOption)`:
Entrées:  
* ChoixOption (int)

Sortie: Pas de sortie.

Fonction d'usage: Déclencher la fonction choisie par l'utilisateur dans le CLI.

### `recherche(keyword, tag, tab)`:
Entrées:
* `keyword` (string): Le mot-clé à rechercher dans le texte des questions.
* `tag` (string): Le tag à rechercher dans la liste des tags des questions.
* `tab` (array, facultatif): Tableau d'objets représentant les questions. Par défaut, il est extrait d'un fichier JSON à l'aide de la fonction `json_to_tab` du module 'utilis'.

Sorties:
* (array|string): Un tableau d'objets représentant les questions correspondant aux critères de recherche spécifiés. Si aucun résultat n'est trouvé, la fonction renvoie une chaîne indiquant qu'aucun résultat n'a été trouvé.

Fonction d'usage: 
Effectue une recherche dans le tableau de questions en fonction des critères spécifiés (mot-clé et/ou tag), renvoyant les questions correspondantes sous la forme d'un tableau d'objets. Si aucun résultat n'est trouvé, renvoie un message d'erreur.

**Exemple:**
```javascript
const resultatsRecherche = recherche("JavaScript", "programmation", tableauDeQuestions);
console.table(resultatsRecherche);
```

Note: Assurez-vous que le module 'utilis' est correctement importé et que le chemin vers le fichier JSON est spécifié correctement dans la constante `cheminVersFichierJSON`.


### `select_questions()`:
Entrées: Aucune.

Sortie: Aucune.

Fonction d'usage: Cette fonction guide l'utilisateur à travers le processus de sélection de questions. Elle permet à l'utilisateur de rechercher des questions en spécifiant un tag et/ou une chaîne de caractères, affiche les résultats de la recherche, puis permet à l'utilisateur de sélectionner des questions en spécifiant les index des questions à choisir. Les questions sélectionnées sont stockées dans un tableau. Une fois la sélection terminée, l'utilisateur a la possibilité de créer un examen avec les questions sélectionnées ou de passer un examen.

### `demanderUneReponse(question)`:
Entrées:
* question (string) - La question posée à l'utilisateur.

Sortie: Promise résolue avec la réponse de l'utilisateur.

Fonction d'usage: Cette fonction utilise l'interface de lecture (readline) pour poser une question à l'utilisateur de manière asynchrone. Elle renvoie une Promise qui est résolue avec la réponse de l'utilisateur lorsque celui-ci fournit une réponse.

### `examen(tableauDeDonnees)`:
Entrées:
* tableauDeDonnees (Array) - Un tableau d'objets contenant des données relatives aux questions (tag, questionText, reponses).

Sortie: String - Une chaîne de caractères représentant les questions du tableau formatées pour le format GIFT.

Fonction d'usage: Cette fonction prend un tableau de données sur les questions, le formate selon les spécifications du format GIFT (General Import Format Technology), et retourne la chaîne résultante.

### `pass_exam(tableau)`:
Entrées:
* tableau (Array) - Un tableau d'objets contenant des données relatives aux questions (tag, questionText, reponses).

Sortie: Aucune.

Fonction d'usage: Cette fonction permet à l'utilisateur de passer un examen avec les questions fournies dans le tableau. Les questions sont présentées dans un ordre aléatoire, et l'utilisateur est invité à répondre à chaque question. Le nombre de bonnes et de mauvaises réponses est suivi et affiché à la fin de l'examen.

### `GenerateurVCARD(Prenom, Nom, NumTel, Email, Addresse, DateNaissance, Langue, Genre, nomFichier, cheminRepertoire)`:

Entrées:
* `Prenom` (string): Prénom de la personne. (Par défaut: "PrenomInconnu")
* `Nom` (string): Nom de la personne. (Par défaut: "NomInconnu")
* `NumTel` (string): Numéro de téléphone de la personne.
* `Email` (string): Adresse e-mail de la personne.
* `Addresse` (string): Adresse de la personne.
* `DateNaissance` (string): Date de naissance de la personne.
* `Langue` (string): Langue préférée de la personne.
* `Genre` (string): Genre de la personne.
* `nomFichier` (string): Nom du fichier dans lequel la VCARD sera sauvegardée.
* `cheminRepertoire` (string): Chemin du répertoire où le fichier VCARD sera sauvegardé.

Sortie:
* `ContenuVCard` (string): Contenu de la VCARD générée.

Fonction d'usage:
Génère une VCARD avec les informations fournies et la sauvegarde dans un fichier, si spécifié. Retourne le contenu de la VCARD générée.

**Exemple:**
```javascript
GenerateurVCARD("Bernard", "Tapie", "123456789", "bernard.tapie@email.com", "123 Main St", "1990-01-01", "fr", "male", "bernardtapie.vcf", "/path/to/directory");
```

Dans cet exemple, une VCARD serait générée avec les informations fournies et sauvegardée dans un fichier nommé "bernardtapie.vcf" dans le répertoire spécifié.



