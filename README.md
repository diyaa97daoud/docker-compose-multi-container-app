# Shopware Docker Compose Setup

## Project Overview

This is a multi-container Docker application using **Shopware** (dockware image) with Docker Compose to deploy a complete web application locally (frontend + backend).

## Architecture

### Services:

1. **Shopware (dockware/dev:latest)** - Complete Shopware e-commerce platform

   - Frontend: Storefront interface
   - Backend: Admin panel
   - MySQL Database (included)
   - Apache web server

2. **Mailhog** - Email testing service to capture outgoing emails

## Prerequisites

- Docker Desktop installed and running
- At least 4GB of available RAM
- Ports 80, 443, 22, 3306, 8025 available

## Configuration Steps

### Step 1: Start Docker Desktop

```powershell
# Make sure Docker Desktop is running
# You can start it from the Start menu or check if it's running:
docker --version
```

### Step 2: Start All Services

```powershell
# Start all containers in detached mode
docker compose up -d

# Or with verbose output (to see logs):
docker compose up
```

### Step 3: Verify Services are Running

```powershell
# Check running containers
docker compose ps

# View logs
docker compose logs -f

# Check specific service logs
docker compose logs shopware
```

## Access Points

| Service                | URL                          | Description                  |
| ---------------------- | ---------------------------- | ---------------------------- |
| **Shopware Frontend**  | http://localhost             | Customer-facing storefront   |
| **Shopware Admin**     | http://localhost/admin       | Backend administration panel |
| **Adminer (Database)** | http://localhost/adminer.php | Database management tool     |
| **Mailhog UI**         | http://localhost:8025        | Email testing interface      |
| **MySQL**              | localhost:3306               | Database (internal)          |
| **SSH/SFTP**           | localhost:22                 | File access via WinSCP       |

### Default Credentials

**Shopware Admin:**

- Username: `admin`
- Password: `shopware`

**Adminer (Database Management):**

- System: `MySQL`
- Server: `localhost` or `127.0.0.1`
- Username: `root`
- Password: `root`
- Database: `shopware` (or leave empty to see all)

## Detailed Commands Reference

### Starting the Application

```powershell
# Start all services
docker compose up -d

# Start and see logs
docker compose up
```

### Stopping the Application

```powershell
# Stop all services
docker compose down

# Stop and remove volumes (clean slate)
docker compose down -v
```

### Monitoring

```powershell
# View all container logs
docker compose logs -f

# View specific service logs
docker compose logs -f shopware
docker compose logs -f mailhog

# Check container status
docker compose ps

# Check resource usage
docker stats
```

### Accessing Container Shell

```powershell
# Access Shopware container
docker compose exec shopware bash
```

### Troubleshooting

```powershell
# Restart a specific service
docker compose restart shopware

# Rebuild containers
docker compose up -d --build

# Check for errors
docker compose logs --tail=100 shopware
```

## Network Architecture

All services are connected via the `shopware_network` bridge network:

- Containers can communicate using service names (e.g., `shopware`, `mailhog`)
- External access is available through exposed ports
- Isolated from other Docker networks

## Volumes

Persistent data storage:

- `shopware_data`: Shopware application files and uploads

## Health Checks

The setup includes health checks for:

- **Shopware**: HTTP endpoint check every 30s

## Development Workflow

1. **Initial Setup** (First time):

   ```powershell
   docker compose up -d
   # Wait 2-3 minutes for Shopware initialization
   ```

2. **Daily Development**:

   ```powershell
   docker compose start   # Start existing containers
   docker compose stop    # Stop containers (keeps data)
   ```

3. **Reset Everything**:
   ```powershell
   docker compose down -v  # Remove containers and volumes
   docker compose up -d    # Fresh start
   ```
