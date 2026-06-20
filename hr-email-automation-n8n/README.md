# HR Email Automation using n8n

## Overview

HR Email Automation is a simple workflow automation project built using n8n that automates the process of sending job application emails with a resume attachment.

The workflow accepts a recruiter email address, downloads the resume from a public file link, and sends a professional job application email through Gmail.

This project demonstrates workflow automation, email integration, file handling, and self-hosted n8n deployment.

---

## Workflow

```text
Manual Trigger
      ↓
Edit Fields (HR Email)
      ↓
HTTP Request (Download Resume)
      ↓
Gmail Node (Send Email)
```

---

## Features

* Automated job application email sending
* Dynamic recruiter email support
* Automatic resume attachment
* Gmail integration
* Resume download through HTTP Request
* Self-hosted n8n compatible
* Docker deployment support

---

## Technologies Used

* n8n
* Gmail API
* HTTP Request Node
* Docker
* Workflow Automation

---

## Architecture

```text
Recruiter Email
       │
       ▼
  n8n Workflow
       │
       ▼
 Download Resume
 (Google Drive Link)
       │
       ▼
 Compose Email
       │
       ▼
 Gmail Node
       │
       ▼
 Recruiter Inbox
```

## How It Works

1. The recruiter email address is provided.
2. The workflow downloads the resume from Google Drive.
3. A predefined job application email is prepared.
4. The resume is attached automatically.
5. Gmail sends the email to the recruiter.

---

## Running Locally

### Start n8n using Docker

```bash
docker run -d \
--name n8n \
-p 5678:5678 \
-v n8n_data:/home/node/.n8n \
-e N8N_SECURE_COOKIE=false \
docker.n8n.io/n8nio/n8n
```

Open:

```text
http://localhost:5678
```

Import:

```text
workflow.json
```

Configure Gmail credentials and execute the workflow.

---

## Learning Outcomes

Through this project, I explored:

* Workflow automation using n8n
* Gmail integration
* HTTP Request handling
* File attachments in automated emails
* Self-hosted deployment using Docker
* End-to-end automation design

---

## Future Improvements

* Web form for recruiter email input
* Bulk recruiter email processing
* AI-generated personalized email content
* Job portal integration
* Email delivery tracking

---

## Disclaimer

This repository does not contain any personal credentials, OAuth secrets, access tokens, or sensitive information.

---

## Author

Vikas Gupta
