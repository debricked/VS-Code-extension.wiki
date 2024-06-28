## Overview
This project uses GitHub Actions for Continuous Integration and Continuous Deployment (CI/CD). The pipeline is designed to ensure code quality and automate the deployment process.

## Workflow
1. **Install Dependencies:** Install all required npm packages.
2. **Compile:** Compile the TypeScript code.
3. **Test:** Run all tests to ensure code quality.
4. **Deploy:** Deploy the extension to the VS Code marketplace (on the `main` branch).

## Configuration
The workflow configuration is defined in `.github/workflows/main.yml`.

## Badges
You can view the build and coverage status with the following badges:
- ![Build Status](https://github.com/debricked/VS-Code-extension/actions/workflows/main.yml/badge.svg)
- [![Coverage Status](https://github.com/debricked/VS-Code-extension/coverage.svg?branch=main)](https://github.com/debricked/VS-Code-extension/coverage)
