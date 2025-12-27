# Learning NGINX + Docker with Node.js    
A minimal learning project demonstrating Docker, Docker Compose, and NGINX reverse proxy/load balancing with multiple Node.js applications.

## Objectives

- Run multiple Node.js applications in Docker
- Use NGINX as a reverse proxy
- Load balance traffic across services
- Understand Docker networking and service discovery
- Learn basic NGINX setup on Windows

## Project structure

```
NGINX-Docker-tut/
├── index.html
├── server.js
├── Dockerfile
├── docker-compose.yml
├── nginx.conf           # In nginx installation directory
├── package.json
└── .dockerignore
```

## Components overview

- **index.html**: static HTML page served by NGINX.
- **Node.js**: small Express server that serves content on port `3000` and uses an environment variable for app identity.
- **Docker**: containerizes the Node app with a consistent Linux-based Node runtime.
- **Docker Compose**: runs multiple Node containers, creates an internal Docker network, and provides DNS-based service discovery.
- **NGINX**: single entry point that proxies requests to Node containers and performs load balancing via upstream configuration.

## Networking model

- Containers communicate using service names (Docker DNS).
- Backend Node containers are internal-only; only NGINX exposes a public port.

## Ports

| Service   | Internal Port | External Port |
|-----------|---------------:|---------------:|
| Node apps | 3000           | not exposed    |
| NGINX     | 80             | 8080           |

## Commands

Run Node app (without Docker):

```bash
node server.js
```

Build Docker image:

```bash
docker build -t myapp .
```

Run single Docker container:

```bash
docker run -p 3000:3000 myapp
```

Run full stack with Docker Compose (all 3 containers ):

```bash
docker-compose up --build
```

Run detached:

```bash
docker-compose up --build -d
```

Stop and remove containers:

```bash
docker-compose down
```

## Access

Open the application in your browser:

```
http://localhost:8080
```

Refreshing the page will route traffic across multiple Node instances (load balancing).

## Starting standalone NGINX on Windows (optional)

1. Download the Windows version from https://nginx.org/en/download.html and extract to `C:\nginx`. (optional)
2. Start NGINX (run Command Prompt or PowerShell as Administrator):

```powershell
cd C:\nginx / or in Downloads\nginx
start nginx
```

3. Verify by opening `http://localhost` in your browser.

Stop or reload NGINX:

```powershell
nginx -s stop
nginx -s reload
```

NGINX config location on Windows:

```
C:\nginx\conf\nginx.conf
```

## Key learnings & best practices

- Docker provides a consistent runtime separate from the host.
- Docker Compose provides built-in networking and DNS for service discovery.
- Use service names (not hardcoded IPs) when configuring NGINX upstreams.
- Avoid exposing backend containers directly; centralize external traffic through NGINX.
- Add `node_modules` to `.dockerignore` to keep images small.

