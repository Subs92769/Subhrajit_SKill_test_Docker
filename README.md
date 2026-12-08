# Subhrajit_SKill_test_Docker

**Skill Test 1: Cloud and Containers**  
**Project:** Docker Microservices Architecture using Docker Compose

This README documents the project structure, implementation, execution commands, debugging steps, validation results, and remaining assignment tasks.

---

## 1. Project Overview

The project demonstrates a microservices architecture using Docker Compose.

It contains four independent Node.js services:

1. **User Service** – Port `3000`
2. **Product Service** – Port `3001`
3. **Order Service** – Port `3002`
4. **Gateway Service** – Port `3003`

All four services are connected through a common Docker bridge network named `microservices-network`.

## 2. Project Directory Structure

```text
Subhrajit_SKill_test_Docker/
│
├── docker-compose.yml
├── README.md
│
├── gateway-service/
│   ├── app.js
│   ├── Dockerfile
│   └── package.json
│
├── order-service/
│   ├── app.js
│   ├── Dockerfile
│   └── package.json
│
├── product-service/
│   ├── app.js
│   ├── Dockerfile
│   └── package.json
│
└── user-service/
    ├── app.js
    ├── Dockerfile
    └── package.json
```

Each service has its own application file, Dockerfile, and `package.json`.

## 3. Create `package.json` Files

Each microservice requires its own `package.json` file to define its application metadata, start command, and dependencies.

| Service | Dependencies |
|---|---|
| User Service | Express |
| Product Service | Express |
| Order Service | Express, Axios |
| Gateway Service | Express, Axios |

Example: `order-service/package.json`

```json
{
  "name": "order-service",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  },
  "dependencies": {
    "express": "^4.17.1",
    "axios": "^0.24.0"
  }
}
```

## 4. Create Dockerfiles

A separate Dockerfile was created for each microservice.

Common Dockerfile structure:

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

**Note:** The `EXPOSE` value should match the port used by the particular service. Use `3000`, `3001`, `3002`, or `3003` as applicable.

### Service port configuration

| Service | Port |
|---|---:|
| User Service | `3000` |
| Product Service | `3001` |
| Order Service | `3002` |
| Gateway Service | `3003` |

## 5. Configure Docker Compose

A `docker-compose.yml` file is used to manage all four microservices.

Main configuration properties:

1. `build` – Specifies the directory containing the service's Dockerfile.
2. `container_name` – Assigns a container name.
3. `ports` – Maps host ports to container ports.
4. `depends_on` – Defines startup dependencies, including the Gateway Service dependencies.
5. `networks` – Connects all services through a common bridge network.

Network configuration:

```yaml
networks:
  microservices-network:
    driver: bridge
```

## 6. Build and Start the Containers

**Command executed:**

```powershell
docker compose up --build -d
```

Command explanation:

- `docker compose` – Manages multiple containers defined in the Compose file.
- `up` – Creates and starts the containers.
- `--build` – Builds or rebuilds images before starting the containers.
- `-d` – Runs containers in detached mode.

### Initial error encountered

```text
failed to connect to the docker API
The system cannot find the file specified.
```

**Root cause:** Docker Desktop's Linux engine was not running or available.

**Resolution:**

1. Start Docker Desktop.
2. Wait until the Docker engine is running.
3. Execute the Compose command again.

**Outcome:** All four Docker images were successfully built, and all four containers initially started.

## 7. Verify Container Status

Run:

```powershell
docker compose ps
```

**Purpose:** Displays the status of containers managed by the current Docker Compose project.

To display running and stopped containers:

```powershell
docker compose ps -a
```

## 8. Debugging: Order Service Failure

During verification, the Order Service exited with status `1`.

**Command used:**

```powershell
docker compose logs order-service
```

### Error identified

```text
Error: Cannot find module 'axios'
```

**Root cause:** The Order Service's `app.js` required Axios, but Axios was missing from the service's `package.json` dependencies.

### Resolution

**Step 1 – Open the package file**

```powershell
notepad .\order-service\package.json
```

**Step 2 – Add Axios to the dependencies**

```json
"dependencies": {
  "express": "^4.17.1",
  "axios": "^0.24.0"
}
```

**Step 3 – Rebuild only the Order Service**

```powershell
docker compose build order-service
```

**Step 4 – Start the Order Service**

```powershell
docker compose up -d order-service
```

**Step 5 – Verify the service status**

```powershell
docker compose ps
```

**Outcome:** The Order Service successfully started and was reported as running on port `3002`.

![Docker Desktop - Running 4 Containers](image/Docker_desktop_containing_running_4_coantainers.png)

![PowerShell Output - Docker Compose PS](image/PowerShell%20output%20of%20docker%20compose%20ps.png)

## 9. Additional Command Errors and Resolutions

| Command or error | Reason | Correct approach |
|---|---|---|
| Docker API connection failure | Docker engine unavailable | Start Docker Desktop and retry |
| `Cannot find module 'axios'` | Missing dependency in Order Service | Add Axios to `package.json` and rebuild the service |
| `no such service: order-servicedocker` | Two commands were accidentally concatenated | Execute one command at a time |
| PowerShell `Unexpected token ':'` | JSON was pasted directly into PowerShell as a command | Edit the JSON file using Notepad or another editor |
| Order Service missing from `docker compose ps` | Its container had exited | Check service logs, fix the issue, rebuild if required, and restart |

