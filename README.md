# Example Voting App

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.

## Pull-Request CI Smoke Test (`vote`)

The workflow [`.github/workflows/vote-smoke-test.yml`](.github/workflows/vote-smoke-test.yml) runs on `pull_request` events (`opened`, `synchronize`, `reopened`) using `ubuntu-24.04` with read-only repository permissions (`contents: read`) and no secrets.

### What It Verifies
1. Builds the final stage of `./vote/Dockerfile` with `./vote` as the build context.
2. Starts a container from the newly built image, publishing container port `80` to `127.0.0.1:18080`.
3. Polls `GET /` (up to 30 attempts, 2 seconds apart, 5-second request timeout) and requires an `HTTP 200` response.
4. On failure or premature container exit, prints container status and `docker logs` before removing the container.

### How to Rerun
- **In GitHub Actions:** Open or push a commit to the PR targeting your fork's default branch, or click **Re-run jobs** on the **Vote Docker Smoke Test** check in the Actions tab.
- **Locally:**
  ```sh
  docker build -f ./vote/Dockerfile -t vote-smoke-test:local ./vote
  docker run -d --name vote-smoke-test -p 127.0.0.1:18080:80 vote-smoke-test:local
  curl -i http://127.0.0.1:18080/
  docker rm -f vote-smoke-test
  ```

### Limitation
- The smoke test only verifies that the `vote` container starts and serves `HTTP 200` on `GET /`. It does not start Redis or test `POST /` vote submission, worker processing, or the `result` service.

### Baseline & Tool Versions
- **Baseline commit:** `63e9150ca17af4ed05880d4245e486481f73fcb4`
- **Local verification environment:** Docker `29.8.0`, Git `2.56.0.windows.2`
- **CI runner:** `ubuntu-24.04` (GitHub-hosted)
