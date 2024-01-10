# Guide pour les développeurs

## Introduction
Cette page est destinée aux développeurs qui auront à maintenir le code ou à ceux qui reprendront ce projet.
Dans cette page, nous allons décrire l'organisation du programme, des éléments importants du code et de la manipulation des données utilisées par le programme.

# Fichiers

Le logiciel se repose sur l'importation des classes définies dans les différents fichiers `.js` qui portent leurs noms dans un unique fichier `.js` qui est le `main.js`.

Les différents fichiers utilisés dans le `main` sont :
* `cours.js` 
* `creneau.js` 
* `ecole.js` 
* `gestionFichier.js` 
* `heure.js` 
* `horaire.js` 
* `iCalendar.js` 
* `salle.js` 

Pour ce qui s'agit des données, elle sont stockées dans le dossier `Data`.

# Libraries utilisées
Les libraries utilisées dans le logiciel sont :
* `fs`
* `exceljs`
* les modules intégrés à `node.js` comme `readline`, `console`, etc...

# Données/classes utilisées

Pour représenter les **données** utilisées par le logiciel comme une salle de classe ou un créneau d'enseignement, nous avons définies des **classes**. 
La bonne maîtrise de ces objets permet de mieux comprendre le code.

Nous allons lister toutes les classes utilisées par le logiciel.
	
## Heure
La classe ```Heure``` est définie par :

### Attributs :
* **_heure_**  : qui représente l'heure d'une heure en string.
* **_minute_**  : qui représente les minutes d'une heure en string.
* **_dictionnaireStringToInt_** : un dictionnaire qui définit :
	*  La clé ``` "00"``` qui définit la propriété **_minute_** du dictionnaire comme le nombre  ``` 0```.
	*  La clé ``` "30"``` qui définit la propriété **_minute_** du dictionnaire comme le nombre ``` 0.5```.
**Exemple concret** : ```dictionnaireStringToInt["00"].minute = 0```

### Méthodes :
*  **_constructor(heure, minute)_** :
	* Arguments :
		* **_heure_** : l'heure que l'on veut attribuer à l'objet de type Heure.
		* **_minute_** : les minutes que l'on veut attribuer à l'objet de type Heure.
* **_getAll()_** :
	* Retour : Un string de la forme ``` "{heure}:{minute}"``` de l'objet.
* **_conversionStringToInt()_** :
	* Retour : Un nombre (float) avec heure en tant qu'unité et les minutes en dixièmes de la partie décimale.
	**Exemple concret** : 14h30 vaut ``` "14.5"``` avec cette fonction.

## Horaire
La classe ```Horaire``` nécessite la classe  ```Heure```.

Elle est définie par :

### Attributs :
* **_jour_**  : qui représente un jour de la semaine en string.
* **_dateDebut_** : qui représente l'heure de début de l'horaire.
* **_dateFin_** : qui représente l'heure de fin de l'horaire.

### Méthodes :
*  **_constructor(jour, heureDeb, heureFin)_** :
	* Arguments :
		* **_jour_** : le jour que l'on veut attribuer à l'objet de type Horaire.
		* **_heureDeb_** : un tableau qui contient l'heure puis les minutes de l'heure que l'on veut attribuer à l'heure de début.
		*  **_heureFin_** : un tableau qui contient l'heure puis les minutes de l'heure que l'on veut attribuer à l'heure de fin.
* **_toString()_** :
	* Description de la méthode : 
	Elle retourne dans la console :
		* L'heure de début de l'horaire.
		* L'heure de fin.
		* Et le message ```"FINDELHORAIRE"```.

## Créneau
La classe ```Creneau``` utilise la classe  ```Horaire```.
La classe ```Creneau``` est définie par :

### Attributs :
* **_type_**  : le type de créneau.
* **_salle_**  : le nom de la salle du créneau.
* **_horaire_** : l'horaire du créneau sous la forme d'un ```Horaire```.
* **_nombreEleve_** : le nombre d'élève pour le créneau donné en entier.

### Méthodes :
*  **_constructor(type, salle, horaire, nombreEleve)_** :
	* Arguments :
		* **_type_** : l'heure que l'on veut attribuer à l'objet de type Heure.
		* **_salle_** : les minutes que l'on veut attribuer à l'objet de type Heure.
		* **_horaire_** : les minutes que l'on veut attribuer à l'objet de type Heure.
		* **_nombreEleve_** : les minutes que l'on veut attribuer à l'objet de type Heure.
* **_getSalle()_** :
	* Getter de l'attribut **_salle_**.
	* Retour : L'attribut **_salle_** de l'objet.
* **_toString()_** :
	* Description de la méthode : 
	Affiche dans la console un string contenant les informations concernant le créneau. 
	
## Salle
La classe ```Salle``` utilise la classe  ```Creneau```.
La classe ```Salle``` est définie par :

### Attributs :
* **_nom_**  : le nom de la salle.
* **_creneauxOccupations_**  : liste des créneaux qui utilise la salle.

