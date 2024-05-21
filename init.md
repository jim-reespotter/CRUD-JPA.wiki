## Initial setup

- built an empty project in GitHub
- pulled it to Dev VM (Linux/Debian 11, Corretto Java 17, Gradle on $PATH)
- working on branch main initially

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


sudo apt install git gradle
```