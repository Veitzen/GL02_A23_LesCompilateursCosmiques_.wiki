
# Introduction

Cette page est destinée aux utilisateurs qui seront amenés à utiliser le programme. Dans cette page, nous allons décrire l'organisation du programme et les éléments essentiels de son utilisation.

# Utilisation cible

Le but de ce programme est de proposer un service de gestion des salles de classes au sein d'un lieu d'enseignement type Université. Il propose les fonctionnalités suivantes :  
  
1 - Recherche de classe associée à un cours  
2 - Recherche de la capacité d'une salle  
3 - Recherche de la disponibilité d'une salle  
4 - Recherche de salle libre pour un créneau   /!\ (non fonctionnelle) /!\  
5 - Export de l'emploi du temps  
6 - Visualisation des taux des salles  
7 - Générer le classement des salles par capacité d'accueil   


# Données à fournir au programme

Il y a un dataset à fournir au programme : sur les cours qui sont dispensés au sein de l'établissement.

## Cours dispensés

Il suffit de fournir au programme les informations sur les cours dans un fichier **.txt** nommé "Data1", ou "Data2" etc ... Il doit être placé dans le dossier **Data**  en respectant la syntaxe suivante :  
+CM10  
1,C1,P=24,H=ME 8:00-10:00,F1,S=C002//  
1,D1,P=24,H=L 8:00-10:00,F1,S=B201//  
1,T1,P=12,H=MA 10:00-13:00,F1,S=B007//  
...  

avec :  
+**NOM_MATIERE**  
1,C1,P=**NOMBRE_ETUDIANTS**,H=**JOUR** **HEURE_DEBUT**-**HEURE_FIN**,F1,S=**NOM_SALLE**//  
1,D1,P=**NOMBRE_ETUDIANTS**,H=**JOUR** **HEURE_DEBUT**-**HEURE_FIN**,F1,S=**NOM_SALLE**//  
1,T1,P=**NOMBRE_ETUDIANTS**,H=**JOUR** **HEURE_DEBUT**-**HEURE_FIN**,F1,S=**NOM_SALLE**//  

sachant que pour JOUR : L, MA, ME, J, V, S, D        _représentent les jours de la semaine_  
et que les heures sont écrites sous le format : HH:MM

ex :  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/0f6afb1f-dc88-4d65-a93a-75d9277e93da)


# Utilisation et fonctionnalités

Au lancement, le programme affiche les fonctionnalités qu'il propose via un **menu principal** :  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/41982a72-2b1d-4462-80fb-91bb0e0ee901)

Pour communiquer avec le programme, il suffit d'entrer les informations demandées via la console.

Nous allons maintenant voir une à une le fonctionnement de chacune des fonctionnalités.

## 1- Recherche de classe associée à un cours

### Informations

Cette fonctionnalité permet de :  
- connaître toutes les salles où un cours se produit dans la semaine et également  
- connaître les salles associées à un cours

### Utilisation

1- Le programme va simplement afficher toutes les salles où un cours se produit au moins 1 fois dans la semaine :  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/4a7151ea-4f17-4518-b976-36d69151c3d7)

2- Il demande ensuite à l'utilisateur le nom du cours dont il souhaite connaître les salles associées :  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/11bd18da-3bbe-4a7a-b991-c386a24c0a7b)

3- Il redemande à l'utilisateur s'il souhaite continuer à se renseigner sur des cours :  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/c1611222-3a3d-4e15-bf96-ea31bf0ab36e)

Si oui -> étape 2, Si non -> on revient au menu principal

## 2 - Recherche de capacité d'une salle

### Informations

Cette fonctionnalité permet de :  
- connaître la capacité d'une salle donnée

### Utilisation

1- Le programme demande le nom de la salle dont on souhaite connaître la capacité.  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/7f1d3815-94eb-46ec-a364-087d58187043)

2- Il affiche la capacité de la salle demandée et demande à l'utilisateur s'il souhaite à nouveau chercher la capacité d'une salle.  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/c76a5007-e3ac-4e51-bdad-e4ed86f8b85d)

Si oui -> étape 1, Si non -> on revient au menu principal  

## 3 - Recherche de la disponibilité d'une salle

### Informations

Cette fonctionnalité permet de :  
- connaître à quels horaires une salle est-elle disponible

### Utilisation

1- Le programme demande le nom de la salle dont on souhaite connaître la disponibilité.  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/a9f1370e-516e-4b01-b88b-68f2369417a8)