## 10. Initial Health Verification

Command executed:

```powershell
Invoke-RestMethod http://localhost:3000/health
```

**Observed response:**

```text
status
------
User Service is healthy
```

**Outcome:** The User Service health endpoint responded successfully.

This confirms the User Service health endpoint worked. It does not, by itself, verify communication between all four services.

## 11. Important Docker Commands – Quick Reference

| Command | Purpose |
|---|---|
| `docker ps` | List running containers |
| `docker ps -a` | List all containers, including stopped containers |
| `docker images` | List Docker images |
| `docker compose up --build -d` | Build and start all Compose services |
| `docker compose down` | Stop and remove Compose containers and the Compose network |
| `docker compose ps` | Check Compose service status |
| `docker compose logs` | View logs of all services |
| `docker compose logs order-service` | View logs for the Order Service |
| `docker compose build order-service` | Rebuild a specific service |
| `docker compose up -d order-service` | Start a specific service |
| `docker compose config --services` | List configured Compose services |
| `docker network ls` | List Docker networks |

## 12. Final Observed Project Status

Based on the supplied terminal logs:

| Component | Final observed status |
|---|---|
| User Service | Running |
| Product Service | Running |
| Order Service | Running |
| Gateway Service | Running |
| Docker network | Created |
| User health endpoint | Successful |

**Important validation note:** The logs confirm that all four containers were running and that the User Service health endpoint worked. They do not yet demonstrate successful API communication between all four services through the Gateway.

## 13. Recommended Next Steps – Test All Four Microservices

Run the following commands individually in PowerShell. These are additional validation steps; do not treat them as completed until the responses have been checked.

### A. User Service

```powershell
Invoke-RestMethod http://localhost:3000/health
Invoke-RestMethod http://localhost:3000/users
```

### B. Product Service

```powershell
Invoke-RestMethod http://localhost:3001/health
Invoke-RestMethod http://localhost:3001/products
```

### C. Order Service

```powershell
Invoke-RestMethod http://localhost:3002/health
Invoke-RestMethod http://localhost:3002/orders
```

### D. Gateway Service

```powershell
Invoke-RestMethod http://localhost:3003/health
Invoke-RestMethod http://localhost:3003/api/users
Invoke-RestMethod http://localhost:3003/api/products
Invoke-RestMethod http://localhost:3003/api/orders
```

The exact routes must match the routes implemented in the respective `app.js` files.

![API Health Check - Port 3003](image/3003_health.png)
![API Health Check - Port 3003](image/3002_health.png)
![API Health Check - Port 3003](image/3001_health.png)
![API Health Check - Port 3003](image/3000_health.png)
![API Health Check - Port 3003](image/3001_products.png)
![API Health Check - Port 3003](image/users_3000.png)
## 14. Test Creating an Order

This test is intended to check communication between the Gateway and Order Service.

Run the following in PowerShell:

```powershell
$body = @{
    userId = 1
    productId = 1
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:3003/api/orders" -Method Post -ContentType "application/json" -Body $body
```

An expected response may contain an order similar to:

```json
{
  "id": 1,
  "userId": 1,
  "productId": 1,
  "timestamp": "..."
}
```

Then retrieve the orders:

```powershell
Invoke-RestMethod http://localhost:3003/api/orders
```
![API Health Check - Port 3003](image/3000_health.png)

You should see the newly created order if the endpoint and service communication are implemented correctly.

**Note:** The current Order Service stores orders in memory. They will disappear if the container or application restarts.
![Network Configuration](image/NW.png)
![New Order List](image/new_order_list.png)
## 15. Capture Screenshots for the Assignment

Recommended screenshots as execution evidence:

1. Docker Desktop showing all four running containers.
2. PowerShell output of `docker compose ps`.
3. User Service health response.
4. Product Service response.
5. Order Service response.
6. Successful order creation response.
7. Gateway returning data from the backend services.

## 16. Final Assignment Tasks

After completing the additional tests, prepare the following submission items:

1. **`README.md`** – Setup, build, run, debugging, and testing instructions.
2. **Screenshots** – Evidence of successful execution.
3. **Final folder verification** – Confirm that all required service files and configuration files are present.
4. **ZIP submission** – Package the completed project for submission.

## 17. Overall Learning Outcomes

Through this practical exercise, the following concepts were covered:

- Creating Dockerfiles for independent microservices.
- Understanding Docker image building.
- Containerizing Node.js applications.
- Managing multiple containers using Docker Compose.
- Configuring Docker bridge networks.
- Troubleshooting missing application dependencies.
- Rebuilding individual services.
- Checking container status and application health.
- Using PowerShell to test HTTP endpoints.
- Understanding the role of an API Gateway in a microservices architecture.

---

**Documentation note:** This README is structured from the supplied project details and execution notes. It distinguishes the steps and outcomes reported as successful from the additional API and end-to-end tests that are still recommended.
