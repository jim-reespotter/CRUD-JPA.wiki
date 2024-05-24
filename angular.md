# Angular setup

Node 20.13.1 LTS installed

In frontend directory:
```npm install @angular/cli```

- to build Angular: ```gradle frontend:appNpmbuild```
- to copy angular app to backend (for apackaging): ```gradle copyWebApp```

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

