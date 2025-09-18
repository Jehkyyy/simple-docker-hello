# simple-docker-hello
This is a basic Dockerfile to create a Docker image. When this Docker image is run, it should print "Hello, Captain!" by default or the argument parsed during build time or run time to the console before exiting.

## Requirements
- [Docker](https://docs.docker.com/get-docker/) installed on your system and running.

## Build the image
Clone this repository and run:
```bash
### 1. For default output
docker build -t hello-name .
docker run --rm hello-name

### 2. For custom output at build time
docker build -t hello-name --build-arg NAME=<your_name> .
docker run --rm hello-name

### 3. For custom output at run time
docker build -t hello-name .
docker run --rm -e NAME=<your_name> hello-name

## Project Reference
https://roadmap.sh/projects/basic-dockerfile