### Méthodes :
*  **_constructor(nom)_** :
	* Arguments :
		* **_nom_** : le nom de la salle.
* **_ajouterCreneau(creneau)_** :
	 * Arguments :
		 * **_creneau_** : le créneau à attribuer à la salle.
	* Description de la méthode : 
	Elle ajoute le créneau donné à l'attribut **_creneauxOccupations_**.
* **_afficherLaSalle()_** :
	* Description de la méthode : 
	Affiche dans la console un string contenant les informations concernant la salle.
	
## Cours
La classe ```Cours``` utilise la classe  ```Creneau```.
La classe ```Cours``` est définie par :

### Attributs :
* **_nom_**  : le nom du cours.
* **_creneau_**  : liste de créneau(x) associés au cours.

### Méthodes :
*  **_constructor(nom)_** :
	* Arguments :
		* **_nom_** : le nom du cours.
* **_ajouterCreneau(creneau)_** :
	 * Arguments :
		 * **_creneau_** : le créneau à attribuer à la salle.
	* Description de la méthode: 
	Elle ajoute le créneau donné à l'attribut **_creneau_**.
*	**_getCreneaux()_** :
	*	Getter de l'attribut **_creneau_**.
	*	Retour : L’attribut **_creneau_** de l’objet.
* **_afficherCour()_** :
	* Description de la méthode: 
	Affiche dans la console un string de la forme ```J'ai cours```.
* **_toString()_** :
	* Description de la méthode : 
	Affiche dans la console un string de la forme ```Le cours {nom} a {nombre de creneau} creneau``` et les informations de chaque créneau.

## Ecole
La classe ```Ecole``` utilise la classe  ```Creneau```, ```Cours``` et ```Salle``` .
La classe ```Ecole``` est définie par :

### Attributs :
* **_listeCours_**  : La liste des cours proposés par l'école.
* **_listeSalle_**  : La liste des salles utilisés par l'école.

### Méthodes :
*  **_constructor()_** :
	* Description de la méthode : elle initialise les attributs **_listeCours_** et **_listeSalle_** en liste vide.
* **_getCours()_** :
	*	Getter de l'attribut **_listeCours_**.
	*	Retour : L’attribut **_listeCours_** de l’objet.
* **_addCours(cours)_** :
	 * Arguments :
		 * **_cours_** : le cours à ajouter à l'école.
	* Description de la méthode: 
	Elle ajoute le créneau donné à l'attribut **_cours_**.
* **_getSalle()_** :
	*	Getter de l'attribut **_listeSalle_**.
	*	Retour : L’attribut **_listeSalle_** de l’objet.
* **_addSalle(salle)_** :
	 * Arguments :
		 * **_salle_** : la salle à ajouter à l'école.
	* Description de la méthode : 
 Elle ajoute le créneau donné à l'attribut **_salle_**.
* **isLaSalleEstCreeAPartirDunNom(salleNom)_** :
	* Arguments :
		* **_salleNom_** : le nom de la salle.
	* Retour :
	Elle retourne le booléen ```true``` si le nom de la salle est contenue dans l'attribut **_listeSalle_**. 
	Sinon elle retourne le booléen ```false```.
* **_afficherEcole()_** :
	* Description de la méthode : 
	Affiche dans la console les information sur l'intégralité des cours de l'école. (nombre de cours, leurs noms, leurs créneaux, etc...)

##   iCalendar

La classe `iCalendar` gère la création d'un fichier iCalendar (.ics) à partir d'une liste de cours, permettant ainsi de générer un calendrier électronique.

### Attributs :

-   **_listeCours_**: Liste des cours disponibles.
-   **_rl_**: Interface de ligne de commande pour interagir avec l'utilisateur.
- **_dictionnaireJours_** : Dictionnaire associant des abréviations de jours à leurs noms complets.
 - **_dictionnaireChiffreToJour_** : Dictionnaire associant des chiffres de 0 à 6 aux jours de la semaine.

### Méthodes :

* **_constructor(listeCours, rl)_** :
	 * Arguments :
		  * **_listeCours_**: Liste des cours disponibles.
		  * **_rl_**: Interface de ligne de commande.
*  **_execution()_** :
	- Description de la méthode :
		   Méthode principale pour l'exécution du programme.  Elle guide l'utilisateur pour sélectionner les cours et génère le fichier iCalendar.

* **_recupererNomsCours()_** :
	* Retour : La liste des noms des cours dans **_listeCours_**.

* **_questionUtilisateurNomCours(nomsCours)_** :
	*   Arguments:
	    *  **_nomsCours_**: Liste des noms de cours.
	* Description de la méthode:
    Demande à l'utilisateur de choisir un cours parmi la liste.

* **_recupererCours(nomCours)_** :
   * Arguments :
	    *   **_nomCours_**: Nom du cours choisi par l'utilisateur.
-   Description de la méthode :
    Récupère les informations d'un cours à partir de son nom.

