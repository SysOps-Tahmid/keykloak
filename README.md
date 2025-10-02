# Full Observability & Auth Stack with Docker Compose

This repository contains a Docker Compose setup to quickly deploy a complete stack featuring:

* **Keycloak**: For robust Identity and Access Management (IAM) and Single Sign-On (SSO).
* **PostgreSQL**: As the backend database for Keycloak.
* **Grafana**: For data visualization and monitoring, secured with Keycloak SSO.
* **pgAdmin**: A web-based administration tool for the PostgreSQL database.

The core of this project is to demonstrate how to secure Grafana with an external OAuth 2.0 provider (Keycloak), enabling centralized user management and role mapping.

[Image of a diagram showing Keycloak, Grafana, and PostgreSQL logos connected]

---

## ✨ Features

* **Single Command Setup**: Launch the entire stack with one `docker-compose` command.
* **Persistent Data**: Uses Docker volumes to ensure your data and configurations are saved across container restarts.
* **SSO Integration**: Pre-configured Grafana to use Keycloak for authentication.
* **Dynamic Role Mapping**: Automatically maps Keycloak roles (`grafana-admin`, `grafana-editor`) to Grafana roles (Admin, Editor, Viewer).
* **Scalable Architecture**: All components run in their own containers and communicate over a dedicated bridge network.

---

## 🔧 Prerequisites

Before you begin, ensure you have the following installed:
* [Docker](https://docs.docker.com/get-docker/)
* [Docker Compose](https://docs.docker.com/compose/install/) (v1.29.0+ or v2.x)

---

## 🚀 Getting Started

### 1. Project Structure

Organize your project files as follows to match the compose configurations:

```
keycloak-grafana-stack/
├── docker-compose.yml         # Main file for Keycloak & PostgreSQL
├── grafana/
│   └── docker-compose.yml     # Grafana service configuration
├── pgadmin/
│   └── docker-compose.yml     # pgAdmin service configuration
└── .env                       # Environment variables for configuration
```

### 2. Configure Your Environment

Create a `.env` file in the project's root directory. This file will store all your secrets and configuration variables. **Do not commit this file to Git.**

```env
# General
HOST_IP=172.16.100.24 # IMPORTANT: Change this to your host machine's IP address

# PostgreSQL Configuration
POSTGRES_VERSION=15
POSTGRES_DB=keycloak
POSTGRES_USER=keycloak
POSTGRES_PASSWORD=your_strong_postgres_password

# Keycloak Configuration
KEYCLOAK_VERSION=22.0
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=your_strong_admin_password

# Grafana Client Secret (Generate one in Keycloak)
# Example Secret: gj7DUoaYBNwHGHrWsqsXTQnkrccmQvS3
GRAFANA_CLIENT_SECRET=your_keycloak_grafana_client_secret
```

### 3. Launch the Stack

Run the following command from the root of your project directory. It uses the `-f` flag to combine all three compose files.

```bash
docker-compose -f docker-compose.yml -f grafana/docker-compose.yml -f pgadmin/docker-compose.yml up -d
```

This command will:
1.  Create the `keycloak-grafana-stack_keycloak_network` bridge network.
2.  Start the PostgreSQL, Keycloak, Grafana, and pgAdmin containers in the background.

---

## ⚙️ Post-Deployment: Keycloak Configuration for Grafana

After the stack is running, you need to configure Keycloak to recognize Grafana as a client application.

1.  **Login to Keycloak**:
    * Go to `http://<YOUR_HOST_IP>:8080`.
    * Log in to the `master` realm using the `KEYCLOAK_ADMIN` and `KEYCLOAK_ADMIN_PASSWORD` you set in the `.env` file.

2.  **Create a New Client**:
    * Navigate to **Clients** from the left menu and click **Create client**.
    * **Client ID**: `grafana` (must match the `GF_AUTH_GENERIC_OAUTH_CLIENT_ID` in `grafana/docker-compose.yml`).
    * Click **Next**.

3.  **Configure Client Settings**:
    * Ensure **Client authentication** is turned **ON**.
    * Set **Valid Redirect URIs** to `http://<YOUR_HOST_IP>:3000/login/generic_oauth`. This is where Keycloak will send users after they log in.
    * Click **Save**.

4.  **Get the Client Secret**:
    * After saving, a new **Credentials** tab will appear.
    * Copy the **Client secret**.
    * Paste this value into your `.env` file for the `GRAFANA_CLIENT_SECRET` variable and restart Grafana: `docker-compose -f grafana/docker-compose.yml restart`.

5.  **Create Client Roles**:
    * Go to the **Roles** tab for the `grafana` client.
    * Create two roles: `grafana-admin` and `grafana-editor`. These roles will be used for mapping permissions.

6.  **Create a User and Assign Roles**:
    * Navigate to **Users** and create a new user.
    * Set a password for the user in their **Credentials** tab.
    * In the user's **Role mapping** tab, assign them one of the roles you created (e.g., `grafana-admin`).

You are now ready to log in to Grafana!

---

## 🌐 Accessing Services

| Service    | URL                               | Credentials                                   |
| :--------- | :-------------------------------- | :-------------------------------------------- |
| **Keycloak** | `http://<YOUR_HOST_IP>:8080`      | `KEYCLOAK_ADMIN` / `KEYCLOAK_ADMIN_PASSWORD`  |
| **Grafana** | `http://<YOUR_HOST_IP>:3000`      | Click "Sign in with DockerTest" (uses Keycloak) |
| **pgAdmin** | `http://<YOUR_HOST_IP>:5050`      | `admin@pgadmin.dev` / `admin`                 |

---

## 🛑
