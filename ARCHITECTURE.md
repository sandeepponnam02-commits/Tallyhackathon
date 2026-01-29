# Tallyhackathon — Architecture

This document describes the high-level architecture of Tallyhackathon (frontend + backend + code execution sandbox), key components, data flows, important files, and recommended operational and security improvements.

## Overview

Tallyhackathon is a web application for programming problems and an online code execution environment. It consists of:

- Frontend: React application built with Vite that provides the UI (problem list, add problem, code editor/IDE, contest pages).
- Backend: Node.js + Express API that serves problem data, accepts submissions, and orchestrates code execution.
- Execution Sandbox: A Docker-based sandbox (gcc/g++ compile & run) used to compile and execute submitted C/C++ (and other language) code safely inside containers.
- Database: A relational database (Postgres inferred from `db` usage) used to store problems and contests.

## High-level components

- Frontend (Client)
  - Tech: React, Vite
  - Role: UI, problem browsing, code editing, running/submitting code (calls backend API)
  - Key files:
    - [Frontend/index.html](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Frontend/index.html)
    - [Frontend/src/App.jsx](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Frontend/src/App.jsx)
    - [Frontend/src/Components/CodeEditor/CodeEditor.jsx](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Frontend/src/Components/CodeEditor/CodeEditor.jsx)
    - [Frontend/src/Components/Pages/AddProblem/AddProblem.jsx](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Frontend/src/Components/Pages/AddProblem/AddProblem.jsx)
    - [Frontend/src/Components/Navbar/Navbar.jsx](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Frontend/src/Components/Navbar/Navbar.jsx)
    - [Frontend/vite.config.js](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Frontend/vite.config.js)

- Backend (API)
  - Tech: Node.js, Express
  - Role: Expose REST endpoints for problem CRUD, problem details, contests, and code run/submit operations. Coordinates writing code & run metadata, invoking the sandbox, comparing outputs and returning verdicts.
  - Key files:
    - [Backend/server.js](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Backend/server.js)
    - [Backend/Routes/routes.js](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Backend/Routes/routes.js)
    - Controllers:
      - [Backend/Controllers/problem_detail.js](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Backend/Controllers/problem_detail.js)
      - [Backend/Controllers/addproblem.js](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Backend/Controllers/addproblem.js)
    - Database helper files (referenced): `db`, `quaries` (query templates)

- Code processing and sandbox
  - Role: Prepare code, input, limits; run compilation/execution inside an isolated Docker container; capture compilation errors, runtime output, TLE, etc.
  - Key files:
    - [Backend/ProcessCode/processCode.js](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Backend/ProcessCode/processCode.js)
    - [Backend/ProcessCode/getOutput.js](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Backend/ProcessCode/getOutput.js)
    - Sandbox artifacts and scripts:
      - [Backend/Docker/Dockerfile](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Backend/Docker/Dockerfile)
      - [Backend/Docker/entrypoint.sh](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Backend/Docker/entrypoint.sh)
  - Notes:
    - The backend writes code to a designated Docker volume directory (e.g., the `Backend/Docker` folder files like `code.cpp`, `input.txt`, `timelimit.txt`, `memorylimit.txt`, `verdict.txt`) and then runs a container named (or image) `cpp-sandbox` to compile & run the code.
    - Execution is invoked via shell `docker run --rm --cpus="0.5" -v <dir>:/sandbox cpp-sandbox code.cpp` with a timeout configured in `exec()`.

## API surface (observed)

- POST /api/run — runs code (calls processCode).
- POST /api/submitCode — submit (calls processCode); backend compares output with stored expected output when `problemId` is provided.
- POST /api/problem_detail — returns problem details.
- POST /api/addproblem — creates a new problem.
- GET  /api/problem_list — list problems.
- GET  /api/getcontestlist — list contests.
- POST /api/contestProblemList — contest problem list.

(See routes in [Backend/Routes/routes.js](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Backend/Routes/routes.js).)

## Dataflow (typical "Run" request)

1. User clicks "Run" in the frontend code editor.
2. Frontend sends POST /api/run with { language, code, input, problemId? } to backend (server on port 5001).
3. Backend `processCode`:
   - Writes code file (e.g., `code.cpp`) and input/limits metadata into `Backend/Docker/` files.
   - Calls `getOutput()` which:
     - Ensures `timelimit.txt` and `memorylimit.txt` exist (defaults applied if missing).
     - Runs Docker container with the directory mounted.
     - Uses `entrypoint.sh` inside container to compile (`g++`) and execute the program.
     - Captures compilation errors and runtime output into `verdict.txt` and returns verdict (AC / WA / CE / TLE).
   - `processCode` reads `getOutput` output and, if `problemId` present, compares with expected output from the problem DB and returns a verdict such as AC, WA, TLE, CE along with output text.
4. Frontend receives response and displays output/verdict.

## Key implementation details discovered

- Frontend hardcodes axios.defaults.baseURL to a local IP: `http://192.168.172.197:5001/api` (see [App.jsx](https://github.com/sandeepponnam02-commits/Tallyhackathon/blob/a463aa837298f278671e9e6b6064d01e99d6d51d/Frontend/src/App.jsx)).
- The sandbox uses a Docker image `cpp-sandbox` and `entrypoint.sh` to compile and execute submitted code with resource-control flags set when running docker. Limits are coordinated through `timelimit.txt` & `memorylimit.txt`.
- Backend uses `pool` and `quaries` modules to interact with a database (likely PostgreSQL). See controllers.

## Scaling and improvements

- Multi-language support: ProcessCode currently writes `code.cpp` and uses g++; generalize to language-specific filenames, compilers/interpreters, and secure wrappers.
- Per-submission ephemeral containers: create new ephemeral containers per run that mount only necessary files; avoid using a shared directory with global writable files.
- Persistence: store problems, expected outputs, and testcases in DB or a secure storage service rather than plaintext files.
- CI/CD: add tests for API endpoints and sandbox integration; add automated builds for `cpp-sandbox` image.
- UX: show streaming execution logs for long-running processes; support multiple testcases, input file upload, and hidden testcases for contest submissions.

## Proposed next steps (implementation / cleanup)

1. Standardize environment configuration (use env vars for API base URL, DB connection string, and sandbox image name).
2. Implement a job queue for code execution and a worker process that handles sandbox runs.
3. Harden the Docker sandbox (no network, non-root user, memory/cpu limits, seccomp profile).
4. Add integration tests for compile/run cycles and endpoint tests.
5. (Optional) Add observability: Prometheus + Grafana for queue length, run durations, TLE/CE/WA rates.

---

If you want, I can:
- Commit this ARCHITECTURE.md into the repository,
- Create a step-by-step runbook to build the `cpp-sandbox` image from the Dockerfile and a Docker Compose file to run frontend + backend + DB + sandbox,
- Or create issues/PR templates for the security hardening tasks.
