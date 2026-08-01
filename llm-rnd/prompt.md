# Prompt: Generate a Production-Ready Ollama AI Lab Setup Script for Ubuntu

You are a Senior Linux, DevOps, and AI Infrastructure Engineer.

Generate a **production-quality Bash shell script** named `setup-ai-lab.sh` that fully prepares my Ubuntu machine as a local AI/LLM development workstation.

## My Environment

* Operating System: Ubuntu 24.04 LTS
* CPU: Intel Core i7-1165G7
* Architecture: x86_64
* Primary Usage:

  * AI/ML Research & Development
  * Local LLMs
  * MCP Server Development
  * Python Development
  * FastAPI
  * LangChain
  * LangGraph
  * Docker
  * Kubernetes
* I will use CPU inference initially.
* I may add an NVIDIA GPU later.
* I want everything organized under:

```
~/ai-lab
```

## Script Requirements

The script must be:

* Idempotent (safe to run multiple times)
* Modular
* Well documented
* Production quality
* Use colored output
* Stop on errors
* Detect Ubuntu version
* Verify internet connectivity
* Verify architecture
* Print progress
* Print a final summary
* Log all actions to a log file

---

## Directory Structure

Create:

```
~/ai-lab/

models/
projects/
scripts/
venvs/
datasets/
logs/
docker/
mcp/
agents/
rag/
backups/
configs/
```

---

## Install System Packages

Install:

* curl
* wget
* git
* unzip
* zip
* jq
* tree
* htop
* build-essential
* cmake
* pkg-config
* software-properties-common
* python3
* python3-pip
* python3-venv
* python3-dev
* gcc
* g++
* make
* ffmpeg
* net-tools
* ca-certificates
* apt-transport-https
* openssl

Update the system first.

---

## Install Docker

Install the latest Docker CE using Docker's official repository.

Configure Docker correctly.

Enable Docker service.

Add the current user to the docker group.

Verify Docker installation.

Install Docker Compose plugin.

---

## Install Ollama

Install Ollama using the official installation method.

Enable the service.

Start the service.

Verify it is running.

Configure Ollama to start automatically after reboot.

---

## Configure Ollama

Create the proper configuration.

Ensure the API listens on:

```
0.0.0.0:11434
```

instead of localhost.

Configure environment variables correctly using a systemd override.

Restart the service after configuration.

Verify that the API is reachable.

---

## Download Models

Automatically download:

* qwen2.5:3b
* llama3.2:3b
* gemma3:4b
* nomic-embed-text

Only download if not already installed.

---

## Install Python Environment

Create:

```
~/ai-lab/venvs/main
```

Install:

* openai
* ollama
* langchain
* langchain-ollama
* langgraph
* fastapi
* uvicorn
* pydantic
* requests
* chromadb
* qdrant-client
* sentence-transformers
* transformers
* accelerate
* numpy
* pandas
* matplotlib
* jupyterlab
* notebook
* rich
* typer
* mcp

Generate a requirements.txt.

---

## Create Sample Python Programs

Generate:

```
chat.py
```

which connects to Ollama.

Generate:

```
embeddings.py
```

Generate:

```
stream_chat.py
```

Generate:

```
healthcheck.py
```

Each program should be fully functional.

---

## Install Open WebUI

Run Open WebUI using Docker.

Expose it on:

```
http://localhost:3000
```

Persist data in Docker volumes.

Configure it to automatically connect to the local Ollama instance.

Wait until the container becomes healthy.

Verify connectivity.

---

## Install Qdrant

Run Qdrant using Docker.

Expose:

```
6333
```

Persist storage.

---

## Install PostgreSQL

Run PostgreSQL using Docker Compose.

Create:

Database:

```
ailab
```

User:

```
aiuser
```

Password:

```
changeme
```

Persist storage.

---

## Install Redis

Run Redis using Docker.

Persist storage.

---

## Create Docker Compose

Generate one Docker Compose file that starts:

* Open WebUI
* Qdrant
* PostgreSQL
* Redis

Do NOT run Ollama inside Docker.

---

## Create Helper Scripts

Generate:

```
start.sh

stop.sh

status.sh

update.sh

backup.sh

restore.sh

remove-model.sh

pull-model.sh
```

---

## Configure Firewall

If UFW exists:

Allow:

11434

3000

6333

Only if UFW is enabled.

---

## Verification

Verify:

Docker

Docker Compose

Python

Pip

Ollama

Open WebUI

Qdrant

Redis

PostgreSQL

Downloaded Models

Python packages

Print green checkmarks for successful verification.

---

## Final Report

Display:

Installed software

Installed models

API URLs

Web URLs

Useful commands

Docker containers

Disk usage

RAM usage

CPU information

Python version

Ollama version

---

## Bonus

Also generate:

```
README.md
```

explaining:

* directory structure
* how to add models
* how to update models
* how to use the API
* how to connect Python
* how to connect LangChain
* how to connect LangGraph
* how to connect MCP
* how to start everything after reboot

The output should include only the completed Bash script and any generated companion files, with no explanatory text outside the files.

