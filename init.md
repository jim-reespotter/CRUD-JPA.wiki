## Initial setup

Initial build:
```
mkdir .ssh
ssh-add -L > .ssh/authorized_keys

## install sudo, add self to sudo group, then:

sudo apt install gpg git gradle npm

## install corretto
wget -O - https://apt.corretto.aws/corretto.key | sudo gpg --dearmor -o /usr/share/keyrings/corretto-keyring.gpg && \
echo "deb [signed-by=/usr/share/keyrings/corretto-keyring.gpg] https://apt.corretto.aws stable main" | sudo tee /etc/apt/sources.list.d/corretto.list
sudo apt-get update; sudo apt-get install -y java-17-amazon-corretto-jdk


sudo apt install git
```

### Gradle
Gradle a la Debian is v4, we need a later version, so:

- get binaries from https://gradle.org/
- unzip to /opt/gradle/8.7
- ln -s /opt/gradle/8.7/bin/gradle /usr/bin/gradle

### Clone bare project:
git clone git@github.com:jim-reespotter/CRUD-JPA.git
cd CRUD-JPA

## Set up Gradle project:

- gradle init
- 1 - applciation
- 1 - application
- 1 - java
- 17 - target version
- 2 application adn library
- 2 Groovy DSL
- no - new fangled configs

## Project layout:
- we're going for java backend in srv/main/java, angular frontend in srv/main/angular... so move stuff around
