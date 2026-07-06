# Jenkins CI/CD Pipeline

> **FR** — Pipeline CI/CD Jenkins pour une application Java Maven : incrémentation de version sémantique automatique, build, build d'image Docker, push vers Docker Hub, et commit automatique de la version dans Git. Évolue vers l'utilisation d'une Shared Library Groovy.
>
> **EN** — Jenkins CI/CD pipeline for a Java Maven application: automatic semantic version increment, build, Docker image build, Docker Hub push, and automatic version commit to Git. Evolves to use a Groovy Shared Library.

![Jenkins](https://img.shields.io/badge/Jenkins-Pipeline-red?logo=jenkins)
![Java](https://img.shields.io/badge/Java-8-blue?logo=openjdk)
![Maven](https://img.shields.io/badge/Maven-build-red?logo=apachemaven)
![Docker](https://img.shields.io/badge/Docker-Hub-blue?logo=docker)
![Groovy](https://img.shields.io/badge/Groovy-DSL-4298B8?logo=apachegroovy)

---

## Problem

A pipeline that commits its own version bump back to Git has an obvious trap: that commit triggers the pipeline again, which bumps the version again, forever. Getting automatic semantic versioning right means solving that loop *and* extracting the version from `pom.xml` reliably — both easy to get subtly wrong.

## Solution

A declarative Jenkins pipeline reads the current version from `pom.xml` via `readFile()` and a Groovy regex, increments the patch number, builds the JAR with Maven, builds and pushes a Docker image tagged with that version, then commits the updated `pom.xml` back to Git — guarding explicitly against the commit re-triggering the same pipeline. A companion branch (`jenkins-shared-lib`) shows the same pipeline refactored to call an external Jenkins Shared Library instead of inlining the Docker steps.

## Architecture

```mermaid
flowchart TD
    A[Git push] --> B["1. Increment version\nreadFile + regex on pom.xml"]
    B --> C["2. Build app\nmvn clean package"]
    C --> D["3. Build & push image\nDocker Hub, tag = version"]
    D --> E["4. Deploy\n(placeholder — target-specific)"]
    E --> F["5. Commit version update\ngit commit + push"]
    F -.->|"guarded: no re-trigger"| A
```

## Skills demonstrated

- Parsing and mutating a build file (`pom.xml`) programmatically from Groovy instead of requiring manual version bumps
- Preventing a CI self-trigger loop — a subtle bug class that only shows up after the pipeline has already run a few times
- Secure credential handling in Jenkins (`withCredentials`) instead of exposing tokens in plain pipeline steps
- Recognizing when pipeline logic should move from inline `Jenkinsfile` script blocks to a Shared Library (see the `jenkins-shared-lib` branch and [jenkins-groovy-shared-library](https://github.com/m-bengueddache/jenkins-groovy-shared-library))

## Key technical decisions

| Decision | Why |
|---|---|
| Regex-based version extraction over a Maven plugin | Keeps the pipeline dependency-free for this simple case; `build-helper:parse-version` is used instead in the EC2/EKS variants of this pipeline where more robust parsing matters. |
| Explicit guard against the commit re-triggering the pipeline | Without it, every version-bump commit would recursively trigger a new build — a real failure mode, not a hypothetical one. |
| Deploy stage left as a placeholder here | This repo isolates the versioning/build/package problem; deployment specifics are demonstrated fully in the EC2 and EKS variants (`aws-jenkins-cicd`, `jenkins-eks-cicd`). |

## Limitations

- The `deploy` stage is intentionally a placeholder — this repo's scope is versioning and packaging, not deployment.
- No automated tests run as part of the pipeline before packaging.

## Roadmap

- [ ] Add a `test` stage running the Maven test suite before packaging
- [ ] Merge the `jenkins-shared-lib` branch approach as the default, since it's the more maintainable pattern

---

## FR — Description

**Étapes du pipeline :**
1. **Increment version** — Lit la version actuelle dans `pom.xml`, incrémente le patch automatiquement, met à jour le fichier
2. **Build app** — `mvn clean package` → génère le JAR
3. **Build image** — Build l'image Docker, push vers Docker Hub avec la version comme tag
4. **Deploy** — Placeholder pour le déploiement (à étendre selon l'environnement cible)
5. **Commit version update** — Commit et push le `pom.xml` mis à jour dans le repo Git

- Utilisation de `readFile()` et regex Groovy pour extraire la version depuis le XML
- Gestion sécurisée des credentials Jenkins (`withCredentials`)
- Évitement de la boucle de trigger infinie (commit Jenkins → build → commit → ...)

## EN — Description

**Pipeline stages:**
1. **Increment version** — Reads the current version from `pom.xml`, automatically increments the patch, updates the file
2. **Build app** — `mvn clean package` → generates the JAR
3. **Build image** — Builds the Docker image, pushes to Docker Hub with version as tag
4. **Deploy** — Placeholder for deployment (to extend based on target environment)
5. **Commit version update** — Commits and pushes the updated `pom.xml` back to the Git repo

- Using `readFile()` and Groovy regex to extract version from XML
- Secure credentials management in Jenkins (`withCredentials`)
- Avoiding infinite trigger loops (Jenkins commit → build → commit → ...)

---

## FR — Évolution : Shared Library (`jenkins-shared-lib` branch)

La branche [`jenkins-shared-lib`](https://github.com/m-bengueddache/jenkins-cicd-pipeline/tree/jenkins-shared-lib) extrait les étapes de build et push Docker du `Jenkinsfile` vers une [Jenkins Shared Library](https://github.com/m-bengueddache/jenkins-groovy-shared-library) externe. Les appels `buildImage()`, `dockerLogin()`, `dockerPush()` remplacent les commandes shell inline.

## EN — Evolution: Shared Library (`jenkins-shared-lib` branch)

The [`jenkins-shared-lib`](https://github.com/m-bengueddache/jenkins-cicd-pipeline/tree/jenkins-shared-lib) branch extracts Docker build and push steps from the `Jenkinsfile` into an external [Jenkins Shared Library](https://github.com/m-bengueddache/jenkins-groovy-shared-library). Calls to `buildImage()`, `dockerLogin()`, `dockerPush()` replace inline shell commands.

---

## Jenkins Prerequisites

| Credential ID | Type | Usage |
|---|---|---|
| `dockerhub-credentials` | Username/Password | Push to Docker Hub |
| `git-credentials` | Username/Password | Push to GitHub |

Maven must be configured in Jenkins: **Manage Jenkins → Tools → Maven installations**, name `maven`.

## Project Structure

```
.
├── Jenkinsfile             # Declarative pipeline
├── Dockerfile              # Java app image (Amazon Corretto 8)
├── script.groovy           # Reusable Groovy functions
├── freestyle-build.sh      # Shell script for freestyle job reference
├── pom.xml                 # Maven project (Spring Boot 3)
└── src/                    # Java application source
```
