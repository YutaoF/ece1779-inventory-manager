# ECE1779 — Cloud Inventory Manager

**University of Toronto — ECE1779: Cloud Computing**  
Fall 2026 | Final Project Report

## 1. Team Information

| Name | Student Number | Email |
|---|---|---|
| Pete Chen | 1007762832 | petepete.chen@mail.utoronto.ca |
| Justin Zhang | 1012641535 | just.zhang@mail.utoronto.ca |
| Yutao Fu | 1012493801 | yutao.fu@mail.utoronto.ca |
| Zavi Jawaid | 1007926559 | zavi.jawaid@mail.utoronto.ca |

## 2. Motivation

Inventory management is an important part of many businesses, warehouses, and retail operations. Traditional inventory management methods, such as spreadsheets and manual records, can lead to inconsistent inventory information, inaccurate stock quantities, and difficulties coordinating between multiple users. These problems become more significant when multiple employees manage inventory across different locations. Without a centralized system, users may work with outdated information or perform conflicting stock operations. The Cloud Inventory Manager addresses these problems by providing a centralized, cloud-based application that allows users to manage products, track stock quantities, perform inventory operations, and monitor inventory changes. Beyond the application itself, this project provides an opportunity to explore cloud computing concepts such as containerization, service orchestration, persistent storage, load balancing, real-time communication, monitoring, and application security.

## 3. Objectives

The main objective of this project was to design, implement, and deploy a functional cloud-native inventory management system.

The specific objectives were to:

- Develop a centralized inventory management application accessible through a web browser.
- Support inventory management across multiple storage locations.
- Maintain accurate inventory records when multiple users interact with the system.
- Implement authentication and role-based access control.
- Provide real-time inventory updates between connected users.
- Ensure data persistence across container restarts and application redeployments.
- Containerize the application and its supporting services using Docker.
- Deploy and orchestrate the application using Docker Swarm on DigitalOcean.
- Implement application replication and load balancing.
- Monitor application health and cloud infrastructure performance.
- Secure the deployed application using HTTPS and appropriate credential management.

## 4. Technical Stack

| Technology | Purpose |
|---|---|
| React | Frontend user interface |
| Node.js | Backend runtime environment |
| Express.js | REST API and application logic |
| PostgreSQL 16 | Persistent relational database |
| Redis 7 | Communication between application replicas |
| Socket.IO | Real-time inventory notifications |
| Docker | Application containerization |
| Docker Compose | Local multi-container development |
| Docker Swarm | Cloud orchestration and service replication |
| Nginx | Reverse proxy and request forwarding |
| DigitalOcean Droplets | Cloud virtual machines |
| DigitalOcean Volumes | Persistent database storage |
| DigitalOcean Container Registry | Application image storage and distribution |
| DigitalOcean Monitoring | Infrastructure monitoring |
| Git and GitHub | Version control and team collaboration |
| Docker Swarm Secrets | Production credential management |
| HTTPS/TLS | Encrypted client-server communication |

## 5. System Architecture

### 5.1 Architecture Overview

The application follows a multi-tier architecture consisting of a frontend, backend application service, reverse proxy, relational database, and real-time communication service. The React frontend and Express backend are packaged into a single Docker image. PostgreSQL, Redis, and Nginx operate as separate containerized services. The production environment consists of two DigitalOcean Droplets configured as a Docker Swarm cluster, with one manager node and one worker node.

