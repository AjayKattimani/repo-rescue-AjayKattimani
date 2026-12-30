# Campus Notice Board

A simple Node.js application for managing campus notices.

## Prerequisites

- Node.js 18 or later
- npm
- Git

## Setup Instructions

Clone the repository:

```bash
git clone https://github.com/AjayKattimani/repo-rescue-AjayKattimani.git
cd repo-rescue-AjayKattimani
git switch fix/repo-cleanup
```

Install dependencies:

```bash
npm install
```

Create a local environment configuration file:

```bash
cp .env.example .env
```

Configure the required environment variables in `.env`.

## Run the Application

```bash
npm start
```

## Run Tests

```bash
npm test
```

## Environment and Security

- Use `.env.example` as the environment configuration template.
- Keep sensitive information in the local `.env` file.
- Never commit passwords, API keys or other secrets.
- Unnecessary generated files are excluded using `.gitignore`.
