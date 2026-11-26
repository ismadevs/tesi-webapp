# SLICES-RI Web Orchestration Platform

A web-based, declarative orchestration prototype developed for a Bachelor's thesis in Computer Engineering at the **University of Bologna**.

The platform provides a guided interface for composing, deploying, and managing experiments on the **SLICES-RI Basic Infrastructure**. Its central design choice is to preserve experiment specifications independently of the temporary compute resources created on SLICES-RI, enabling configurations to be inspected, duplicated, and exported for later reuse.

> **Scope:** This project integrates with SLICES-RI's **Basic Infrastructure CLI**. It is not an implementation of, or a frontend directly connected to, the **Cloud Continuum Blueprint (CCBP)**. The two share broader goals such as automation, reproducibility, and simpler experiment management.
>
> **Status:** Research/academic prototype for **local development and controlled demonstrations**; not production-ready or hardened for exposure to the public Internet.

## Features

- Guided creation and editing of experiment and resource specifications before provisioning.
- Resource configuration with a local catalog of supported infrastructure sites, hardware flavors, and operating-system images.
- Persistent JSON contracts separating **desired state (`spec`)** from **observed remote state (`remote`)**.
- Explicit **deploy** action: saving a draft does not create remote resources.
- Asynchronous orchestration through the SLICES-RI CLI, with provisioning-state tracking.
- Overview of experiment/resource status, expiry, and connection information.
- Experiment duplication, JSON specification export, resource release, and experiment lifetime extension.
- Browser-based login through Keycloak.

## Technology stack

| Area | Technologies |
| --- | --- |
| Web interface | React 19, Vite 8, React Router 7, Tailwind CSS 4 |
| Authentication | Keycloak (`keycloak-js`), JWT middleware (`express-jwt`, `jwks-rsa`) |
| REST backend | Node.js, Express 5 |
| Persistence | Apache CouchDB (JSON documents and indexed views) |
| Orchestration | Node.js background controller invoking the SLICES-RI CLI via `execFile` |
| Development environment | Docker Compose (CouchDB, Keycloak, and Vite frontend) |

## Architecture

```text
Researcher / browser
       |
       | login / SSO
       +--------------------> Keycloak
       |
       v
React + Vite frontend
       |
       | HTTP / JSON
       v
Node.js + Express backend
       |                  |
       | REST services    | background controller
       |                  | (polls pending contracts)
       +-------> CouchDB <+
                           |
                           | invokes SLICES CLI
                           v
                    SLICES-RI Basic Infrastructure
```

The frontend communicates with the REST services, which validate and persist contract documents in CouchDB. The orchestration controller runs within the backend process: it periodically checks the database for requested operations and calls the existing SLICES CLI. The frontend and controller **do not call one another directly**; coordination happens through persisted contract state.

For resource creation, the controller selects a strategy based on the experiment: a single JSON resource specification can provision multiple resources when no public IPv4 address is requested; if one or more resources require a public IPv4 address, the controller uses individual CLI commands instead.

**Current scope of the catalog:** `tesi-backend/src/models/catalog.js` contains a manually captured snapshot of SLICES Basic Infrastructure choices (dated **2026-08-02**), currently covering VM and bare-metal resources at a Ghent, Belgium site. The catalog is not refreshed automatically and may differ from the live service.

## Repository structure

```text
.
├── tesi-frontend/
│   ├── src/
│   │   ├── pages/             # Experiments, Resources, Deploy, etc.
│   │   ├── components/        # Shared UI and protected routes
│   │   └── services/keycloak.js
│   └── vite.config.js
├── tesi-backend/
│   ├── server.js              # REST server and orchestrator startup
│   ├── setup-views.js         # CouchDB design documents / indexes
│   ├── seed-benchmark.js      # Experimental data seeding (optional)
│   └── src/
│       ├── routes/
│       ├── controllers/
│       ├── models/
│       ├── middlewares/
│       └── services/           # CouchDB, orchestration, SLICES CLI adapter
└── tesi-docker/
    ├── docker-compose.yml
    └── tesi-theme/            # Custom Keycloak login theme
```

## Local development setup

### Prerequisites