* **_recupererInfoCours(cours)_** :
	* Arguments :
	  * **_cours_** :  Cours pour lequel récupérer des informations.
	* Description de la méthode :
    Récupère les informations détaillées d'un cours, y compris les créneaux disponibles.

* **_creerICalendar(allCours)_** :

	* Arguments :
	    *   **_allCours_**: Liste des cours sélectionnés par l'utilisateur.
	 * Description de la méthode :
    Crée le fichier iCalendar en générant des événements pour chaque cours sur une période définie.

* **_modifierDate(date)_** :

	* Arguments :
	    *   **_date_** : Objet Date.
	 * Description de la méthode :
    Modifie la date pour obtenir un format yyyymmdd.
    
* **_recupererHeure(heures)_** :

	* Arguments :
	    *   **_heures_** : Objet représentant les heures d'un cours.
	 * Description de la méthode :
    Formate les heures pour obtenir une chaîne HHMM.
    
* **_questionAsync(prompt)_** :

	* Arguments :
	    *   **_prompt_** : Message de la question.
	 * Description de la méthode :
     Fonction asynchrone pour poser des questions à l'utilisateur via l'interface de ligne de commande.

### Utilisation :

1.  Créer une instance de la classe `iCalendar` en lui passant la liste des cours et l'interface de ligne de commande.
2.  Appeler la méthode `execution()` pour générer le fichier iCalendar.

##   GestionFichier

La classe `GestionFichier` est responsable de la lecture et du traitement d'un fichier texte contenant des informations sur les cours, les créneaux, et les salles pour la création d'une instance de la classe `Ecole`.

### Attributs :

-   **_content_**: Contenu du fichier texte lu.

### Méthodes :

#### `constructor(path: string)`

-   **Arguments**:
    -   **_path_**: Chemin d'accès du fichier texte à lire.
-   **Description**:
    -   Initialise l'objet `GestionFichier` en lisant le contenu du fichier spécifié.

*  **_lireUnAutreFichier(path: string, ecole: Ecole)_** :

	*   Arguments:
	    *   **_path_**: Chemin d'accès du nouveau fichier texte à lire.
	    -   **_ecole_**: Instance de la classe `Ecole` pour laquelle ajouter les informations du fichier.
	-   Description de la méthode :
     Lit le contenu d'un nouveau fichier et ajoute les cours et les salles à l'instance d'école fournie.

* **_creationEcoleParLectureFichier()_** :

	-   Description de la méthode :
	    -   Crée une instance de la classe `Ecole` en utilisant les informations contenues dans le fichier.
	-   Retour :
	    Une instance de la classe `Ecole` avec les cours, les créneaux, et les salles du fichier.

* **_ajoutCoursEtSalle(ecole: Ecole)_** :

	-   Arguments:
	    -   **_ecole_**: Instance de la classe `Ecole` à laquelle ajouter les cours et les salles.
	-   Description:
      Analyse le contenu du fichier pour ajouter les cours et les salles à l'instance de l'école.

### Utilisation :

1.  Créer une instance de la classe `GestionFichier` en lui passant le chemin d'accès du fichier texte.
2.  Appeler les méthodes nécessaires pour obtenir une instance de la classe `Ecole` avec les informations du fichier.

# Fonctionnement du logiciel

Le logiciel fonctionne en lançant le fichier `main.js` avec Node.

Dans ce fichier, nous créons une classe **_Main_** qui va contenir toutes les méthodes qui permet de manipuler les données fournies, de les traiter et de communiquer via la console avec l'utilisateur.
Le logiciel va tout d'abord importer les données et créer les données utilisables puis lance le dialogue entre l'utilisateur et lui-même via la console.

Voici la liste des méthodes :
* `afficherMenu()` qui lance le logiciel en affichant les choix que l'utilisateur peut faire avec le logiciel.
* `importationDonneeEtCreationObjets()` qui importe et traite les données dans les fichier `.cru` dans le dossier `Data`.

**Les méthodes fonctionnelles du logiciel** :

* `menuClasseAssocieCours()` qui affiche les salles associé à un cours.
* `menuCapaciteSalle()` qui affiche la capacité d'une salle.
* `menuDisponibiliteDuneSalle()` qui affiche la disponibilité d'une salle.
* `menuSalleLibrePourUnCreaneau()` qui indique si oui ou non la salle est libre pour un créneau donné.
* `menuExportEmploiDuTemps()` qui exporte un fichier `.ics` utilisable par d'autres applications de calendrier.
* `menuVisualisationTauxOccupationSalles()` qui affiche le taux d'occupation des salles de l'école.
* `menuClassementSalleParCapaciteDoccupation()` qui affiche par ordre décroissant la capacité des salles de l'école.

# Piste d'évolutions
Voici quelques pistes d'évolution du logiciel :
 
* Création d'un mode admin et d'un mode étudiant/enseignant
* L'ajout, la modification et la suppression d'un créneau d'enseignement
* Réécriture des informations dans la console (créneaux notamment)
* Ajout d'une fonctionnalité avertissant d'un chevauchement de créneaux de matières 
