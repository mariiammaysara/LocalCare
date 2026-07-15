<div align="center">
  <h1>LocalCare</h1>
  <p><strong>Private Local Healthcare AI Assistant</strong></p>
  <img src="/branding/logo.svg" width="120" alt="LocalCare Logo" />
</div>

<br />

LocalCare is a privacy-first, self-hosted healthcare AI assistant built by transforming [Open WebUI](https://github.com/open-webui/open-webui) into a production-ready platform with local LLM inference, Retrieval-Augmented Generation (RAG), PostgreSQL vector search, and Docker-based deployment.

---

## Table of Contents

* [Tech Stack](#tech-stack)
* [Why LocalCare?](#why-localcare)
* [System Architecture](#system-architecture)
* [Case Study: Developing LocalCare](#case-study-developing-localcare)
  * [The Problem](#the-problem)
  * [The Solution](#the-solution)
  * [My Contributions](#my-contributions)
  * [Key Features](#key-features)
  * [What I Learned](#what-i-learned)
  * [Business Impact](#business-impact)
  * [Demo](#demo)
* [Getting Started](#getting-started)
  * [Pathway A: For Users (Production Stack)](#pathway-a-for-users-running-the-production-stack)
  * [Pathway B: For AI Engineers (Development)](#pathway-b-for-ai-engineers-building--developing)
* [Configuration](#configuration)
* [Contributing](#contributing)
* [License](#license)

---

## Tech Stack

* **Frontend:** Svelte, Tailwind CSS v4

* **Backend:** FastAPI, Python

* **Inference Engine:** Ollama (running medgemma)

* **Database & Vector Search:** PostgreSQL, pgvector extension

* **Deployment:** Docker, Docker Compose

---

## Why LocalCare?

| Requirement | Cloud AI | LocalCare |
| :--- | :--- | :--- |
| **Network Connection** | Required | ✅ Offline |
| **Data Privacy** | Data leaves the organization | ✅ 100% On-Premise |
| **Running Costs** | Monthly API usage fees | ✅ Zero ongoing costs |
| **Custom Branding** | Limited / Paid | ✅ Fully customizable |
| **Local RAG Search** | Requires third-party cloud | ✅ Built-in local search |

---

## System Architecture

The following diagram illustrates the offline request processing pipeline of LocalCare:

```mermaid
graph TD
    User([User Request]) --> UI[LocalCare UI]
    UI --> Backend[LocalCare Backend]
    Backend --> RAG{Local RAG Enabled?}
    RAG -- Yes --> Embed[Generate Embedding using sentence-transformers/all-MiniLM-L6-v2]
    Embed --> VectorDB[(PostgreSQL + pgvector)]
    VectorDB --> Context[Retrieve Context Documents]
    Context --> SystemPrompt[Combine Query + Context + System Prompt]
    RAG -- No --> SystemPrompt
    SystemPrompt --> Ollama[Local Ollama Server]
    Ollama --> MedGemma[medgemma Model]
    MedGemma --> Response[Local Response Generation]
    Response --> UI
```

---

# Case Study: Developing LocalCare

## The Problem
Healthcare organizations increasingly want to use AI for clinical assistance. However, they face key challenges:
1. **Data Privacy:** Cloud-hosted models send sensitive patient data to external servers, making regulatory compliance (such as HIPAA and GDPR) more challenging.
2. **Infrastructure Costs:** Paying for monthly cloud API usage is expensive at scale.
3. **Lack of Specialization:** Standard AI interfaces lack medical branding and optimized layouts for healthcare workers during long shifts.

---

## The Solution
I built LocalCare by transforming Open WebUI into a fully branded offline healthcare assistant:
* **Local Inference:** Integrated the medgemma model via Ollama for offline processing.

* **Medical Theme:** Customized the interface with a dark background (#0a0b0f) to reduce eye strain, and a modern medical violet accent (#7c6af7).

* **Vector Database:** Configured PostgreSQL with the pgvector extension to replace SQLite, enabling fast local document search (Local RAG).

---

## My Contributions

* **Database Migration:** Replaced the default SQLite database backend with PostgreSQL and pgvector for scalable production use.

* **Inference Pipeline:** Integrated the specialized medgemma model through local Ollama servers.

* **RAG Implementation:** Engineered a fully local Retrieval-Augmented Generation (RAG) pipeline using local text embeddings.

* **UI Rebranding:** Redesigned the user interface with medical-focused dark theme branding and colors.

* **Deployment Infrastructure:** Engineered the multi-container Docker Compose setup for simple on-premise installation.

* **Application Customization:** Customized default prompts, model name aliasing, logos, and favicons.

---

## Key Features

* ✅ **Offline LLM Inference:** Run queries without internet connectivity.

* ✅ **Medical Information Assistant:** Access domain-specific medical advice powered by medgemma.

* ✅ **Local Document Search (RAG):** Upload and search medical documents locally.

* ✅ **Healthcare-Focused UI:** Dark theme designed for hospital environments.

* ✅ **White-Label Branding:** Completely customizable logo, favicon, and app name.

* ✅ **Docker Deployment:** Single-command setup for the entire stack.

* ✅ **PostgreSQL Vector Database:** Robust storage and retrieval of semantic embeddings.

* ✅ **Custom System Prompts:** Default safety checks and medical disclaimers built-in.

---

## What I Learned

* **White-Labeling Large Projects:** Extending large open-source codebases while maintaining compatibility with upstream repositories.

* **Local AI Infrastructure:** Running offline LLM servers and vector databases on local hardware.

* **Database Optimization:** Migrating from file-based databases to production-grade PostgreSQL with vector extensions.

* **Privacy-First Design:** Architecting software where data privacy is guaranteed by infrastructure design.

---

## Business Impact

* **Data Locality:** Designed with data-locality principles that align with common privacy requirements — not a certified compliant solution.

* **Zero API Costs:** No recurring API fees for external model calls.

* **Branded Solution:** Custom white-labeled experience that builds trust with patients and doctors.

---

## Demo

<div align="center">
  <img src="/branding/demo.gif" alt="LocalCare Demo" width="100%" />
</div>

---

## Getting Started

Follow the pathway below that fits your requirements.

### Pathway A: For Users (Running the Production Stack)

If you want to run the platform as a complete, pre-configured product:

1. **Clone the Repository:**
   ```bash
    git clone https://github.com/mariiammaysara/LocalCare.git
    cd LocalCare
   ```

2. **Configure Environment Variables:**
   Copy the example configuration file:
   ```bash
   cp .env.example .env
   ```
   Open the `.env` file and adjust settings such as `POSTGRES_PASSWORD` and `WEBUI_SECRET_KEY`.

3. **Launch the Container Stack:**
   Ensure you have Docker and Docker Compose installed, then run:
   ```bash
   docker compose up -d --build
   ```
   The application will be served at `http://localhost:8080`.

---

### Pathway B: For AI Engineers (Building & Developing)

If you are an engineer and want to modify, customize, or build on top of LocalCare:

#### Prerequisites
* Node.js (v18 or higher)
* Python 3.11
* Ollama installed locally

#### Step 1: Clone the Repository
```bash
git clone https://github.com/mariiammaysara/LocalCare.git
cd LocalCare/localcare
```

#### Step 2: Set Up Ollama Models
Ensure the required model is pulled locally:
```bash
ollama pull medgemma:latest
```

#### Step 3: Run the Backend Services
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create and activate a Python virtual environment:
   ```bash
   python -m venv venv
   # On Windows:
   .\venv\Scripts\Activate.ps1
   # On macOS/Linux:
   source venv/bin/activate
   ```
3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Set the secret key environment variable:
   ```bash
   # On Windows (PowerShell):
   $env:WEBUI_SECRET_KEY="localcare_secure_secret_key"
   
   # On macOS/Linux (or Bash):
   export WEBUI_SECRET_KEY="localcare_secure_secret_key"
   ```
5. Start the backend:
   ```bash
   # On Windows:
   .\start_windows.bat
   # On macOS/Linux:
   bash start.sh
   ```

#### Step 4: Run the Frontend SvelteKit Server
1. Open a new terminal window in the `localcare` root directory.
2. Install Node dependencies:
   ```bash
   npm install
   ```
3. Launch the development server:
   ```bash
   npm run dev
   ```
   The development frontend will run at `http://localhost:5173`, proxying backend requests to port `8080`.

#### Known Issues & Fixes (from the freeCodeCamp Tutorial)

This project was built following the [freeCodeCamp MedGemma + Ollama + Open WebUI tutorial](https://www.freecodecamp.org/news/build-healthcare-ai-assistant-medgemma-ollama-open-webui/). During development, we ran into the following issues and resolved them:

**Issue: `start_windows.bat` fails with "The system cannot find the file specified"**
The `.bat` script tries to generate a secret key using CMD commands that fail on modern Windows.
> **Fix:** Set `WEBUI_SECRET_KEY` manually before running the script:
> ```powershell
> $env:WEBUI_SECRET_KEY="localcare_secure_secret_key"
> .\start_windows.bat
> ```
> Run this from **inside the `backend/` folder**, not the repo root.

**Issue: `No Access-Control-Allow-Origin` CORS errors in the browser**
When running the Vite dev server (`localhost:5173`) alongside the backend (`localhost:8080`), the browser blocks cross-origin asset requests.
> **Fix:** Add both origins to the `CORS_ALLOW_ORIGIN` variable in your `.env` file:
> ```ini
> CORS_ALLOW_ORIGIN="http://localhost:5173;http://localhost:8080"
> ```

**Issue: MedGemma refuses questions with "does not support tools" error**
Open WebUI attaches tool/function calling metadata to every request by default. MedGemma (based on Gemma 3) does not support the Ollama tools API, causing every message to be rejected before the model sees it.
> **Fix:** In `backend/open_webui/utils/models.py`, we added a programmatic override that automatically disables `builtin_tools`, `web_search`, `code_interpreter`, and `terminal` capabilities for any model with `medgemma` in its ID. No manual Admin Panel changes required.

---

## Configuration

All configuration variables are defined in the [.env.example](.env.example) template file. Copy this template to create your `.env` configuration file.

---

## Contributing

Contributions are welcome! If you want to improve LocalCare, please follow these steps:
1. Fork the repository.
2. Create a new branch (`git checkout -b feature/your-feature`).
3. Make your changes and commit them cleanly.
4. Push to your branch (`git push origin feature/your-feature`).
5. Open a Pull Request.

---

## License

This project is licensed under the MIT License. You are free to use, modify, and distribute this software for personal or commercial applications.

---

<div align="center">
  <p>Implemented by <a href="https://github.com/mariammaysara">Mariam Maysara</a></p>
</div>