2- Il affiche les disponibilités de la salle demandée. Ces disponibilités sont affichées par intervalles de 30 minutes entre 8h00 et 21h00.  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/ef778c00-34bf-42e9-9aa3-3886926c0cdd)

3- Le programme demande si l'on souhaite retourner au menu principal ou si l'on souhaite le fermer.
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/77ad35db-1801-4fec-94f5-c78c81175854)

Si oui -> on revient au menu principal, Si non -> on ferme le programme  

## 4 - Recherche de salle libre pour un créneau ** /!\ (non fonctionnelle) /!\ **  

### Informations

Cette fonctionnalité permet de :  
- connaître quelles sont les salles disponibles pour un créneau donné

### Utilisation

** /!\ (non fonctionnelle) /!\ **  

## 5 - Export de l'emploi du temps  

### Informations

Cette fonctionnalité permet de :  
- choisir des enseignements suivis et d'exporter un emploi du temps au format iCalendar associé à ces enseignements

### Utilisation

1- Le programme affiche tous les cours disponibles et demande à l'utilisateur de choisir un cours suivi.
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/75c88282-478d-457b-a095-be9c3471d847)

2- Le programme demande à quel cours de la semaine l'utilisateur participe-t-il.  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/5d2c5848-93fb-43d9-a8ac-b6ff454fd8f8)

3- Le programme demande à l'utilisateur s'il souhaite continuer à entrer des cours auxquels il participe.  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/4c51d703-481d-4d81-80f9-267dcd77eaeb)

4- Le programme demande la date de début et de fin du calendrier respectant la syntaxe (yyyy-mm-dd).  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/d3a540d9-e9ef-44ab-a712-dc0af129f356)  
Le fichier iCalendar est crée dans le même dossier que le Main.js, sous le nom de "write.ics".

5- Le programme demande si l'utilisateur souhaite créer un autre calendrier.  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/3d4a285a-3977-45f6-b286-ed1d273d5beb)

Si oui -> étape 1, Si non -> on revient au menu principal  

## 6 - Visualisation des taux des salles

### Informations

Cette fonctionnalité permet de :  
- visualiser le taux d'utilisation des salles via un affichage en console et la création d'un fichier .xlsx

### Utilisation

1- Affichage du taux d'occupation de toutes les salles existantes et création d'un fichier **.xlsx** nommé **"TauxOccupationSalles"** contenant ces données. Il est crée dans le même dossier que le Main.js.  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/39e0ef94-fcb3-4d93-9b79-39a807ce728d)

3- Le programme demande si l'on souhaite retourner au menu principal ou si l'on souhaite le fermer.
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/0769e3ae-58a7-4dae-b684-06d14f15c15e)

Si oui -> on revient au menu principal, Si non -> on ferme le programme 


### Fichier Taux d'occupation des salles : TauxOccupationSalles.xlsx

Il est crée dans le même dossier que le **Main** et respecte la syntaxe suivante :  
  
Salle  |  Taux Occupation  
B103   |  58.67%  
P101   |  48.00%  
P104   |  52.00%  
B102   |  2.67%  
...  

avec :  
Salle           |  Taux Occupation  
**NOM_SALLE**   |  **TAUX_OCCUPATION**  
**NOM_SALLE**   |  **TAUX_OCCUPATION**  
**NOM_SALLE**   |  **TAUX_OCCUPATION**  
**NOM_SALLE**   |  **TAUX_OCCUPATION**  

sachant que TAUX_OCCUPATION est seulement être écrit avec un % à la fin et n'est pas mis au format pourcentage dans excel :
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/77218bee-2569-4d13-93c0-9e4d73251021)


ex :  
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/13180d98-bb4a-4fa5-a138-806450d05b44)  

## 7 - Générer le classement des salles par capacité d'accueil

### Informations

Cette fonctionnalité permet de :  
- générer un classement de toutes les salles par capacité d'accueil par ordre croissant

### Utilisation

1- Affichage du classement des salles par capacité d'accueil par ordre croissant.
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/8221dd2d-a7ea-4d4a-904a-780ee3262d07)
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/f0746a53-389d-4f2f-a0f5-907fa468b692)

2- Le programme demande si l'on souhaite retourner au menu principal ou si l'on souhaite le fermer.
![image](https://github.com/Veitzen/GL02_A23_LesCompilateursCosmiques_/assets/147445740/0769e3ae-58a7-4dae-b684-06d14f15c15e)

Si oui -> on revient au menu principal, Si non -> on ferme le programme 