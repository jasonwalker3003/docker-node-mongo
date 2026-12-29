# docker-node-mongo

A small Node.js app that stores each visit in MongoDB, run with Docker and Docker Compose, and deployed to an Azure VM from a private Azure Container Registry. Lab work from week 8 of my Azure and DevOps training.

## Run it
    echo "MONGO_PASSWORD=$(openssl rand -hex 16)" > .env
    docker compose up -d --build
    curl http://localhost:3000/

Mongo Express is on http://localhost:8081 (this PC only).

## How it's built
- Dockerfile: node:24-alpine, dependencies cached in their own layer, runs as the node user, with a healthcheck.
- compose.yaml: app, MongoDB and Mongo Express on their own network; the app waits for MongoDB to be healthy.
- MongoDB's data is in a named volume, so it survives the containers being replaced.
- The password comes from .env, which Git ignores; on Azure it comes from Key Vault.
- Every pull request and push to main is built and scanned with Trivy (.github/workflows/build.yml), and the check fails on fixable HIGH or CRITICAL vulnerabilities. The image runs `apk upgrade` and removes npm after installing dependencies, so neither the base image's old packages nor npm's own bundled libraries end up in it.

## On Azure
The image is pushed to Azure Container Registry. My terraform-iac-pipeline repo builds a VM that installs Docker, signs in with its managed identity, pulls the image and the password, and starts the app.

## What I learned
- Copying `package.json` and `package-lock.json` and running `npm ci` before copying the code puts the dependencies in their own layer, so changing `server.js` rebuilds in seconds instead of reinstalling everything.
- The container runs as the `node` user, not root, and MongoDB's data lives in a named volume: if someone breaks into the app they aren't root, and replacing or rebuilding the containers never loses the data.
- Trivy's first scan failed with 25 HIGH findings, none in my own code: 3 in Alpine's busybox and 22 in the copy of npm inside the base image. `apk upgrade` fixed the first, and deleting npm in the same `RUN` as `npm ci` fixed the rest. Read the Target column first, and remove tools the app doesn't need at runtime.
