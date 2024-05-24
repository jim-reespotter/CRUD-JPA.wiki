# Gradle stuff - subprojects and Angular

Key bits:
- [build.gradle](https://github.com/jim-reespotter/CRUD-JPA/commit/f9de8ad91e68e6c6aac08bfcf6d1eda95b837aa6#diff-49a96e7eea8a94af862798a45174e6ac43eb4f8b4bd40759b5da63ba31ec3ef7) - when you run gradle build it runs copyWebApp then bootJar
- [frontend/build.gradle](https://github.com/jim-reespotter/CRUD-JPA/commit/f9de8ad91e68e6c6aac08bfcf6d1eda95b837aa6#diff-f7bb75842b0b5b7847a7eaa1dfb859a0a3e12d4b91f635dc40780f47c09fff92) - define gradle tasks for angular
- [settings.gradle](https://github.com/jim-reespotter/CRUD-JPA/commit/f9de8ad91e68e6c6aac08bfcf6d1eda95b837aa6#diff-7f825392aa37acd1cee0c2e7b9bb7366ad6eac64f3e6cdd816e156bcb69d30de) - include subprojects

This is still not quite right, doesn't rebuild Angular + copy it into place all in one go.

