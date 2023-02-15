We gave our docker vm an ip address of 10.0.5.12, and a hostname of docker01-FIRSTNAME. We added DNS records, domain suffix, a named sudo user, and disabled remote root SSH. 

To install docker:
- sudo apt update
- sudo apt install apt-transport-https ca-certificates curl software-properties-common
- curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
- sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
- apt-cache policy docker-ce
- sudo apt install docker-ce
- sudo systemctl status docker

Executing the docker command without sudo:
- sudo usermod -aG docker ${USER}
- su - ${USER}
- groups
- sudo usermod -aG docker username

Using docker command:
- docker [option] [command] [arguments]

- docker run hello-world

install docker-compose:
- sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
- sudo chmod +x /usr/local/bin/docker-compose
- docker-compose --version

Stopping docker:
- docker stop ____

(compose)/docker ps:
Shows state of image and ports/entrypoints.

Installing wordpress: docker-compose.yml file:
https://github.com/docker/awesome-compose/blob/master/wordpress-mysql/compose.yaml