- **Node.js 22** and npm for the backend; Docker Engine/Desktop with the Docker Compose plugin.
- A Docker-capable development machine with ports `3000`, `5173`, `5984`, and `8080` available.
- For **real provisioning only**: a registered and approved **SLICES-RI account**, membership in an authorized SLICES-RI **project**, and a working installation of the **SLICES CLI**. The account used to authenticate to SLICES-RI is **not** the Keycloak account used to log in to this web application. See [SLICES account registration](https://doc.slices-ri.eu/SupportingServices/getanaccount.html) and the [CLI guide](https://doc.slices-ri.eu/SupportingServices/slicescli.html).

The following instructions reflect the source code in this repository. They are **not a tested one-command installer**: a Keycloak realm must be configured manually, and the backend runs on the host rather than in Docker Compose.

### 1. Start the development services

From the repository root:

```bash
cd tesi-docker
docker compose up -d
```

This Compose file starts **CouchDB**, **Keycloak**, and the **Vite frontend**. It does **not** start the Express backend. The frontend is served at `http://localhost:5173`, CouchDB at `http://localhost:5984`, and Keycloak at `http://localhost:8080`.

**Development-only credentials:** The original Compose configuration uses `admin/admin` and Keycloak's `start-dev` mode. These values are retained to document the working local prototype. **Do not reuse them for real accounts or expose the running services to the public Internet.** Making the source repository public does not itself publish the running application.

### 2. Initialize CouchDB

Open CouchDB's administration interface at `http://localhost:5984/_utils` and create a database named **`orchestrator`**. The database name may be changed through `COUCHDB_DB` if your environment is configured accordingly.

Create or keep a local `tesi-backend/.env` with the connection settings `COUCHDB_URL`, `COUCHDB_USER`, `COUCHDB_PASSWORD`, and `COUCHDB_DB`. Use credentials consistent with the local CouchDB container. **Do not commit this file**, even when keeping the development-only passwords in `docker-compose.yml`.

### 3. Configure Keycloak

The frontend is currently configured with these fixed values in `tesi-frontend/src/services/keycloak.js`:

| Setting | Required local value |
| --- | --- |
| Keycloak URL | `http://localhost:8080` |
| Realm | `tesi-realm` |
| Browser client | `tesi-frontend-client` |

Create the realm and a **public browser client** in Keycloak, enable a normal browser sign-in flow, and allow redirect URIs such as `http://localhost:5173/*` and the origin `http://localhost:5173`. Create a test user. The source archive **does not contain a reusable realm export**, so this configuration must be created or imported separately.

The repository also includes a custom theme under `tesi-docker/tesi-theme`. Apply it in the Keycloak realm if you want to reproduce the project's login appearance.

### 4. Register and authenticate with SLICES-RI (required for live deployment)

**Keycloak sign-in and SLICES-RI access are two separate authentication steps:**

- **Keycloak** (`tesi-realm` / `tesi-frontend-client`) signs a user in to the React web interface.
- **SLICES-RI** is accessed by the **backend's CLI process**, using the SLICES credentials and active project configured on the backend host. A Keycloak user is **not automatically** authenticated to SLICES-RI, and the application does not delegate each browser user's SLICES account to the CLI.

To provision real VMs or bare-metal resources, first [create a SLICES-RI account](https://doc.slices-ri.eu/SupportingServices/getanaccount.html) through the [SLICES Portal](https://portal.slices-ri.eu/), join an existing project or request a new project, and wait for the required approval. You must be authorized to use the chosen project.

Install the [SLICES CLI](https://doc.slices-ri.eu/SupportingServices/slicescli.html) **on the computer where the Node.js backend runs**. If it is installed in a Python virtual environment, activate that environment **in the terminal used to start the backend** (the following path is an example of the author's setup):

```bash
source ~/slices-venv/bin/activate

# Authenticate with your SLICES-RI account (browser authorization flow)
slices auth login

# Check accessible projects and select the target project
slices project list
slices project use tesi-unibo
slices project show
```

**`tesi-unibo` is the project used for this thesis.** It is an example of a project to which the author had access, **not** a project available to every person cloning this repository. Replace it with the name of a project you are authorized to use. The CLI stores its login state under `~/.slices/auth.json`; this credential file must never be committed or shared.

The backend invokes the CLI through `tesi-backend/src/services/slicesService.js` using `execFile`. It expects the `slices` executable on the backend process `PATH`; alternatively, set `SLICES_CLI` to the executable path. The current CLI session and selected project, **not** the browser's Keycloak session, determine where real resources are provisioned.

**Project-name references in the source:**

| File | Purpose |
| --- | --- |
| `tesi-backend/src/services/slicesService.js` | Documents `slices auth login` and `slices project use tesi-unibo`; executes the CLI |
| `tesi-backend/src/services/orchestrator.js` | Stores the project name in experiment metadata (`SLICES_PROJECT`, default `tesi-unibo`) |
| `tesi-backend/src/services/experimentService.js` | Writes the originating project to exported JSON metadata (`SLICES_PROJECT`, default `tesi-unibo`) |
| `tesi-frontend/src/pages/HomePage.jsx` | Displays `tesi-unibo` as a fixed label on the dashboard |

**Important:** Changing the `SLICES_PROJECT` environment variable only changes metadata generated by the backend; **it does not run `slices project use` and does not change the active CLI project**. If you use another SLICES project, select it in the CLI and update the static dashboard label and relevant metadata so the application displays consistent information.

Creating or editing local experiment drafts does **not** require a live SLICES connection. The SLICES CLI setup becomes mandatory when performing operations such as **Deploy**, extending an active experiment, or releasing remote resources.

### 5. Set up and start the backend

In the same terminal in which you activated the SLICES virtual environment (if applicable), from the repository root:

```bash
cd tesi-backend
npm ci
node --env-file=.env setup-views.js
node --env-file=.env server.js
```

`setup-views.js` installs the CouchDB design documents needed for indexed queries and orchestration. The backend defaults to `http://localhost:3000`; `GET /api/status` is a basic health-check endpoint.

**Why `--env-file`?** Some database configuration is read when backend modules are imported. Loading the environment into Node **before** module evaluation avoids relying on the code's fallback CouchDB credentials. With Node.js 22 this flag is available.

Alternatively, after ensuring variables are exported in the shell, use `npm run dev` for automatic restart via Nodemon. The backend itself is **not** started by Docker Compose in this repository.

### 6. Open the application

Navigate to **`http://localhost:5173`**, authenticate via Keycloak, and use the Experiments, Resources, and Deploy sections. The frontend makes API calls to `http://localhost:3000/api`; the application's URLs currently assume local development on these fixed ports.

## Main REST API groups

- `GET/POST /api/experiments` — list and create experiments.
- `GET/PUT/DELETE /api/experiments/:id` — inspect, modify, or remove drafts.
- `POST /api/experiments/:id/deploy` — request asynchronous provisioning.
- `POST /api/experiments/:id/duplicate` — duplicate a specification without provisioning.
- `GET /api/experiments/:id/export` — export the desired specification as JSON.
- `POST /api/experiments/:id/extend` and `/destroy` — remote lifecycle operations.
- `GET/POST /api/resources` and `GET /api/resources/catalog` — resource management and catalog.

## Known limitations and security notes

This is an academic proof of concept rather than a production deployment:

- **Backend authorization is incomplete:** Keycloak currently controls browser sign-in and protected React routes, but the main `/api/experiments` and `/api/resources` routers are **not** wrapped in `checkJwt` middleware. Only the example `/api/protected-data` endpoint demonstrates backend JWT verification. Do **not** expose the API to untrusted networks without adding authentication/authorization to operational endpoints and supplying tokens in frontend requests.
- Docker Compose starts the frontend, CouchDB, and Keycloak, **not the backend**. Several service URLs and Keycloak values are hardcoded for localhost.
- The SLICES CLI uses the identity/project already configured **for the backend process**, not a separate SLICES identity delegated from each web user.
- The SLICES Basic Infrastructure catalog is currently a **local snapshot**, not live discovery.
- Listings do not yet implement **pagination**; querying all experiments incurs increasing response sizes.
- The controller polls CouchDB and the remote service rather than using event notifications. A single-process controller is assumed; additional coordination would be needed for multiple backend instances.
- No comprehensive real-user usability evaluation has been conducted.

## Experimental evaluation

The thesis includes experiments on frontend loading performance, CouchDB view-query latency, backend throughput, and remote resource provisioning. The raw local benchmark notes and the optional `seed-benchmark.js` script are provided for research context. **Do not run the seed script against a database containing valuable experiments.**

## Academic context

**Thesis:** *Piattaforme Web per Orchestrazione Dichiarativa di Risorse Cloud in SLICES-RI*  
**Degree:** Bachelor's in Computer Engineering, Alma Mater Studiorum — University of Bologna  
**Author:** Ismaile Maataoui  
**Supervisor:** Prof. Paolo Bellavista  
**Co-supervisor:** Dott. Andrea Sabbioni  
**Academic year:** 2025/2026

This repository documents research carried out as part of the degree project. The authorship and academic description do not imply that the project is an official SLICES-RI service.
