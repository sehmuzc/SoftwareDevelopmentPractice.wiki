# What is Docker?
Docker is an open-source tool that is used for the development, testing and deployment of containerized applications.

Regardless of the specifications of the servers hosting the Django application, Docker isolates the related program and its dependencies and guarantees consistent running of the application by other users of the application.

These are necessary docker commands to learn.

## List running containers
docker ps

## Run a container
docker run hello-world

## List images
docker image ls

## List containers
docker container ls

## Display Docker version and info
docker --version
docker version
docker info

## Execute Docker image
docker run hello-world

## List Docker images
docker image ls

## List Docker containers that are running
docker container ls

## List all Docker containers
docker container ls --all


--------
# Requirements.Txt File

`pip freeze` command shows the list of all the modules that has been installed for the project.

`pip freeze > requirements.txt`
This command creates a requirements.txt file including the modules installed for the project.