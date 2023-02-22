# Projet de développement web - ArcAled

![](https://i.imgur.com/82Byzmz.png)

## 1. Informations générales

| Titre        | ArcAled|
| ------------- |:-------------:|
| Version      | 1.0 |
| Superviseurs      | Grunenwald David David.Grunenwald@he-arc.ch<br>Wohlfahrt Alexander Alexander.Wohlfahrt@he-arc.ch |
| Étudiants |  Rui Marco Loureiro Rui.Loureiro@he-arc.ch<br>Sebastien Chappuis Sebastien.Chappuis1@he-arc.ch<br>Lucas Perrin Lucas.Perrin1@he-arc.ch |
| Date de début | 22.02.2023 |
| Date de remise (intermédiaire)| 08.03.2023 |
| Date de remise | 03.05.2023 |


## 2. Contexte

ArcAled est un projet réalisé en groupe de trois, à la HE-Arc durant les leçons de développement web en 3ème année de formation. Ce projet est composé de 2 parties : une partie backend en Django et une partie frontend en Vue.js. 

Le but est de faire un site qui permet aux étudiants de la HE-Arc de pouvoir accèder aux anciens CPs.

Pour qu'un utilisateur puisse accèder au site, il doit faire une demande d'accès. Cette demande est envoyée à l'administrateur du site qui peut alors accepter ou refuser la demande. Elle est composée de :

* Carte étudiante
* Adresse e-mail
* Il ne doit y avoir, en aucun cas, un prof ayant accès au site ! ⚠️

Une fois connecté, l'utilisateur peut consulter les anciens CP, les trier et les filtrer. Il peut également ajouter de nouveaux CPs en restant anonyme.

## 3. Contraintes

* 1 Projet Django + Django REST Framework et 1 projet Vue.js ;
* 1 page affichant des données de la BDD (autre que user) ;
* 1 page d'enregistrement de données dans la BDD (autre que user) ;
* Respect des conventions et bonnes pratiques ;
* Respect du pattern MVT ;
* Application déployée ;
* 3 tables (minimum) ;
* 1 relation n-n (minimum) ;
* UI/UX avec Vue.js et optionnellement Quasar ou autre.


## 4. Objectifs

### 4.1 Must have

* Authentification ;
* Gestion des rôles ;
* Routes protégées ;
* Gestion manuelle des demandes d'accès ;
* Base de données avec au moins 3 tables et 1 relation n-n ;
* Déploiement de l'application ;
* Ajouter des CPs anonymement et les télécharger.

### 4.2 Nice to have

* Gestion automatique des demandes d'accès (avec LDAP) ;
* Utilisation de Quasar ;
* Ajouter d'un système de ratio (ex: quand il télécharge un CP, il perd 1 point, quand il en ajoute un, il en gagne 2, s'il en a 0, il ne peut plus en télécharger) ;
* Vérification que le CP n'existe pas déjà lors de l'ajout.


## 5. Résultats attendus

Un site web qui permet aux étudiants de la HE-Arc de pouvoir accèder aux anciens CPs, fonctionnel et déployé.
