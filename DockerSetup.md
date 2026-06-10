# expressCart Docker Setup Documentation

## Objective

Containerize the expressCart application using Docker without using Docker Compose.

### Requirements

* Clone the repository.
* Delete the existing `Dockerfile` and `docker-compose.yml`.
* Create a new Dockerfile.
* Use Node.js 14 as the base image.
* Alpine Linux is allowed.
* Install dependencies using `npm install`.
* Start the application using `npm start`.
* The application runs on port `1111`.

---

## Dockerfile

```dockerfile
FROM node:14-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 1111

CMD ["npm", "start"]
```

---

## Build the Docker Image

Navigate to the root of the repository and run:

```bash
docker build -t expresscart .
```

Verify the image was created:

```bash
docker images
```

---

## Run the Application Container

```bash
docker run -p 1111:1111 expresscart
```

---

## Initial Error Encountered

When starting the container, the application failed with the following error:

```text
Error connecting to db: failed to connect to server [127.0.0.1:27017]
connect ECONNREFUSED 127.0.0.1:27017
```

### Cause

The application configuration contains the following MongoDB connection string:

```json
{
  "databaseConnectionString": "mongodb://127.0.0.1:27017/expresscart"
}
```

Inside a Docker container, `127.0.0.1` refers to the container itself, not the host machine or another container. Since MongoDB was not running inside the application container, the connection was refused.

---

## Verify MongoDB Configuration

The MongoDB connection string was located using:

```bash
grep -R "27017" .
```

Output:

```text
./config/settings.json:
"databaseConnectionString": "mongodb://127.0.0.1:27017/expresscart"
```

---

## Start MongoDB Container

A MongoDB container was started using:

```bash
docker run -d \
  --name mongo \
  -p 27017:27017 \
  mongo:4.4
```

Verification:

```bash
docker ps
```

Output:

```text
CONTAINER ID   IMAGE       STATUS    PORTS
ffc28ee59fed   mongo:4.4   Up        0.0.0.0:27017->27017/tcp
```

---

## Why the Application Still Failed

Even though MongoDB was running, the application container continued attempting to connect to:

```text
127.0.0.1:27017
```

Within the application container, this address refers to itself rather than the MongoDB container.

---

## Solution 1: Use a Docker Network

Create a network:

```bash
docker network create expresscart-net
```

Connect MongoDB to the network:

```bash
docker network connect expresscart-net mongo
```

Update the connection string in `config/settings.json`:

```json
{
  "databaseConnectionString": "mongodb://mongo:27017/expresscart"
}
```

Rebuild the image:

```bash
docker build -t expresscart .
```

Run the application:

```bash
docker run \
  --network expresscart-net \
  -p 1111:1111 \
  expresscart
```

The hostname `mongo` resolves to the MongoDB container on the shared Docker network.

---

## Solution 2: Use host.docker.internal (macOS)

Update the connection string:

```json
{
  "databaseConnectionString": "mongodb://host.docker.internal:27017/expresscart"
}
```

Rebuild:

```bash
docker build -t expresscart .
```

Run:

```bash
docker run -p 1111:1111 expresscart
```

This allows the container to access services exposed on the Docker host.

---

## Key Takeaways

1. The Dockerfile was created according to the assignment requirements.
2. The image built successfully.
3. The application startup failed due to MongoDB connectivity, not because of the Dockerfile.
4. Containers have their own network namespace; `127.0.0.1` refers to the container itself.
5. To communicate between containers, use a Docker network and container hostnames.
6. Alternatively, use `host.docker.internal` on macOS to reach services running on the host.

---

## Commands Summary

### Build

```bash
docker build -t expresscart .
```

### Run MongoDB

```bash
docker run -d --name mongo -p 27017:27017 mongo:4.4
```

### Run Application

```bash
docker run -p 1111:1111 expresscart
```

### Create Network

```bash
docker network create expresscart-net
```

### Connect MongoDB to Network

```bash
docker network connect expresscart-net mongo
```

### Run Application on Network

```bash
docker run --network expresscart-net -p 1111:1111 expresscart
```
