# Continuous Integration Setup Documentation

This document provides a technical overview of the **Campus Guide CI** pipeline. The automation is implemented using GitHub Actions to ensure code integrity across the full application stack.

---

## Pipeline Architecture

The workflow is designed to execute separate test suites for the backend and mobile environments. These jobs run concurrently on virtualized runners to optimize the feedback loop for developers.

### Workflow Triggers

The pipeline is activated by the following events:

* **Push**: Any commit pushed to the `master`, `feature/*`, and `user-story/*` branch.
* **Pull Request**: Any pull request created with `master` as the base branch.

---

## Job Specifications

### 1. Backend Validation (backend-tests)

This job validates the Python-based API and its core business logic.

* **Runtime Environment**: Ubuntu Latest
* **Language Runtime**: Python 3.12
* **Directory Context**: `/backend`
* **Procedure**:
1. Installs and upgrades the `pip` package manager.
2. Installs dependencies defined in `requirements.txt`.
3. Executes the test suite using `pytest`.
4. Generates an XML coverage report to measure code testing depth.


* **Artifacts**: The `coverage.xml` file is retained as a workflow artifact titled `backend-coverage`.

### 2. Mobile Validation (mobile-tests)

This job ensures the integrity of the React Native frontend components and scripts.

* **Runtime Environment**: Ubuntu Latest
* **Language Runtime**: Node.js 20
* **Directory Context**: `/mobile`
* **Procedure**:
1. Performs installation of dependencies via `npm ci` to ensure version consistency.
2. Executes the test suite and linting rules defined in `package.json`.



---