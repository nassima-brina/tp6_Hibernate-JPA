# TP 6 : Simuler un conflit de réservation concurrent et démontrer l'optimistic locking avec @Version
##  Description :
#### Ce tp démontre l’implémentation du verrouillage optimiste (Optimistic Locking) avec l’annotation @Version en utilisant JPA et Hibernate.
## L’objectifs :
#### - Comprendre le mécanisme du verrouillage optimiste
#### - Simuler un conflit de réservation concurrent
#### - Gérer l’exception OptimisticLockException
#### - Implémenter une stratégie de retry automatique
####  Ce tp simule un système de réservation de salles où deux utilisateurs tentent de modifier la même réservation en même temps.
## Technologies utilisées :
#### - JDK 8 ou supérieur installé
#### - Maven installé
#### - Un IDE (IntelliJ )
#### - Connaissances de base sur JPA/HibernateJDK 8 ou supérieur installé
## Structure du projet :

<img width="867" height="841" alt="image" src="https://github.com/user-attachments/assets/ca626798-84b1-403e-9f39-7669c81e1189" />

## Fonctionnement:
### Fonctionnement de l’Optimistic Locking :
#### Dans l’entité Reservation, un champ version est ajouté : (@Version private Long version;)
#### Comportement :
#### - Lors de la création → version = 0
#### - À chaque update → version++
#### - Si deux transactions modifient la même ligne : La première passe et La deuxième déclenche une OptimisticLockException.
### Simulation du conflit concurrent :
#### La classe : ConcurrentReservationSimulator Crée : Deux threads ; Les deux récupèrent la même réservation ,Les deux tentent de la modifier mais Un des threads échoue avec :OptimisticLockException
### Gestion des conflits avec Retry :
#### Une classe spécifique : OptimisticLockingRetryHandler Permet de :
#### - Réessayer l’opération jusqu’à 3 fois
#### - un backoff progressif
#### - Réussir la mise à jour après conflit
## Console – Simulation sans retry :

