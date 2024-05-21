## Gradle setup

### 1 - initial parent project
The plan is to have subprojects for backend and frontend

```
gradle init
## Options:
## - option 2 - application
## - option 3 - java
## - option 2 - split functionality over subprojects
## - option 1 - groovy DSL
## option no, old behaviour
## project name == CRUD-JPA
## source pkg = crud.jpa
```

So now we want subprojects - one for angular, one for Springboot backend

### 2 - springboot backend project

(goes off to set up Spring boot https://github.com/jim-reespotter/CRUD-JPA/wiki/springboot#spring-boot-backend)

So now we need subproject (spring boot) to build when we call build on main project:



