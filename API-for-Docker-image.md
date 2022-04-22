# How to make a Docker image

### 1. Write a Dockerfile for your application

Tutorial: [https://docs.docker.com/language/golang/build-images/](https://docs.docker.com/language/golang/build-images/)

- Create a new file named “Dockerfile” in the working directory of the code.

```bash
# Not strictly necessary, but good to define
# syntax=docker/dockerfile:1

# Gets the latest image of Golang and builds on top of it
FROM golang:latest

# Create new directory in container where app is run
WORKDIR /app

# Copy mod and sum files and downloads all packages not already on image
COPY go.mod ./
COPY go.sum ./
RUN go mod download

# Copy all go files into project
COPY *.go ./

# Run the application
# CHANGE NAME
RUN go build -o /little-mw-app

# Expose the port to interact with a website
EXPOSE 8081

# Run the program with the following command
# CHANGE NAME
CMD [ "/little-mw-app" ]
```

### 2. Build the image with **`docker build`** command

- Run the following command to build the existing program:
    
    ```bash
    docker build --tag little-mw-map .
    ```
    
- Run the following command to run the program:
    
    ```bash
    docker run -p 8081:8081 little-mw-app
    ```
    
- Go to [http://localhost:8081/hi](http://localhost:8081/hi). Change the “/” and text after to interact.

### 3. Host your Docker image on a registry

Talk to Rahul or Mikko. They need to create a profile on Docker Hub we can push our image to.

This is the only roadblock right now.

### 4. Pull and run the image on the target machine

Go to any machine and execute the “docker pull <image-name>:latest” image from Docker Hub MySupermon.

Then execute the second command in step 2.

# How to upload a Docker image

Docker images are uploaded to a registry for the client to interact with.

When a new release is made on the project GitHub, a push command is initialized through a designated GitHub Action, and the Docker Hub image is updated to the latest version if it passes the build and tests.

The Docker Hub username and password are stored on in the GitHub repository: Settings → Secrets → Actions.

```bash
name: Build and Push

on:
  workflow_dispatch:
  release:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      -
        name: Set up QEMU
        uses: docker/setup-qemu-action@v1
      -
        name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1
      -
        name: Login to DockerHub
        uses: docker/login-action@v1 
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      -
        name: Build and push Dockerfile
        uses: docker/build-push-action@v2
        with:
          file: ./Dockerfile
          push: true
          tags: mysupermon/<name-of-image>:latest
```

# How to download a Docker image

1. Go to the Docker Hub page for MySuperMon and choose the latest version of the app.
2. Then run the command:
    
    ```bash
    docker pull <image-name>:latest
    ```
    

# How to interact with a Docker image through APIs