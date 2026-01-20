# CI – Build & Test Svelte App


This sets the name of the workflow as it will appear in the GitHub Actions tab.

Triggering the Workflow
on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]


The workflow runs automatically when you push code to the main branch.

It also runs when a pull request is opened targeting main.

This ensures that all important changes are tested before merging.

Permissions
permissions:
  contents: write


Gives the workflow permission to write to the repository, which is needed for deploying to GitHub Pages.

Jobs

The pipeline has a single job called build that runs on an Ubuntu Linux VM:

jobs:
  build:
    runs-on: ubuntu-latest

## Step 1: Checkout Repository
- name: Checkout code
  uses: actions/checkout@v4


Pulls your repository’s code into the runner so the workflow can access it.

## Step 2: Set up Node.js
- name: Set up Node.js
  uses: actions/setup-node@v4
  with:
    node-version-file: '.nvmrc'
    node-version: 20
    cache: 'npm'


Installs Node.js version 20 (or the version in your .nvmrc file).

Enables npm caching to speed up dependency installation.

## Step 3: Install Dependencies
- name: Install dependencies
  run: rm -rf node_modules package-lock.json | npm ci || npm install
  working-directory: .


Cleans any existing node_modules and lock files.

Installs dependencies using npm ci (preferred for CI) or falls back to npm install.

## Step 4: Build Docker Image & Smoke Test
- name: Build Docker image
  run: docker build -t svelte-app:${{ github.sha }} .

- name: Run Docker container smoke test
  run: |
    docker run -d -p 3000:80 --name svelte-test svelte-app:${{ github.sha }}
    sleep 5
    curl -f http://localhost:3000
    docker stop svelte-test


Builds a Docker image of your app.

Runs it in a temporary container on port 3000.

Uses curl to check that the app starts correctly.

Stops the container after verification.
✅ This ensures your Docker build works before continuing.

## Step 5: Linting
- name: Run ESLint (basic)
  run: npm run lint 

- name: Run ESLint (code smells + cyclomatic complexity)
  run: npm run lint:codeSmells

- name: Generate ESLint JSON Report
  run: npx eslint . -f json -o eslint-report.json || true

- name: Upload ESLint Report
  uses: actions/upload-artifact@v4
  with:
    name: eslint-report
    path: eslint-report.json


Checks your code for syntax errors, style issues, and code smells.

Generates a JSON report and uploads it as an artifact to GitHub for review.

## Step 6: Build Project
- name: Build project
  run: npm run build


Builds your Svelte app into static files (ready for deployment).

## Step 7: Run Unit Tests
- name: Run tests with coverage
  run: npm run test -- --coverage

- name: Upload coverage report
  uses: actions/upload-artifact@v4
  with:
    name: coverage-report
    path: coverage
    retention-days: 7


Runs automated unit tests and collects test coverage.

Uploads coverage data as an artifact for analysis.

## Step 8: Build Artifact for Deployment
- name: Upload build artifact
  if: success()
  uses: actions/upload-artifact@v4
  with:
    name: svelte-build
    path: build
    retention-days: 7


Saves the built files (build/) so they can be reused or downloaded.

## Step 9: Handle 404 Pages
- name: Add 404 fallback
  run: cp build/index.html build/404.html


GitHub Pages needs a 404.html for SPA routing fallback.

This copies your index.html so client-side routing works.

## Step 10: Verify Build
- name: Verify build output
  run: ls -la build


Quick check to see that the build folder exists and contains files.

## Step 11: Deploy to GitHub Pages
- name: Deploy to GitHub Pages
  uses: peaceiris/actions-gh-pages@v4
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    publish_dir: build
    force_orphan: true


Publishes the contents of build/ to the gh-pages branch.

force_orphan: true ensures a clean history for the GitHub Pages branch.

## Step 12: Notify Discord on Failure
- name: Notify Discord on failure
  if: failure()
  run: |
    curl -H "Content-Type: application/json" \
      -X POST \
      -d "{\"content\": \"❌ CI FAILED for **$GITHUB_REPOSITORY**\n🔧 Job: build\n📌 Commit: $GITHUB_SHA\n👤 Author: $GITHUB_ACTOR\"}" \
      ${{ secrets.DISCORD_WEBHOOK_URL }}


Sends a message to Discord if the workflow fails.

Includes repository name, commit, and author.

Useful for team notifications and fast debugging.