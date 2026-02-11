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

  ![WhatsApp Image 2026-02-11 at 17 26 08](https://github.com/user-attachments/assets/63b0e006-fc04-4ab4-969c-e437d161fef9)

  
  MySQL:

  ![WhatsApp Image 2026-02-11 at 17 26 43](https://github.com/user-attachments/assets/7692da83-3bb4-4f6a-9aa7-7d76308964ec)

  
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

![WhatsApp Image 2026-02-11 at 12 49 26](https://github.com/user-attachments/assets/5cbd9179-b47f-4f94-885c-7ac678021ee2)

-TestEmploye:

![WhatsApp Image 2026-02-11 at 12 50 29](https://github.com/user-attachments/assets/29a72bf7-4b1f-404c-9d99-0ad36db5ea3b)

 MySQL:

<img width="845" height="186" alt="Capture d’écran 2026-02-11 180448" src="https://github.com/user-attachments/assets/45ee68d5-0192-4746-a41d-ea6d8a101afe" />

<img width="807" height="183" alt="Capture d’écran 2026-02-11 180521" src="https://github.com/user-attachments/assets/40be1b86-33f1-4fbc-8366-bcca739f03a1" />


*Technologies utilisées
- Java 11+
- MySQL
- JDBC
- Git & GitHub



