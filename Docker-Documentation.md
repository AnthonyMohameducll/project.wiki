# Docker Documentation
Welcome to the Docker documentation! This guide will help you understand the fundamental concepts of Docker, provide installation instructions, and explain key Docker commands. Docker is a platform designed to make it easier to create, deploy, and run applications by using containers.

## Table of Contents
1. [Installation Instructions](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#installation-instructions)
2. [Key Concepts](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#key-concepts)
* [Dockerfile](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#dockerfile)
* [Docker Image](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-image)
* [Docker Container](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-container)
* [Docker Compose](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-compose)
3. [Important Commands](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#important-commands)
* [docker build](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-build)
* [docker run](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-run)
* [docker ps](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-ps)
* [docker stop](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-stop)
* [docker rm](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-rm)
* [docker rmi](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-rmi)
* [docker-compose up](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-compose-up)
* [docker-compose down](https://github.com/AnthonyMohameducll/project/wiki/Docker-Documentation/_edit#docker-compose-down)

## Installation Instructions
### Docker Installation
To install Docker on your system, got to:
[instalation](https://github.com/AnthonyMohameducll/project/wiki/Installatie%E2%80%90instructies:)

## Key Concepts
### Dockerfile
A Dockerfile is a text document that contains all the commands a user could call on the command line to assemble an image. Using a Dockerfile is the best way to create a Docker image.

Example Dockerfile:
![Screenshot 2024-06-09 114136](https://github.com/AnthonyMohameducll/project/assets/113981169/d1998add-30fb-4d3f-ba13-ce7d46d72931)

### Docker Image
A Docker image is a lightweight, standalone, executable package that includes everything needed to run a piece of software, including the code, a runtime, libraries, environment variables, and configuration files.

### Docker Container
A Docker container is a runtime instance of a Docker image. Containers are isolated from each other and the host system. They provide a lightweight, portable, and consistent environment for applications to run.

### Docker Compose
Docker Compose is a tool for defining and running multi-container Docker applications. With Compose, you use a YAML file to configure your application’s services. Then, with a single command, you create and start all the services from your configuration.

Example docker-compose.yml:

yaml
Code kopiëren
version: '3'
services:
  web:
    image: my-web-app
    build: .
    ports:
      - "5000:5000"
    volumes:
      - .:/code
    environment:
      FLASK_ENV: development
  redis:
    image: "redis:alpine"
## Important Commands
### docker build
Builds a Docker image from a Dockerfile.

bash
Code kopiëren
docker build -t <image-name> .
docker run
Runs a Docker container from an image.

bash
Code kopiëren
docker run -d -p 80:80 <image-name>
docker ps
Lists all running containers.

bash
Code kopiëren
docker ps
docker stop
Stops a running container.

bash
Code kopiëren
docker stop <container-id>
docker rm
Removes a stopped container.

bash
Code kopiëren
docker rm <container-id>
docker rmi
Removes an image from the local storage.

bash
Code kopiëren
docker rmi <image-name>
docker-compose up
Creates and starts containers defined in docker-compose.yml.

bash
Code kopiëren
docker-compose up
docker-compose down
Stops and removes containers, networks, volumes, and images created by docker-compose up.

bash
Code kopiëren
docker-compose down
By following this guide, you should now have a basic understanding of Docker and how to get started with creating and managing Docker containers. For more advanced topics and detailed usage, refer to the official Docker documentation.