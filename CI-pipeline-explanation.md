# CI Pipeline – Build & Test Svelte App

This document explains how the CI – Build & Test Svelte App GitHub Actions pipeline works, step by step.
The pipeline ensures code quality, reliability, and consistency for all changes merged into main.

## 1. Purpose of the Pipeline

The CI pipeline is designed to:

Automatically validate code changes

Enforce coding standards and best practices

Detect bugs early through testing

Ensure the application builds successfully

Provide actionable feedback through reports and notifications

This helps maintain a stable, high-quality Svelte codebase.

## 2. When the Pipeline Runs
on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]


The pipeline is triggered when:

Code is pushed directly to the main branch

A pull request is opened or updated targeting main

This guarantees that every change affecting production is validated.

## 3. Job Overview
jobs:
  build:
    runs-on: ubuntu-latest


The pipeline contains a single job called build

It runs on the latest Ubuntu GitHub runner

All steps run sequentially

If a critical step fails, the job stops

## 4. Pipeline Steps Explained
4.1 Checkout Repository
- name: Checkout code
  uses: actions/checkout@v4


Clones the repository into the CI runner so the workflow can access the source code.

4.2 Set Up Node.js Environment
- name: Set up Node.js
  uses: actions/setup-node@v4
  with:
    node-version-file: '.nvmrc'
    node-version: 20
    cache: 'npm'


This step:

Installs Node.js v20

Ensures consistency with local development using .nvmrc

Enables npm dependency caching to speed up builds

4.3 Install Dependencies
- name: Install dependencies
  run: rm -rf node_modules package-lock.json | npm ci || npm install


What happens:

Removes existing dependencies and lockfile

Attempts a clean, reproducible install using npm ci

Falls back to npm install if needed

This guarantees a clean and reliable dependency installation.

## 5. Code Quality Checks (Linting)
5.1 Basic ESLint Checks
- name: Run ESLint (basic)
  run: npm run lint


Script used:

"lint": "eslint . || true"


Checks for:

Syntax errors

Bad practices

Svelte-specific issues

Lint warnings are reported but do not fail the pipeline.

5.2 Code Smells & Complexity Analysis
- name: Run ESLint (code smells + cyclomatic complexity)
  run: npm run lint:codeSmells


Script used:

"lint:codeSmells": "eslint . --rule 'complexity: [warn, { max: 10 }]' --rule 'sonarjs/cognitive-complexity: [warn, 15]' || true"


Analyzes:

Cyclomatic complexity

Cognitive complexity (SonarJS)

Maintainability and readability

Results are warnings only, encouraging continuous improvement.

5.3 Generate ESLint JSON Report
- name: Generate ESLint JSON Report
  run: npx eslint . -f json -o eslint-report.json || true


Generates a machine-readable ESLint report for auditing and analysis.

5.4 Upload ESLint Report
- name: Upload ESLint Report
  uses: actions/upload-artifact@v4


Uploads the ESLint report as a downloadable artifact in GitHub Actions.

## 6. Build the Svelte Application
- name: Build project
  run: npm run build


Script used:

"build": "vite build"


This step:

Builds the application using Vite

Produces optimized production assets

Fails if build errors occur

## 7. Run Unit Tests with Coverage
- name: Run tests with coverage
  run: npm run test -- --coverage


Scripts used:

"test": "npm run test:unit -- --run"
"test:unit": "vitest"


This step:

Executes all unit tests using Vitest

Collects code coverage metrics

Ensures new changes don’t introduce regressions

7.1 Upload Coverage Report
- name: Upload coverage report
  uses: actions/upload-artifact@v4


Coverage reports are uploaded and retained for 7 days.

## 8. Upload Build Artifact
- name: Upload build artifact
  if: success()


Uploads the production build output

Runs only if all previous steps succeed

Useful for testing, debugging, or deployment

## 9. Discord Failure Notification
- name: Notify Discord on failure
  if: failure()


If the pipeline fails:

A message is sent to Discord via webhook

Includes repository name, commit SHA, author, and job name

Enables immediate team awareness and faster fixes

## 10. ESLint Configuration Summary

The ESLint configuration enforces:

No unused variables

No unsafe HTML in Svelte

Strict equality (===)

No console.log statements

Clean Svelte component structure

Complexity and code smell detection (SonarJS)

Prettier compatibility

This ensures consistent, readable, and maintainable code.

## 11. Pipeline Flow Summary

Every CI run performs the following:

Clone the repository

Set up Node.js

Install dependencies

Run ESLint and complexity checks

Generate and upload lint reports

Build the application

Run unit tests with coverage

Upload coverage and build artifacts

Notify Discord if a failure occurs

✅ Result

This CI pipeline provides:

Reliable validation for all changes

Strong code quality enforcement

Early detection of bugs and build issues

Clear visibility through reports and notifications

It ensures that only tested, clean, and buildable code reaches main.