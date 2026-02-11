JDBC Labs – Java & MySQL

-Ce repository contient deux labs réalisés en Java utilisant JDBC pour la connexion à une base de données MySQL.

 Lab 1 : Suivi des Scripts des Développeurs
 
* Objectifs:
- Connexion à MySQL via JDBC
- Création et manipulation d’une table SQL
- Utilisation de Statement et PreparedStatement
- Exécution de requêtes SQL avec GROUP BY, SUM, MAX, ORDER BY

* Résultats:
- Création de la table `DevData`
- Insertion des données
- Affichage des statistiques en console

* Screenshots – Lab 1:
  
  structure du projet:

  <img width="450" height="291" alt="Capture d’écran 2026-02-11 150552" src="https://github.com/user-attachments/assets/d9ed6abc-b462-46d1-84c7-86bb34ab838e" />

  Console:

![WhatsApp Image 2026-02-11 at 20 40 55](https://github.com/user-attachments/assets/e9beff6f-e756-4e1c-83e4-1f1036a95e6f)


  
  MySQL:

![WhatsApp Image 2026-02-11 at 20 55 34](https://github.com/user-attachments/assets/009db3c9-5cbb-472a-a282-ff801624a2ce)


  
 Lab 2 : Gestion des Employés et Machines (DAO)
 
 * Objectifs:
- Architecture en couches (DAO / Service / App)
- Connexion JDBC Singleton thread-safe
- Relations objet (Employe ↔ Machine)
- DAO générique CRUD
- PreparedStatement + try-with-resources

  *Résultat:
- Gestion des employés
- Gestion des machines liées aux employés
- Tests via classes `main()`

*Screenshots – Lab 2:

 structure du projet:

 <img width="397" height="607" alt="8" src="https://github.com/user-attachments/assets/054213d8-b91d-4842-9b14-698eb1b6ebd8" />

 Console:
-TestMachine:

![WhatsApp Image 2026-02-11 at 21 09 23](https://github.com/user-attachments/assets/3a1337ed-12ca-445b-8b0e-f7cedebfd480)



-TestEmploye:

![WhatsApp Image 2026-02-11 at 21 09 57](https://github.com/user-attachments/assets/31bef385-3f16-4f79-8cb1-4c6cedca062d)



 MySQL:

<img width="845" height="186" alt="Capture d’écran 2026-02-11 180448" src="https://github.com/user-attachments/assets/45ee68d5-0192-4746-a41d-ea6d8a101afe" />

<img width="807" height="183" alt="Capture d’écran 2026-02-11 180521" src="https://github.com/user-attachments/assets/40be1b86-33f1-4fbc-8366-bcca739f03a1" />


*Technologies utilisées
- Java 11+
- MySQL
- JDBC
- Git & GitHub