![Planned architecture diagram](https://raw.githubusercontent.com/YutaoF/ece1779-inventory-manager/main/images/architecture.png)

### 5.2 Nginx Reverse Proxy

Nginx acts as the gateway between users and the application service. Incoming requests are forwarded to the replicated application service through the Docker Swarm network. Nginx also supports WebSocket connection forwarding, allowing real-time communication between clients and application replicas. The reverse proxy provides a centralized entry point without requiring users to communicate directly with individual application containers.

### 5.3 Application Service

The application service contains the React frontend and Express backend. The backend handles authentication, authorization, inventory operations, database communication, and real-time notifications. Two application replicas are configured in the Docker Swarm deployment. Incoming requests are distributed between these replicas using Docker Swarm's built-in service load balancing. This allows the application tier to handle multiple users and continue operating if an individual application container fails, provided that the remaining infrastructure is available.

### 5.4 PostgreSQL Database

PostgreSQL is the primary source of truth for the application. It stores persistent information such as user accounts, products, inventory quantities, storage locations, and stock movement records. Database transactions are used to maintain consistency during inventory operations. For example, transferring stock between two locations requires updating both locations as part of a single transaction. PostgreSQL was selected because it provides relational data management, transaction support, and mechanisms for maintaining data integrity.

### 5.5 Redis and Real-Time Communication

Redis supports communication between the application replicas. When an inventory operation occurs, Socket.IO and Redis allow notifications to be distributed across application instances. Connected clients can then retrieve updated inventory information without requiring a manual page refresh. Redis is not the primary inventory database. PostgreSQL remains responsible for maintaining authoritative inventory records.

### 5.6 Persistent Storage

A DigitalOcean Block Storage Volume is attached to the database-hosting Droplet.

The volume is mounted at:

```bash
/mnt/inventory_postgres_data
```

The PostgreSQL container uses the following bind mount:

```yaml
volumes:
  - /mnt/inventory_postgres_data/postgres:/var/lib/postgresql/data
```

This separates database storage from the lifecycle of the PostgreSQL container. Consequently, replacing or restarting the database container does not delete the stored inventory records. A Docker Swarm placement constraint ensures that PostgreSQL is scheduled on the node containing the attached volume.

```yaml
placement:
  constraints:
    - node.labels.postgres == true
```

### 5.7 Docker Swarm Orchestration

Docker Swarm manages the deployment and operation of the containerized services across the two DigitalOcean Droplets.

The production stack consists of the following services:

| Service | Replicas | Responsibility |
|---|---:|---|
| inventory_app | 2 | Frontend and backend application |
| inventory_db | 1 | PostgreSQL database |
| inventory_redis | 1 | Inter-replica communication |
| inventory_nginx | 1 | Reverse proxy |
| **Total** | **5** | |

Docker Swarm provides service discovery, replica management, load balancing, container replacement, and rolling application updates. An overlay network named `inventory_net` enables communication between services running on different nodes. Docker Swarm was selected over Kubernetes because it provides the required orchestration functionality while maintaining a simpler configuration and deployment process for the size of this project.

### 5.8 Monitoring and Observability

Application and infrastructure health can be evaluated using Docker service information, application logs, readiness endpoints, and DigitalOcean monitoring tools.

The following commands are useful for inspecting the deployed system:

```bash
docker node ls
docker service ls
docker stack services inventory
docker service ps inventory_app
docker service logs inventory_app --tail 20
```

The application readiness endpoint provides an additional mechanism for determining whether the application is ready to handle requests.

```bash
curl -i https://147-182-144-178.sslip.io/readyz
```

DigitalOcean also provides built-in monitoring for both the Docker Swarm manager and worker Droplets:

**Manager Droplet Monitoring**

![Manager Droplet Monitoring](images/screenshots/droplet_manager.png)

**Worker Droplet Monitoring**

![Worker Droplet Monitoring](images/screenshots/droplet_worker.png)

## 6. Application Features

### 6.1 User Authentication and Authorization

The application supports individual user accounts with Manager and Staff roles. Authentication restricts application access to authorized users, while role-based authorization controls which operations each user is permitted to perform. Managers have access to administrative operations, while Staff users primarily perform daily inventory management tasks.

### 6.2 Product Management

The application provides functionality for managing inventory products.

Product information includes attributes such as:

- Stock Keeping Unit (SKU)
- Product name
- Category
- Description
- Stock information

Products can be managed by the manager through the API, allowing users to maintain a centralized inventory catalogue.

### 6.3 Location Management

The system supports tracking inventory across multiple storage locations. Instead of maintaining only a single quantity for each product, inventory quantities are associated with individual locations. This allows users to determine where products are stored and transfer inventory between locations.

### 6.4 Stock Operations

The application supports several types of inventory operations:

| Operation | Description |
|---|---|
| Receive | Increase stock at a location |
| Issue | Remove stock from a location |
| Transfer | Move stock between locations |
| Correction | Adjust an incorrect inventory quantity |

Inventory operations are processed by the backend and recorded in PostgreSQL. Database transactions help prevent inconsistent inventory quantities during operations involving multiple database updates.

### 6.5 Stock Movement History

Stock movement history provides a record of inventory changes. Users can review previous operations to understand how inventory quantities have changed over time. Maintaining historical records improves accountability and helps identify inventory discrepancies.

### 6.6 Inventory Dashboard and Search

The inventory dashboard provides users with an overview of inventory information and stock availability. Search and filtering functionality helps users locate products and identify inventory items that require attention.

### 6.7 Real-Time Inventory Updates

Real-time communication is one of the advanced features implemented in the project. Socket.IO enables communication between the server and connected clients, while Redis supports notification distribution between application replicas. When inventory information changes, other connected users can receive notifications and retrieve the updated information without manually refreshing the page.

### 6.8 Security Enhancements

Security is the second major advanced feature of the project.

The system incorporates security mechanisms including:

- User authentication.
- Role-based access control.
- Password hashing.
- HTTPS communication.
- Docker Swarm secrets for production credentials.
- Internal networking for PostgreSQL and Redis.
- Backend authorization checks.

Production credentials are supplied through Docker Swarm secrets rather than being directly embedded in the deployment configuration.

### 6.9 Course Requirement Mapping

| Course Requirement | Project Implementation |
|---|---|
| Containerization | Docker application and supporting services |
| Local development | Docker Compose |
| Relational database | PostgreSQL |
| Persistent storage | DigitalOcean Block Storage Volume |
| Cloud deployment | DigitalOcean Droplets |
| Orchestration | Docker Swarm |
| Service replication | Two application replicas |
| Load balancing | Docker Swarm service load balancing |
| Monitoring | DigitalOcean metrics and application readiness checks |
| Advanced feature 1 | Socket.IO and Redis real-time updates |
| Advanced feature 2 | Authentication, authorization, HTTPS, and secrets |

## 7. User Guide

### 7.1 Accessing the Application

Open **https://147-182-144-178.sslip.io** in a web browser. Every page except the login page requires an account.

There is no self-registration. Accounts are created by an administrator (see [7.10](#710-creating-user-accounts-administrator)). Each account has one of two roles: Manager or Staff.

### 7.2 Logging In and Out

1. Enter your **Email** and **Password** and select **Login**.
2. After signing in, your name and role appear in the header, for example *Team Manager (manager)*.
3. Select **Logout** in the header to end your session.

Email addresses are not case-sensitive. A wrong password, an unknown email and a disabled account all show the same "incorrect" message. Sessions last 8 hours. After that, or if your account is disabled, the app returns you to the login page.

![Login page](images/screenshots/login.png)

### 7.3 Stock Dashboard

The **Stock Dashboard** at the top of the page shows two counts:

- **Low Stock:** product/location pairs whose quantity is above zero but at or below their reorder threshold.
- **Out of Stock:** pairs with a quantity of zero.

Select either count to show the matching items. Pairs with no threshold are never counted as low stock.

![Stock dashboard](images/screenshots/dashboard.png)

### 7.4 Viewing and Searching Inventory

The **Inventory** table lists the current quantity of each product at each location, with its product number (SKU), name and storage location.

- Type in **Search by product name or SKU** to filter as you type.
- Choose a location in the **Location** dropdown to show one location only, or **All Locations**.

![Inventory table with search and location filter](images/screenshots/inventory.png)

### 7.5 Stock Operations

Each operation has its own form. Choose a **Product** and **Location**, enter a **Quantity**, then submit. A message under the form confirms the change or explains why it was rejected.

| Form | What it does | Who |
|---|---|---|
| **Receive Stock** | Adds units at a location | Staff, Manager |
| **Issue Stock** | Removes units from a location | Staff, Manager |
| **Transfer Stock** | Moves units from one location (**From**) to another (**To**) in a single step | Staff, Manager |
| **Stock Correction** | Adjusts a count by a positive or negative amount (**Adjustment (+/−)**) and requires a **Reason** | Manager |

Each operation either completes fully or not at all. For example, a transfer always updates both locations together. An issue, transfer or negative correction that would take a quantity below zero is rejected with an error message, and no stock changes.

![Stock operation forms](images/screenshots/stock-operations.png)
![Rejected issue: insufficient stock](images/screenshots/insufficient-stock.png)

### 7.6 Reorder Thresholds (Manager)

1. In **Reorder Threshold**, choose a **Product** and **Location**.
2. Enter a **Threshold** and select **Save Threshold**. Leave the field blank to clear the threshold.

Setting a threshold keeps existing quantities unchanged and creates no movement history. If the product-location pair is not yet tracked, it creates a record with a quantity of zero. The threshold determines when positive stock counts as **Low Stock**; zero stock counts as **Out of Stock**.

![Reorder threshold form](images/screenshots/threshold.png)

### 7.7 Movement History

**Movement History**, at the bottom of the page, lists every stock change, newest first:

- time, product, location and operation
- the change in quantity and the balance after it
- the user who made it, and the reason (for corrections)

History is append-only: entries cannot be edited or deleted. A mistake is fixed with a new correction entry, so the full record is always kept. A transfer appears as two rows: one for the source location and one for the destination.

![Movement history](images/screenshots/history.png)

### 7.8 Real-Time Updates

Changes made by one user appear for every other signed-in user without refreshing the page. The dashboard, inventory table and movement history all update.

To see it:

1. Open the app in two browser windows, for example one normal window and one private window, and sign in to each.
2. Receive, issue or transfer stock in the first window.
3. Watch the quantity and history update in the second window.

The two windows can be served by different application replicas; the update still reaches both.

![Two browsers updating in real time](images/screenshots/realtime.gif)

### 7.9 Managing Products, Categories and Locations (Manager, API)

The web interface lists products and locations, but **does not include forms to create or edit them**. Managers do this through the REST API. Every request needs the session cookie from a manager login.

```bash
URL=https://147-182-144-178.sslip.io

# 1. Sign in as a manager and save the session cookie
curl -c cookies.txt -H 'Content-Type: application/json' \
  -d '{"email":"manager@example.com","password":"<password>"}' $URL/api/auth/login

# 2. Create a category, then a product in it (use the category id returned)
curl -b cookies.txt -H 'Content-Type: application/json' \
  -d '{"name":"Electronics"}' $URL/api/categories
curl -b cookies.txt -H 'Content-Type: application/json' \
  -d '{"sku":"A005","name":"Apple Watch","categoryId":"1","description":"44 mm"}' $URL/api/products

# 3. Create a location
curl -b cookies.txt -H 'Content-Type: application/json' \
  -d '{"name":"Ottawa Store","description":"Second retail location"}' $URL/api/locations
```

Refresh the page to see new products and locations in the Reorder Threshold dropdowns. The other stock-operation forms still use the fixed demo products and locations. A new product shows up in the Inventory table once it has stock or a threshold at a location.

| Task | Request |
|---|---|
| Edit a product / location | `PATCH /api/products/:id`, `PATCH /api/locations/:id` |
| Archive a product / location | `DELETE /api/products/:id`, `DELETE /api/locations/:id` (archived, not deleted, so history is kept) |

SKUs use letters and digits only and are case-sensitive. The full request and response formats are in [docs/api.md](docs/api.md#catalog).

### 7.10 Creating User Accounts (Administrator)

There is no sign-up page. An administrator creates accounts with the script in `backend/scripts/`, run inside a running application container:

```bash
docker exec -it <app-container> node scripts/create-user.js \
  --email staff@example.com --name "Store Staff" --role staff
```

`--role` defaults to `manager`. The script prints a generated password once; to choose one instead, set the `NEW_USER_PASSWORD` environment variable. See [backend/README.md](backend/README.md#creating-accounts) for details.

## 8. Development Guide

### 8.1 Prerequisites

The following software is required for local development:

- Git
- Docker Engine or Docker Desktop
- Docker Compose
- Node.js and npm, if running development scripts outside Docker

Docker must be running before starting the application.

### 8.2 Repository Structure

```text
ece1779-inventory-manager/
├── README.md
├── ai-session.md
├── compose.yaml
├── swarm.yaml
├── .env.example
├── .gitignore
├── backend/
├── frontend/
├── db/
├── nginx/
├── docs/
│   ├── api.md
│   ├── real-time-updates.md
│   ├── project-proposal.md
│   └── presentation/
│       └── Inventory_Manager.pptx
└── images/
    ├── architecture.png
    └── screenshots/
        ├── login.png
        ├── inventory.png
        └── ...
```

| Directory/File | Description |
|---|---|
| backend/ | Backend application and Dockerfile |
| frontend/ | React frontend source code |
| db/ | Database schema and migrations |
| nginx/ | Nginx configuration |
| docs/ | Additional project documentation |
| images/ | Documentation images and screenshots |
| compose.yaml | Local Docker Compose configuration |
| swarm.yaml | Production Docker Swarm configuration |
| .env.example | Environment configuration template |
| ai-session.md | AI interaction and verification record |

### 8.3 Clone the Repository

```bash
git clone https://github.com/YutaoF/ece1779-inventory-manager.git

cd ece1779-inventory-manager
```

### 8.4 Environment Configuration

Create a local environment configuration file using the provided template.

For Linux or macOS:

```bash
cp .env.example .env
```

For Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Open the copied `.env` file, replace the placeholder values for `POSTGRES_PASSWORD` and `SESSION_SECRET`, and save the file before starting the containers.

Configure the required environment variables in the `.env` file.

The main configuration variables include:

| Variable | Description |
|---|---|
| POSTGRES_USER | PostgreSQL username |
| POSTGRES_PASSWORD | PostgreSQL password |
| POSTGRES_DB | PostgreSQL database name |
| SESSION_SECRET | Secret used for session security |

The database connection URL and Redis connection URL are configured through Docker Compose.

Sensitive credentials should not be committed to GitHub.

### 8.5 Build and Start the Application

From the repository root, execute:

```bash
docker compose up -d --build
```

This builds the application image and starts the following services:

- Application
- PostgreSQL
- Redis
- Nginx

Verify that the containers are running:

```bash
docker compose ps
```

View logs for all services:

```bash
docker compose logs -f
```

### 8.6 Database Initialization and Accounts

PostgreSQL runs as a separate Docker container. Database schema and migration files are stored in the `db/` directory. The database must be initialized using the provided migration scripts before the application can be used.

From the repository root, copy the migration files into the database container:

```bash
docker compose cp db db:/tmp/db
```

Apply the database migrations:

```bash
docker compose exec db sh -c 'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB" -f /tmp/db/migrate.sql'
```

On a fresh database, the output should show migrations 001 and 002 being applied and end with `COMMIT`. Rerunning this command skips migrations that have already been applied.

Access the PostgreSQL container using:

```bash
docker compose exec db sh
```

Connect to PostgreSQL:

```bash
psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"
```

The following command can be used within PostgreSQL to inspect the available tables:

```sql
\dt
```

After inspecting the tables, enter `\q` to leave PostgreSQL, then `exit` to leave the container shell and return to your host terminal.

Create the initial Manager and Staff accounts from the repository root:

```bash
docker compose exec app node scripts/create-user.js --email manager@example.com --name "Test Manager" --role manager
docker compose exec app node scripts/create-user.js --email staff@example.com --name "Test Staff" --role staff
```

Each command prints a generated password once. Save it for logging in. Run these commands once for each new account.

Migrations do not create products, locations, or stock records, so the Inventory table and Movement History will initially be empty.

#### Initial Demo Data

The stock-operation forms currently use predefined product and location IDs. To test these forms on a fresh database, create the following demo records in the order shown:

| Record | ID | Name |
|---|---|---|
| Product | 1 | iPhone (A001) |
| Product | 2 | iPad (A002) |
| Product | 3 | MacBook Air (A003) |
| Product | 4 | AirPods (A004) |
| Location | 1 | Main Warehouse |
| Location | 2 | Toronto Store |

Run the following commands in Windows PowerShell from your host terminal. Use the same PowerShell session for all commands.

First, sign in using the Manager account created above. When prompted, enter its generated password:

```powershell
$credential = Get-Credential -UserName "manager@example.com" -Message "Enter the test manager password"

$loginBody = @{
    email = $credential.UserName
    password = $credential.GetNetworkCredential().Password
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:8080/api/auth/login" -Method Post -ContentType "application/json" -Body $loginBody -SessionVariable testSession
```

Create the category:

```powershell
$category = Invoke-RestMethod -Uri "http://localhost:8080/api/categories" -Method Post -ContentType "application/json" -Body '{"name":"Electronics"}' -WebSession $testSession
```

Create the demo products in order:

```powershell
$demoProducts = @(
    @{ sku = "A001"; name = "iPhone" }
    @{ sku = "A002"; name = "iPad" }
    @{ sku = "A003"; name = "MacBook Air" }
    @{ sku = "A004"; name = "AirPods" }
)

foreach ($product in $demoProducts) {
    $body = @{
        sku = $product.sku
        name = $product.name
        categoryId = [string]$category.category.id
    } | ConvertTo-Json

    $result = Invoke-RestMethod -Uri "http://localhost:8080/api/products" -Method Post -ContentType "application/json" -Body $body -WebSession $testSession
    $result.product
}
```

Create the demo locations in order:

```powershell
foreach ($locationName in @("Main Warehouse", "Toronto Store")) {
    $body = @{ name = $locationName } | ConvertTo-Json

    $result = Invoke-RestMethod -Uri "http://localhost:8080/api/locations" -Method Post -ContentType "application/json" -Body $body -WebSession $testSession
    $result.location
}
```

Run these commands once on a fresh database, and check that the product and location IDs match the table above.

To check that everything works, refresh the page and receive 10 iPhones at Main Warehouse using the Receive Stock form. You should see 10 in the Inventory table and a new Receive entry in Movement History.

### 8.7 Local Persistent Storage

Docker Compose defines two named volumes:

```yaml
volumes:
  postgres_data:
  redis_data:
```

The PostgreSQL volume stores database records independently of the database container.

Redis also uses a named volume and append-only persistence.

The volumes can be inspected using:

```bash
docker volume ls
```

Stopping the application using the following command preserves the named volumes:

```bash
docker compose down
```

Restart the application:

```bash
docker compose up -d
```

Log in again and verify that previously created accounts, inventory quantities, and movement history are still available.

**Warning:** Running `docker compose down -v` removes the associated named volumes and may permanently delete local database records.


### 8.8 Accessing the Local Application

Once the containers are running and the database has been initialized, the application can be accessed at:

```text
http://localhost:8080
```

Nginx receives requests on port 8080 and forwards them to the application service running internally on port 3000.

### 8.9 Local Testing and Verification

The following checks can be performed to verify the local application.

#### Container Status

```bash
docker compose ps
```

Verify that all required containers are running.

#### Application Readiness

```bash
curl -i http://localhost:8080/readyz
```

A successful readiness response indicates that the application is ready to receive requests.

For Windows PowerShell:

```powershell
curl.exe -i http://localhost:8080/readyz
```

After the database migrations have completed, the endpoint should return HTTP `200 OK` with the following response:

```json
{"status":"ready","schemaVersion":2}
```

#### PostgreSQL Connectivity

```bash
docker compose exec db sh -c 'pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

#### Redis Connectivity

```bash
docker compose exec redis redis-cli ping
```

Expected response:

```text
PONG
```

## 9. Deployment Information

### 9.1 Live Application

**Application URL:** https://147-182-144-178.sslip.io

**Cloud Provider:** DigitalOcean

**Orchestration Platform:** Docker Swarm

**Application Registry:** DigitalOcean Container Registry

### 9.2 Cloud Infrastructure

The production deployment consists of two DigitalOcean Droplets connected through a private network.

| Component | Responsibility |
|---|---|
| Manager Droplet | Swarm cluster management and service scheduling |
| Worker Droplet | Additional container execution resources |
| Block Storage Volume | Persistent PostgreSQL storage |
| Container Registry | Storage and distribution of application images |
| Docker Overlay Network | Communication between distributed services |

## 10. AI Assistance & Verification

We used AI to explore architectural choices, responsibilities and business logic of backend APIs, database schema improvements and security loopholes, and assist with testing and debugging.

One limitation in the AI-generated recommended logic of backend APIs was found in the stock operation "Reorder thresholds". The suggested configuration was that manager could only set configure reorder thresholds after stock had been received. During user testing, we found this restriction counterintuitive because managers may want to set reorder thresholds when planning what to stock. Instead of following the suggested guideline, we decided to have the backend to support setting thresholds before the first delivery, which better reflects how they plan and manage inventory.

We verified correctness through PostgreSQL integration tests, concurrency and rollback tests, cross-replica communication tests, and manual inspection of API responses and application logs.


Additional examples of AI assistance, limitations, and technical verification are documented in [ai-session.md](ai-session.md).

## 11. Individual Contributions

### 11.1 Pete Chen — Database and Inventory Operations

- **Database design and migrations** — Designed the PostgreSQL database schema and implemented versioned migrations, relational constraints, indexes, and append-only stock movement history to maintain data integrity.
- **Stock operations** — Implemented receiving, issuing, transferring, and correcting stock. Used database transactions, row-level locking, and request deduplication to prevent inconsistent balances, negative inventory, and duplicate stock changes.
- **Backend API design and implementation** — Developed APIs for product, category, and location management, inventory searches, movement history, low-stock monitoring, and reorder threshold configuration.
- **Real-time communication and security** — Contributed to integrating Socket.IO with Redis for cross-replica inventory updates. Helped with WebSocket origin validation, session verification, and automatic inventory refresh after reconnection.
- **Testing and verification** — Developed PostgreSQL integration tests covering concurrent stock operations, transaction rollbacks, permission enforcement, request retries, and cross-replica notifications.
- **Documentation** — Documented the database schema, stock operation business logic, API request and response contracts, and real-time update mechanisms to support frontend integration.

### 11.2 Justin Zhang — Backend Foundation, Authentication and Integration

- **Backend foundation:** Created the Express backend skeleton that the other features build on: configuration loading with support for Docker Swarm secret files (`NAME_FILE`), the shared PostgreSQL connection pool, structured JSON request logging with request IDs, a consistent JSON error format, and graceful shutdown on `SIGTERM` for rolling updates.
- **Health checks:** Implemented `/healthz` (liveness) and `/readyz` (readiness), which reports whether PostgreSQL is reachable and migrated to the required schema version.
- **Authentication:** Implemented login, logout and current-user endpoints with scrypt password hashing, case-insensitive email lookup, a single response for all failed logins (to prevent account enumeration), and session regeneration on login (to prevent session fixation). Wrote the `create-user.js` script used to create the first manager account. Made `SESSION_SECRET` mandatory in production so all replicas sign sessions with the same secret.
- **Integration and testing:** Merged the backend, stock-operation and Docker Compose branches into one working build, fixed the tests that broke during the merge, and verified the result against PostgreSQL running in Docker. Wrote unit and database-backed tests for configuration, health checks, error handling, password hashing and authentication, including a test that a session created on one replica is accepted by another.
- **Documentation:** API conventions (`docs/api.md`) and the backend setup and runtime guide (`backend/README.md`) that the frontend and deployment work were built against.

### 11.3 Yutao Fu — Frontend and Real-Time Communication


- **Frontend development:** Built the React interface for login and logout, the stock dashboard, inventory table, stock operations, reorder thresholds, and movement history. Organized the page into clear sections and adjusted the styling, spacing, and tables to make the information easier to read. Added dashboard counts and expandable details so users could quickly check low-stock and out-of-stock items.
- **API integration and user feedback:** Connected the frontend forms to the backend APIs for receiving, issuing, transferring, and correcting stock. Added confirmation and error messages so users could understand the result of each action, including rejected operations when there was not enough stock. 
- **Search and permissions:** Added search by product name or SKU and filtering by location to help users find inventory records. Used the signed-in user's role to show stock correction and threshold controls only to managers, while keeping daily stock operations available to both managers and staff.
- **Real-time updates:** Helped connect real-time notifications to the frontend so changes triggered fresh API requests and updated the inventory table, dashboard counts, and movement history. Tested the workflow across separate browser sessions to check that another user's changes appeared without a manual refresh.
- **Documentation:** Validated the existing local Docker Compose setup using a fresh repository clone and separate Docker volumes. Checked database migrations, manager and staff account creation, demo-data setup, and stock receipt. Recreated the containers and confirmed that accounts, stock quantities, and movement history were still available. Added the missing setup steps and Windows PowerShell commands to the Development Guide based on the test results.

### 11.4 Zavi Jawaid — Containerization and Cloud Deployment

- **Docker containerization:** Configured the Docker-based deployment environment for the application, including the backend, PostgreSQL, Redis, and Nginx services. Configured Docker Compose for local development and integration testing.
- **Cloud infrastructure and deployment:** Provisioned two DigitalOcean Droplets and configured a Docker Swarm cluster consisting of a manager and worker node. Created the Swarm deployment configuration and deployed two application replicas to support scalability and service availability. Configured the DigitalOcean Container Registry for storing and distributing application images across the cluster.
- **Reverse proxy and HTTPS:** Configured Nginx as a reverse proxy to route incoming requests to the application service. Configured HTTPS and the necessary forwarding headers to support secure communication and resolve authentication session issues in the production environment.
- **Persistent storage and database setup:** Provisioned and attached a DigitalOcean Volume to provide persistent storage for PostgreSQL. Executed database migrations in the cloud environment and verified that application data persisted across container restarts.
- **Deployment testing and monitoring:** Verified application accessibility, service readiness, replica status, and database persistence. Troubleshot container registry authentication, service deployment, and database connectivity issues. Used DigitalOcean's monitoring dashboard to observe resource utilization across both Droplets.
- **Documentation:** Documented the cloud infrastructure, Docker Swarm architecture, deployment process, and monitoring setup in the project README.

### 11.5 Shared Contributions

All team members contributed to application integration, debugging, project coordination, testing, presentation preparation, and final project documentation.

## 12. Lessons Learned and Concluding Remarks

### Lessons Learned

**One source of truth.** Making PostgreSQL the only place quantities live simplified almost every other design decision. Real-time events carry no data, so a missed or duplicated notification can only cause an extra refresh and never a wrong number. Login sessions are stored in PostgreSQL too, so any replica can serve any user and adding replicas required no application changes.

**Let the database enforce correctness.** Stock changes run in a transaction that locks the affected inventory rows, a `CHECK` constraint rejects negative quantities, and history is append only. Because these rules live in the database rather than in the application code, they hold regardless of how many replicas are running or how many users perform actions at once.

**Agree on contracts before writing code.** Writing down the API conventions, error format and container runtime contract early let the four of us work in parallel on separate branches. Integration still surfaced problems that only appear when everyone's code runs together, such as a test helper importing a function that the merged code no longer exported. Running the full test suite on the integrated branch before merging into `main` caught these bugs before they could affect deployment.

**Production is not development.** Several issues appeared only in the deployed environment. Session cookies are marked `Secure` in production, so login would unknowingly fail until the site was served over HTTPS and the proxy forwarded the original protocol. The database also had to be pinned to the node with its Volume attached, and credentials had to come from Swarm secrets rather than environment files.

### Limitations and Future Work

PostgreSQL runs as a single instance, so the database node, the Swarm manager and the gateway remain single points of failure; our high-availability claims apply to the application level only. With more time, we would add scheduled `pg_dump` backups to DigitalOcean Spaces with a tested restore, and a GitHub Actions pipeline that runs the tests and builds the image on every pull request.

### Concluding Remarks

We set out to replace a shared spreadsheet with a small system people can trust. The result is a replicated, monitored service on DigitalOcean whose stock counts stay correct under concurrent use, whose data survives container restarts and redeployments, and whose changes reach every user in real time. The main takeaway for our team is that cloud-native design is less about any single tool than about deciding where state lives and making every other component disposable around it.

## 13. Video Demo

The following video demonstrates the application functionality, inventory management workflows, cloud deployment, persistent storage, and Docker Swarm orchestration.

**Video Demo URL:** [Watch Project Demo](video/Project_Demo_Video.mp4)

## 14. References

- [ECE1779 Course Project Guidelines](https://www.eecg.utoronto.ca/~cying/courses/ece1779-cloud/project/handout/)
- [Docker Documentation](https://docs.docker.com/)
- [Docker Swarm Documentation](https://docs.docker.com/engine/swarm/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [DigitalOcean Documentation](https://docs.digitalocean.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Redis Documentation](https://redis.io/docs/)
- [Socket.IO Documentation](https://socket.io/docs/v4/)
- [Nginx Documentation](https://nginx.org/en/docs/)
