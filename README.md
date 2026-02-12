# genai-chatbot-bedrock

An AWS-powered Generative AI chatbot built using Amazon Bedrock and deployed with AWS CDK.  
This project demonstrates how to build, configure, and deploy an AI agent-based chatbot leveraging Bedrock foundation models.

---

## Overview

`genai-bedrock-agent-chatbot` provides a reference implementation for:

- Building a conversational AI agent using Amazon Bedrock
- Deploying infrastructure with AWS CDK
- Managing model invocation and agent configuration
- Running a Python-based chatbot application entry point

This repository is suitable as:
- A starter template for Bedrock agent applications
- A reference architecture for enterprise GenAI deployments
- A foundation for Slack, web, or API-based AI assistants

---

## Architecture

The solution consists of:

- **Amazon Bedrock** – Foundation model access
- **AWS CDK** – Infrastructure as Code provisioning
- **Python application layer** – Chatbot entry point (`app.py`)
- **Agent configuration assets** – Managed under `/assets`
- **Application logic** – Located under `/code`

---

## Project Structure

```
assets/             # Agent definitions and configuration
code/               # Application logic and model invocation
app.py              # Application entry point
cdk.json            # CDK configuration
requirements.txt    # Python dependencies
```

---

## Prerequisites

- AWS Account with Bedrock access enabled
- Python 3.9+
- Node.js (for CDK)
- AWS CLI configured
- AWS CDK installed

```bash
npm install -g aws-cdk
```

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/genai-bedrock-agent-chatbot.git
cd genai-bedrock-agent-chatbot
```

### 2. Install Python dependencies

```bash
pip install -r requirements.txt
```

---

## Deployment (CDK)

### Bootstrap CDK (first time only)

```bash
cdk bootstrap
```

### Deploy the stack

```bash
cdk deploy
```

This will provision the required AWS resources and configure the Bedrock agent.

---

## Running the Application

After deployment:

```bash
python app.py
```

The application will:
- Connect to the configured Bedrock model
- Invoke the AI agent
- Process conversational input

---

## Configuration

Ensure the following are configured:

- AWS credentials (`~/.aws/credentials`)
- Region supporting Amazon Bedrock
- Proper IAM permissions for:
  - Bedrock model invocation
  - Agent interaction
  - CDK deployment

---

## Development

To update dependencies:

```bash
pip install <package>
pip freeze > requirements.txt
```

To update infrastructure:

```bash
cdk diff
cdk deploy
```

---

## Contributing

1. Fork the repository
2. Create a feature branch
3. Submit a pull request

Please follow coding standards and include tests where applicable.

---

## Disclaimer

This repository is intended as a reference implementation for building AI-powered chat agents using Amazon Bedrock. Ensure compliance with your organization’s security and governance policies before deploying to production.
