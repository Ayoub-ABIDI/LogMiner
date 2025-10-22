# LogMiner

LogMiner is an intelligent log analysis platform designed to automate the understanding and management of system and application logs. It extracts meaningful information from large, heterogeneous log files, classifies them, and provides contextual recommendations whenever errors or warnings are detected.

## Table of Contents

- [Project Structure](#project-structure)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [User Roles](#user-roles)
- [CI/CD and Quality](#cicd-and-quality)
- [License](#license)

## Project Structure

The repository contains three main folders:

- **`backend`**: Spring Boot backend managing APIs, business logic, and data processing.
- **`frontend`**: Next.js frontend providing a responsive web interface.
- **`ia`**: AI components including the RAG model and Chainlit chatbot integration.

Optional: Add subfolders if relevant, e.g., `ia/models` or `frontend/components`.

## Features

- Automated log parsing and classification.
- Semantic understanding of logs using a RAG model.
- Intelligent suggestions for error resolution or actions.
- Interactive chatbot for querying and understanding logs.
- Role-based access control:
  - Administrator
  - Analyst
  - Viewer

## Technologies Used

- **Frontend:** Next.js, React
- **Backend:** Spring Boot, Java
- **Database:** PostgreSQL
- **AI & NLP:** Retrieval-Augmented Generation (RAG)
- **Chatbot:** Chainlit
- **CI/CD & Quality:** Docker, GitHub Actions, SonarQube

## Installation

1. **Clone the repository**

```bash
git clone https://github.com/your-username/logminer.git
cd logminer
