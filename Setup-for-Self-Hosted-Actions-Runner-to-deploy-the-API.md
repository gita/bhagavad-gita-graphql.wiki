## Create a new non-root user

Create a user called `krishna` or whatever you like.
```shell
$ adduser krishna
```

Give the user sudo permissions.
```shell
$ usermod -aG sudo krishna
```

Set Up a Basic Firewall
```shell
$ ufw app list
$ ufw allow OpenSSH
$ ufw enable
$ ufw status
```

## Install Docker and Docker Compose

### Docker

Add the Docker repository to your Linux repository. Execute the following
commands in a terminal window.

```shell
$ sudo apt-get update
$ sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

Install Docker Community Edition.

```shellsession
$ sudo apt-get update
$ sudo apt-get install docker-ce
```

Add your user to the docker group to setup its permissions. **Make sure to
restart your machine after executing this command.**

```shell
$ sudo usermod -a -G docker <username>
```

Test your Docker installation. Executing the following command will
automatically download the `hello-world` Docker image if it does not exist and
run it.

```shell
$ docker run hello-world
```

Remove the `hello-world` image once you're done.

```shell
$ docker image ls
$ docker rmi -f hello-world
```

### Docker Compose

Docker Compose helps you to run a network of several containers at once thanks
to configuration files instead of providing all arguments in the command line
interface. It makes it easier to manage your containers as command lines can
become very long and unreadable due to the high number of arguments. Execute the
following command in a terminal window.

```shell
$ sudo apt install docker-compose
```