#install docker
    bblu@xeon:~$ sudo sh -c "echo deb https://get.docker.io/ubuntu docker main > /etc/apt/sources.list.d/docker.list"
    bblu@xeon:~$ curl -fsSL https://get.docker.com/gpg | sudo apt-key add -
    bblu@xeon:~$ sudo apt-get install docker.io
    bblu@xeon:~$ sudo docker run hello-world
