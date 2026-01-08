# 🧠 Pre-Sales Estimation Tool

The **Pre-Sales Estimation Tool** is an AI-powered platform designed to assist pre-sales and engineering teams in generating consistent, repeatable, and accurate effort estimations for software projects. It streamlines the estimation workflow and ensures institutional knowledge is preserved and reused.

---

## 🏗 System Architecture

The project follows a microservices architecture, fully containerized with Docker:

- **Frontend**: A modern React application built with Vite, providing an intuitive interface for users to manage and view estimations.
- **Backend (NestJS)**: The core service managing the business logic, estimation sessions, and interfacing with LLM providers.

---

## 🛠 Tech Stack

- **Frontend**: React, Vite, CSS
- **Backend**: NestJS, TypeScript
- **Infrastructure**: Docker, Docker Compose

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed:

- **Docker** (>= 20.10)
- **Docker Compose** (>= 1.29)
- **Git**

### Installation & Setup

1.  **Clone the Repository**:
    ```bash
    git clone <repository-url>
    cd esimation_deploy
    ```

2.  **Configure Environment Variables**:
    Copy the example environment file and fill in your credentials:
    ```bash
    cp .env.example .env
    ```
    Edit `.env` and provide your `OPENAI_API_KEY`.

3.  **Launch the Application**:
    Use Docker Compose to build and start all services:
    ```bash
    docker compose up --build
    ```

4.  **Access the Tool**:
    - **Frontend**: [http://localhost:5173](http://localhost:5173)
    - **Backend API**: [http://localhost:3000](http://localhost:3000)

---

## ⚙️ Environment Variables

The application relies on the following environment variables defined in `.env`:

| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `OPENAI_API_KEY` | Your OpenAI API Key for LLM processing. | `sk-...` |
| `OPENAI_MODEL` | The OpenAI model to use. | `gpt-4o-mini` |
| `CORS_ORIGINS` | Allowed origins for cross-origin requests. | `http://localhost:5173,http://localhost:3000` |
| `VITE_API_BASE_URL` | The API base URL for the frontend. | `http://localhost:3000` |

---

## 📂 Project Structure

```text
.
├── docker-compose.yml     # Service orchestration
├── .env.example           # Template for environment variables
├── README.md              # Project documentation
```

> [!IMPORTANT]
> This deployment repository expects the source code for `backend` and `frontend` to be located in a sibling directory named `../estimator (copy)/` as defined in the `docker-compose.yml` build contexts.

---