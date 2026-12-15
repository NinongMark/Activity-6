# ITSD 85 Lab <no>: Automated CI/CD Pipeline

Student(s): Kian Mark D. Gonzales  Section: <section>  Instructor: <name>

## What this project does
A small Node.js web API that is linted and tested on GitHub on every push and pull
request to `main`, then deployed with Docker to my own Ubuntu server when the tests pass.

## Pipeline diagram (image in docs/pipeline.png)
![Pipeline](docs/pipeline.png)

## How to run locally (npm commands)
    npm ci
    npm run lint
    npm test
    npm run dev    # http://localhost:3000 and /health

## How the deployment works (test job → deploy job on self-hosted runner)
The `test` job runs on a GitHub-hosted runner. The `deploy` job needs `test`, runs only
on pushes to `main`, rebuilds the container on the self-hosted runner and checks that
`/health` returns the new commit ID.

## Results (push-to-live times from Part 7.5)
To be filled in after Part 7.

## Screenshots (links to docs/screenshots/)
[docs/screenshots/](docs/screenshots/)

## Paper (link to docs/paper.pdf)
[docs/paper.pdf](docs/paper.pdf)
