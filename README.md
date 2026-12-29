# Local AI-Powered CRUD API

## Student Information

**Name:** Bhavana Aparbal Gupta

**Internship:** Python With AI Internship, Batch 4

**Project:** Local AI-Powered CRUD API

## Project Description

This project is a Python-based REST API developed using
FastAPI, SQLAlchemy ORM, SQLite, Ollama, and Llama 3.2.

It supports CRUD operations, local AI-powered question answering,
persistent database storage, and Linux background service management.

## Technologies Used

* Python
* FastAPI
* SQLAlchemy ORM
* SQLite
* Ollama
* Llama 3.2 (1B)
* Uvicorn
* Ubuntu WSL
* systemd
* journalctl

## Features

* Create notes
* Retrieve notes
* Update notes
* Delete notes
* Generate AI answers locally
* Save AI questions and answers
* Retrieve AI history
* Store timestamps
* Automatic service restart
* Linux service logging

## API Endpoints

|Method|Endpoint|Description|
|-|-|-|
|GET|/health|Health check|
|POST|/notes|Create note|
|GET|/notes|Retrieve all notes|
|GET|/notes/{note\_id}|Retrieve note by ID|
|PUT|/notes/{note\_id}|Update note|
|DELETE|/notes/{note\_id}|Delete note|
|POST|/ai/ask|Generate and save AI answer|
|GET|/ai/history|Retrieve AI history|

## Installation

### 1\. Install Python and Ollama

Install Python 3, pip, venv, and Ollama on Ubuntu.

### 2\. Download the AI Model

&#x20;   ollama pull llama3.2:1b


### 3\. Create Virtual Environment

&#x20;   python3 -m venv venv
    source venv/bin/activate


### 4\. Install Dependencies

&#x20;   pip install -r requirements.txt


### 5\. Run FastAPI

&#x20;   uvicorn app.main:app --port 8000 --reload


Open:

http://localhost:8000/docs

## Database

SQLite is used with SQLAlchemy ORM.

The application contains two tables:

1. notes
2. ai\_history

The AI history stores the question, answer, and creation timestamp.

## AI Model

Model: Llama 3.2 (1B)

This model was selected because it is lightweight and suitable
for running locally on a laptop.

It does not require paid API keys.

## Linux systemd Service

The project includes a systemd service file.

To install:

&#x20;   sudo cp local-ai-api.service /etc/systemd/system/
    sudo systemctl daemon-reload
    sudo systemctl enable --now local-ai-api.service


Check status:

&#x20;   systemctl status local-ai-api.service


View logs:

&#x20;   journalctl -u local-ai-api.service -n 30 --no-pager


## Problem Faced and Solution

During initial development, FastAPI running in Ubuntu could not
connect to Ollama running on Windows.

The issue was diagnosed using service logs and network tests.

The final project runs both FastAPI and Ollama inside Ubuntu,
allowing communication through the local Ollama API.

## Screenshots

### 1\. Ollama Model and Response

!\[Ollama Model](screenshots/01\_ollama\_model.png)

### 2\. CRUD API

!\[CRUD API](screenshots/02\_crud\_api.png)

### 3\. AI Response and History

!\[AI History](screenshots/03\_ai\_history.png)

### 4\. Automatic Service Restart

!\[Systemd Restart](screenshots/04\_systemd\_restart.png)

### 5\. Service Logs

!\[Journalctl Logs](screenshots/05\_journalctl\_logs.png)

## Conclusion

This project demonstrates REST API development,
database persistence, local AI integration,
and Linux background service management.

