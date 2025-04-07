# MatGraph

This is the main server handling the data management. Uses the django python framework to build the Web API.

### Ports

- 80/443 (http/https)
- 7008 (Neo4j)

### Setup

1. [Install docker and docker-compose](#docker--docker-compose-installation)
2. Clone MatGraph repository and switch to docker branch
```shell
git clone https://github.com/MaxDreger92/MatGraph.git
cd MatGraph
git switch enhancement/docker
```
3. Copy `.env.example` to `.env` and fill
4. Build and run docker containers using
```shell
docker compose up -d --build
```

# Neo4j

This is the server running the Neo4j graph database

### Ports

- 7008

### Setup

1. Add repository
```shell
wget -O - https://debian.neo4j.com/neotechnology.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/neotechnology.gpg
echo 'deb [signed-by=/etc/apt/keyrings/neotechnology.gpg] https://debian.neo4j.com stable latest' | sudo tee -a /etc/apt/sources.list.d/neo4j.list
sudo apt-get update
```
Note: On Ubuntu make sure `universe` repository is enabled
```shell
sudo add-apt-repository universe
```
2. Get available versions
```shell
apt list -a neo4j
```
3. Install Neo4j community
```shell
sudo apt-get install neo4j=1:2025.03.0
```
4. Install APOC plugin

APOC is packaged with Neo4j and can be found in the `$NEO4J_HOME/labs` directory.

APOC can be installed by moving the APOC jar file from the `$NEO4J_HOME/labs` directory to the `$NEO4J_HOME/plugins` directory and restarting Neo4j.

5. Enable starting the service on system start

```shell
sudo systemctl enable neo4j
```

# File Server

This is the file server, saving input files

### Ports

- 80/443 (http/https)

### Setup

1. [Install docker and docker-compose](#docker--docker-compose-installation)
2. Clone the fileserver repository
```shell
git clone https://github.com/thiloschenkelberg/mgfiles.git
cd mgfiles
```
3. Copy `.env.example` to `.env` and fill
4. Build and run docker containers using
```shell
docker compose up -d --build
```
5. Initialize db and migrations
```shell
docker compose run --rm fileserver flask db init
docker compose run --rm fileserver flask db migrate -m "Initial migration"
docker compose run --rm fileserver flask db upgrade
```

# Docker & Docker Compose Installation
To install docker and docker-compose on ubuntu:

```shell
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg lsb-release

sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo usermod -aG docker $USER
newgrp docker
```

