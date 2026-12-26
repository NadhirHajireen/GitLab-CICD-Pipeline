# CI/CD Pipeline with GitLab CI/CD

A hands-on DevOps project that uses GitLab CI/CD to build, test, scan and containerize a **Java web application**, then publish the Docker image to a container registry.

**Orchestration:** GitLab CI/CD · **Pipeline file:** [`.gitlab-ci.yml`](.gitlab-ci.yml)

**GitLab project:** [devops-group6412952/vprofile](https://gitlab.com/devops-group6412952/vprofile)

> The pipeline runs on GitLab. A copy of this repository on GitHub shows the code, but GitHub does not run `.gitlab-ci.yml`.

## Pipeline overview

![Successful GitLab pipeline with the failure notification job skipped](docs/screenshots/pipeline.png)

*A successful run: build, test, security scan and Docker publish passed. The failure notification job was skipped.*

```mermaid
flowchart LR
    A[build-job] --> B[test-job]
    A --> C[security-scan-job]
    B --> D[docker-build-publish-job]
    C --> D
```

`needs` links the jobs, so testing and scanning can run in parallel before publishing. The failure notification job runs only if a job in an earlier stage fails.

## Triggers

| Pipeline source | Build and test | Security scan | Publish image |
| --- | --- | --- | --- |
| Push to `main` | Yes | Yes | Yes |
| Push to `develop` | Yes | Yes | No |
| Merge request | Yes | Yes | No |
| Manual (web) or scheduled, on `main` | Yes | Yes | Yes |
| Manual (web) or scheduled, on `develop` | Yes | Yes | No |

## Jobs

| Job | Image | What it does |
| --- | --- | --- |
| `build-job` | Maven 3.9.9, JDK 17 | Runs `mvn install -DskipTests` and saves the WAR file as an artifact |
| `test-job` | Maven 3.9.9, JDK 17 | Runs `mvn test` and Checkstyle |
| `security-scan-job` | Trivy 0.69.2 | Scans the filesystem and saves `trivy-report.json` |
| `notify-on-failure-job` | Runner default | Writes a failure message to the job log |
| `docker-build-publish-job` | Docker with Docker-in-Docker | Builds the image and pushes it to the GitLab Container Registry, tagged with the commit SHA |

The image is built with [`Docker-files/app/multistage/Dockerfile`](Docker-files/app/multistage/Dockerfile).

## Technology stack

| Technology | Role |
| --- | --- |
| Git and GitLab | Source code management |
| GitLab CI/CD | Pipeline orchestration |
| Java and Apache Maven | Application and build |
| Checkstyle | Java code style check |
| Trivy | Vulnerability scan |
| Docker | Containerization |
| GitLab Container Registry | Image storage |

## Current limitations

- `test-job` uses `allow_failure: true`, so failing tests do not block image publishing.
- Checkstyle violations are reported without failing the job.
- Trivy findings are recorded but do not fail the pipeline.

## Running the pipeline

1. Fork or clone this project into GitLab.
2. Enable the Container Registry. GitLab supplies the registry login variables automatically.
3. Use a runner that supports Docker-in-Docker.
4. Push to `main`, then follow the run under **Build > Pipelines**.

## Acknowledgements

The Java application is an existing sample project, and credit for it belongs to its original authors. The focus of this repository is the pipeline and containerization.