![WhatsApp Image 2026-03-04 at 13 02 29](https://github.com/user-attachments/assets/f9ed4db2-b48a-40eb-87aa-bd2261b7e0ed)

![WhatsApp Image 2026-03-04 at 13 03 02](https://github.com/user-attachments/assets/fc8b0c06-4ac4-4416-b787-fc54da9d644c)

![WhatsApp Image 2026-03-04 at 13 03 26](https://github.com/user-attachments/assets/066d9e9f-91f1-465e-8a8e-dc59aec9cfad)

![WhatsApp Image 2026-03-04 at 13 04 00](https://github.com/user-attachments/assets/37c0901c-97bb-4049-929b-216ef24223c5)

![WhatsApp Image 2026-03-04 at 13 04 29](https://github.com/user-attachments/assets/c7d4ece6-bffa-4312-ad7a-ccc6889aca4b)

![WhatsApp Image 2026-03-04 at 13 04 58](https://github.com/user-attachments/assets/ed8a0bf8-1267-410a-85ba-990cb958af20)

![WhatsApp Image 2026-03-04 at 13 05 28](https://github.com/user-attachments/assets/b3d3bcd9-25aa-4eae-b8d3-ef39b84f8ed1)

![WhatsApp Image 2026-03-04 at 13 05 50](https://github.com/user-attachments/assets/a1c07413-b6fd-4a0f-b630-2d9e032212f5)

![WhatsApp Image 2026-03-04 at 13 06 24](https://github.com/user-attachments/assets/d84d3f67-c0fe-4723-93c9-f6c8350ccc95)

![WhatsApp Image 2026-03-04 at 13 06 45](https://github.com/user-attachments/assets/829436f9-a2e8-4562-abb2-ea9491186330)

![WhatsApp Image 2026-03-04 at 13 07 25](https://github.com/user-attachments/assets/35ee8b1a-68a1-4012-ad77-c32b6ccd368f)

![WhatsApp Image 2026-03-04 at 13 07 56](https://github.com/user-attachments/assets/15a28aff-093c-4bce-9d36-91fac5599166)

![WhatsApp Image 2026-03-04 at 13 08 17](https://github.com/user-attachments/assets/3e3fb866-7703-4355-ae6d-b74755e707eb)

## Console – Simulation avec retry :

![WhatsApp Image 2026-03-04 at 13 34 12](https://github.com/user-attachments/assets/68d83b83-92f3-4e15-92b1-1847ea472be0)

![WhatsApp Image 2026-03-04 at 13 34 44](https://github.com/user-attachments/assets/e910eec9-8347-485a-a7a3-3cf60cadfc56)

![WhatsApp Image 2026-03-04 at 13 35 13](https://github.com/user-attachments/assets/ecef07fe-d084-49cf-b073-5ff2d4470357)

![WhatsApp Image 2026-03-04 at 13 35 53](https://github.com/user-attachments/assets/eef0dad4-cf21-4808-893d-f6edd7bdd2f8)

![WhatsApp Image 2026-03-04 at 13 36 19](https://github.com/user-attachments/assets/f2e68fb7-1cd8-40de-ae4a-dd3594ec0087)

![WhatsApp Image 2026-03-04 at 13 36 45](https://github.com/user-attachments/assets/0663c09c-61a7-4b56-ac7d-f42cd6d05092)

![WhatsApp Image 2026-03-04 at 13 37 19](https://github.com/user-attachments/assets/b15d1fc2-133d-4e31-9d6a-6e01b7a46c6e)

![WhatsApp Image 2026-03-04 at 13 37 53](https://github.com/user-attachments/assets/c4575c29-0f05-45aa-907e-9f4f7d2fd191)

![WhatsApp Image 2026-03-04 at 13 38 22](https://github.com/user-attachments/assets/f9840be0-360d-4e73-ae4e-e7cae277f6ad)

![WhatsApp Image 2026-03-04 at 13 39 03](https://github.com/user-attachments/assets/94198372-32a0-404d-88ed-d32121b0b520)

![WhatsApp Image 2026-03-04 at 13 39 43](https://github.com/user-attachments/assets/654fa8d8-9d9b-43bb-8828-41ba4494f052)

![WhatsApp Image 2026-03-04 at 13 40 17](https://github.com/user-attachments/assets/a1ca629e-f3c7-46e0-9999-408dbb4244f5)

![WhatsApp Image 2026-03-04 at 13 40 46](https://github.com/user-attachments/assets/fdbe9955-2eb8-4bea-9fe2-a32d437e5c88)

![WhatsApp Image 2026-03-04 at 13 41 10](https://github.com/user-attachments/assets/eea54a32-83f1-40cb-b706-a8ef9b25e7a5)

![WhatsApp Image 2026-03-04 at 13 41 40](https://github.com/user-attachments/assets/7fdba929-cb47-48e0-bc83-91be1b32eeda)

![WhatsApp Image 2026-03-04 at 13 42 36](https://github.com/user-attachments/assets/e692de63-8a7e-4aeb-84d5-10a69f965d55)

![WhatsApp Image 2026-03-04 at 13 43 04](https://github.com/user-attachments/assets/da127661-1c9a-4866-8b20-1ca8ea158cee)

![WhatsApp Image 2026-03-04 at 13 43 34](https://github.com/user-attachments/assets/819b3e2c-935f-49cc-8be4-877f03e39844)

![WhatsApp Image 2026-03-04 at 13 44 14](https://github.com/user-attachments/assets/3f93119e-bfde-4fed-9d43-5cea386697e4)

![WhatsApp Image 2026-03-04 at 13 44 47](https://github.com/user-attachments/assets/53f0c314-ac02-4f6a-887e-29af3a419fb9)

![WhatsApp Image 2026-03-04 at 13 45 20](https://github.com/user-attachments/assets/6dd8be7d-7553-4451-acdb-534cfea8eaa2)

![WhatsApp Image 2026-03-04 at 13 46 19](https://github.com/user-attachments/assets/9ed79f88-fcf6-4739-8226-8e1a8c1f924d)

## Conclusion :
#### Ce TP démontre l’importance du verrouillage optimiste dans les applications de réservation et systèmes distribués.Il permet :
#### -  D’éviter les conflits silencieux
#### -  D’améliorer la performance
#### -  De gérer la concurrence proprement
#### -  D’implémenter une stratégie robuste de gestion des conflits






