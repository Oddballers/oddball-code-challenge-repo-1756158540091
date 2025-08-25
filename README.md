# oddball-code-challenge-repo-1756158540091

# Coding Challenge

## Problem Description
Hello there! As a potential DevOps Engineer at Oddball, we value your experience in automating processes and creating CI/CD pipelines. This challenge is designed to test your skills in creating a CI/CD pipeline using GitHub Actions, along with your knowledge of Docker and infrastructure as code (IaC) using Terraform. Your task is to fix and enhance a provided GitHub repository that contains a sample application, which is to be deployed on AWS using a CI/CD pipeline.

## Requirements
- You will be provided with several starter code files that contain a Dockerized application, a Terraform configuration for deploying it, and a GitHub Actions workflow for the CI/CD pipeline.
- Your challenge is to:
  - Identify and fix the bugs in the provided code.
  - Enhance the CI/CD pipeline to include appropriate testing and deployment steps.
  - Document the setup and usage instructions for future developers.

## Technical Specifications
- **Languages/Technologies**: Python, Docker, Terraform, GitHub Actions
- **Cloud Provider**: AWS (ECS, S3)
- **Version Control**: Git (GitHub)
- **Containerization**: Docker
- **Infrastructure as Code**: Terraform

### Starter Code Files
1. **app.py** (Python Application)
   ```python
   from flask import Flask
   
   app = Flask(__name__)

   @app.route('/')
   def hello_world():
       return 'Hello, World!'

   if __name__ == '__main__':
       app.run(host='0.0.0.0', port=5000, debug=True)
   ```

2. **Dockerfile**
   ```dockerfile
   FROM python:3.8-slim

   WORKDIR /app

   COPY requirements.txt ./
   RUN pip install -r requirements.txt

   COPY . .

   CMD ["python", "app.py"]
   ```

3. **requirements.txt**
   ```
   Flask==1.1.2
   ```

4. **main.tf** (Terraform Configuration)
   ```hcl
   provider "aws" {
       region = "us-east-1"
   }

   resource "aws_s3_bucket" "my_bucket" {
       bucket = "my-unique-bucket-name"
       acl    = "private"
   }

   resource "aws_ecs_cluster" "my_cluster" {
       name = "my-cluster"
   }

   resource "aws_ecs_task_definition" "my_task" {
       family                = "my-task"
       container_definitions = jsonencode([{
           name      = "my-container"
           image     = "<your-docker-image-url>"
           cpu       = 256
           memory    = 512
           essential = true
           portMappings = [{
               containerPort = 5000
               hostPort      = 5000
           }]
       }])
   }
   ```

5. **.github/workflows/ci-cd.yml** (GitHub Actions Workflow)
   ```yaml
   name: CI/CD Pipeline

   on:
     push:
       branches:
         - main

   jobs:
     build:
       runs-on: ubuntu-latest
       steps:
         - name: Checkout Code
           uses: actions/checkout@v2

         - name: Build Docker Image
           run: |
             docker build -t my-app .

         - name: Run Tests
           run: |
             # Add your test command here
             echo "Running Tests"

         - name: Deploy to AWS
           run: |
             # Add your deployment command here
             echo "Deploying to AWS"
   ```

## Evaluation Criteria
- Correctness: The application should run successfully after fixing the bugs.
- Enhancements: The CI/CD pipeline should be well-structured and include testing and deployment steps.
- Documentation: Clear and concise documentation explaining setup and usage.
- Best Practices: Follow DevOps best practices in both the code and the CI/CD configuration.

## Submission Instructions
1. Fork the provided repository and clone it to your local machine.
2. Make the necessary changes and commit them to your repository.
3. Push your changes to your GitHub repository.
4. Submit a link to your GitHub repository along with any additional documentation in a markdown file.
5. Ensure your solution is complete within 90 minutes. Good luck!