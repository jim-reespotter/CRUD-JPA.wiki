## Welcome to the CRUD-JPA wiki!

The aim of this project is to demonstrate a simple CRUD webapp built with Spring-boot JPA and Angular, along witha  bunch of diffs for how to add individual features.

Key points:
- no authentication - for demo puposes it would just complicate things
- each  object type/DB table/? will have a list view and a details view
- some means of referencing from one type/details to another type/details
- type lists to be searchable/sortable

Stuff:
- [initial setup](init)
- [Springboot initial setup](springboot/init)
- [Angular setup](angular/init)

With this in place, 2 ways to run:
For a real deployment:
-  ```gradle bootRun``` - will run backend (APIs from /api)
- frontend is a static deployment from /
- Connect to http://localhost:8080

Debug mode:
- run backend via VSCode - backend/src/main/java/BackendApplication.java(debug)
- run frontend from /frontend: ng serve
  - there's a proxy config to forward /api to localhost:8080/api
  - connect to http://localhost:4200

## Modifications:
- [Gradle stuff - subprojects and Angular](gradle/gradle)
- [Springboot Data backend](springboot/data)
- [Simple Angular REST client](angular/restClient)
- [Angular - paging (with no caching, REST backend](paging)