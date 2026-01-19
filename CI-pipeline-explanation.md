CI Pipeline – Build & Test Svelte App

This document explains how the CI – Build & Test Svelte App GitHub Actions pipeline works, step by step.
The pipeline ensures code quality, reliability, and consistency for all changes merged into main.

1. Purpose of the Pipeline

The CI pipeline is designed to:

Automatically validate code changes

Enforce coding standards and best practices

Detect bugs early through testing

Ensure the application builds successfully

Provide actionable feedback through reports and notifications

This helps maintain a stable, high-quality Svelte codebase.

2. When the Pipeline Runs
on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]


The pipeline is triggered when:

Code is pushed directly to the main branch

A pull request is opened or updated targeting main

This guarantees that every change affecting production is validated.

3. Job Overview
jobs:
  build:
    runs-on: ubuntu-latest


The pipeline contains a single job called build

It runs on the latest Ubuntu GitHub runner

All steps run sequentially

If a critical step fails, the job stops

4. Pipeline Steps Explained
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