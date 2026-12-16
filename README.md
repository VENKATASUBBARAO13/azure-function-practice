# Azure Functions Practice

![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Azure Functions](https://img.shields.io/badge/Azure_Functions-0078D4?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

Hands-on serverless application practice using Python and Azure Functions. The supplied application includes HTTP-triggered functions for greetings and user operations, with a GitHub Actions workflow for packaging and deployment.

## Learning objectives

- Explore HTTP-triggered Azure Functions.
- Practice handling HTTP requests and JSON responses.
- Understand application packaging and CI/CD deployment to Azure Functions.

## Repository structure

- `function_app.py` — sample HTTP-triggered functions.
- `host.json` — Functions host configuration.
- `requirements.txt` — Python dependencies.
- `.github/workflows/` — existing deployment workflow.

> **Before deploying:** The example routes allow anonymous access. Review authentication and configure your own authorized Function App and secure deployment credentials before running the workflow.

## Attribution

Based on starter files supplied by my instructor. This repository documents hands-on practice rather than original authorship of the starter code. Public redistribution is subject to the original author's permission.
