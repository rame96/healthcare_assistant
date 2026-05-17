# MediNotes Pro — Healthcare Consultation Assistant

An AI-powered web application that turns doctor consultation notes into structured summaries, follow-up actions, and patient-friendly email drafts. Built for healthcare professionals who want to spend less time on documentation and more time with patients.

> **Demo notice:** This project is intended for demonstration and learning purposes. It is not a certified medical device and should not be used for real clinical decisions without appropriate review, compliance, and safeguards.

---

## Features

| Feature | Description |
|--------|-------------|
| **Visit summaries** | Concise records suitable for the doctor’s notes |
| **Next steps** | Clear follow-up actions for the clinician |
| **Patient emails** | Draft communications in plain, patient-friendly language |
| **Live streaming** | Results appear in real time via Server-Sent Events (SSE) |
| **Authentication** | Sign-in and user management with [Clerk](https://clerk.com) |
| **Subscriptions** | Gated access to the consultation form via Clerk Billing (`premium_subscription` plan) |

---

## How it works

1. A signed-in user opens the **Consultation Assistant** and enters patient name, visit date, and notes.
2. The frontend sends an authenticated `POST` request to `/api/consultation`.
3. The FastAPI backend validates the Clerk JWT, calls the OpenAI API, and streams the response.
4. The UI renders the streamed markdown in three sections defined by the system prompt.

```mermaid
flowchart LR
  User[Healthcare professional] --> UI[Next.js UI]
  UI -->|JWT + visit data| API[FastAPI on Lambda]
  API -->|stream| OpenAI[OpenAI API]
  OpenAI --> API
  API -->|SSE| UI
```

---

## Tech stack

| Layer | Technologies |
|-------|----------------|
| **Frontend** | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| **Auth & billing** | Clerk (`@clerk/nextjs`) |
| **Backend** | FastAPI, Uvicorn, OpenAI Python SDK |
| **Container** | Docker multi-stage build (Node + Python) |
| **Cloud** | AWS Lambda with [Lambda Web Adapter](https://github.com/awslabs/aws-lambda-web-adapter) |

The frontend is exported as static files (`output: 'export'`) and served by FastAPI inside one container image, so UI and API share the same origin in production.

---

## Amazon Web Services

This project is designed to deploy on AWS as a **container image on Lambda**. Services used or implied by the codebase and typical deployment flow:

| AWS service | Role in this project |
|-------------|----------------------|
| **[AWS Lambda](https://aws.amazon.com/lambda/)** | Hosts the Docker image (FastAPI + static Next.js export) as a serverless function |
| **[Lambda Web Adapter](https://github.com/awslabs/aws-lambda-web-adapter)** | Extension in `Dockerfile` that forwards Lambda invocations to Uvicorn on port `8000` |
| **Lambda response streaming** | `AWS_LWA_INVOKE_MODE=response_stream` enables end-to-end SSE for `/api/consultation` |
| **[Amazon ECR Public](https://gallery.ecr.aws/)** | Build-time source for the official adapter image (`public.ecr.aws/awsguru/aws-lambda-adapter`) |
| **[Amazon ECR](https://aws.amazon.com/ecr/)** | Private registry where you push the built app image before deploying to Lambda |
| **[AWS IAM](https://aws.amazon.com/iam/)** | Lambda execution role (e.g. CloudWatch Logs, optional Secrets Manager access) |
| **[Lambda Function URL](https://docs.aws.amazon.com/lambda/latest/dg/lambda-urls.html)** or **[API Gateway](https://aws.amazon.com/api-gateway/)** | Public HTTPS endpoint for the app |
| **[Amazon CloudWatch](https://aws.amazon.com/cloudwatch/)** | Logs and metrics from Lambda (enabled by default) |
| **[AWS Secrets Manager](https://aws.amazon.com/secrets-manager/)** *(optional)* | Store `OPENAI_API_KEY` and other secrets instead of plain environment variables |

**In the repo today:** Lambda, Lambda Web Adapter, ECR Public, and response-streaming configuration are wired in `Dockerfile` and `api/server.py`. ECR (private), IAM, Function URL/API Gateway, CloudWatch, and Secrets Manager are the usual companion services when you deploy that image to AWS.

---

## Project structure

```
healthcare_assistant/
├── api/
│   ├── server.py          # FastAPI app — consultation API + static file serving
│   └── index.py           # Slim Lambda-oriented API handler
├── pages/
│   ├── index.tsx          # Landing page (MediNotes Pro)
│   ├── product.tsx        # Consultation form + streaming results
│   ├── _app.tsx           # Clerk provider + global styles
│   └── _document.tsx
├── styles/
│   └── globals.css
├── Dockerfile             # Next.js build + Python runtime + Lambda Web Adapter
├── requirements.txt       # Python dependencies
├── package.json
└── next.config.ts         # Static export configuration
```

---

## Prerequisites

- **Node.js** 22+ (local frontend development)
- **Python** 3.12+ (local API development)
- **Docker** (recommended for full-stack / Lambda-like runs)
- Accounts and keys for [Clerk](https://dashboard.clerk.com) and [OpenAI](https://platform.openai.com)

---

## Environment variables

Create a `.env` file in the project root (never commit it — see `.gitignore`).

| Variable | Used by | Description |
|----------|---------|-------------|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Next.js | Clerk publishable key (`pk_...`) |
| `CLERK_SECRET_KEY` | Next.js | Clerk secret key |
| `CLERK_JWKS_URL` | FastAPI | Clerk JWKS URL for JWT verification |
| `OPENAI_API_KEY` | FastAPI | OpenAI API key |

For Docker builds, pass `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` as a build arg. On Lambda, set runtime secrets via environment variables or AWS Secrets Manager.
