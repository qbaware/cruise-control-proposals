# Official Container Image for Cruise Control

This proposal adds a `Dockerfile` to the Cruise Control repository and publishes an official image with each release.

## Current situation

To run Cruise Control, users have to:

- Clone the repository,
- Build it with Gradle,
- Edit `config/cruisecontrol.properties`,
- And run `kafka-cruise-control-start.sh`.

This needs a JDK, Gradle, and a repository checkout on every host which is, honestly, not ideal nowadays.

The project provides no `Dockerfile` or image, so container users build their own.
Downstream images exist (e.g. [Adobe's fork](https://github.com/adobe/cruise-control/tree/master/docker)), but the project maintains none of them.

## Motivation

- **Easier to try**: Running Cruise Control should take a `docker run`, not a JDK and a Gradle build.
- **Easier to develop and test**: Cruise Control can run next to Kafka in Docker Compose. We can also potentially run Cruise Control inside of wider system and/or e2e tests.
- **Production use**: Teams on container platforms get a known-good image instead of each maintaining their own.
- **Security fixes**: Users of an official image get Cruise Control's CVE fixes with the release, not when a third party rebuilds.

## Proposal

### Phase 1: `Dockerfile` in the repository

Add an initial, simple, multi-stage `Dockerfile` and a `.dockerignore`, based on [#2348](https://github.com/cruise-control-for-kafka/cruise-control/pull/2348).

The files are organized like this in the `cruise-control` repository:

```text
cruise-control/
├── .dockerignore
├── .github/
│   ├── dependabot.yml          # keeps the base image digests up to date (Phase 2)
│   └── workflows/
│       └── docker.yaml         # builds, scans and publishes the image (Phase 2)
├── Dockerfile
├── docker/
│   ├── README.md               # how to build, configure and run the image
│   └── log4j2.properties       # console-only logging, used by the image
└── ...
```

The `Dockerfile`:

```dockerfile
FROM --platform=$BUILDPLATFORM eclipse-temurin:17-jdk AS build
WORKDIR /workspace
COPY . .
ARG VERSION
RUN ./gradlew clean jar copyDependantLibs --warning-mode all ${VERSION:+-Pversion=$VERSION}

FROM eclipse-temurin:17-jre AS runtime
WORKDIR /cc
COPY --from=build /workspace/cruise-control/build/libs/ /cc/cruise-control/build/libs/
COPY --from=build /workspace/cruise-control/build/dependant-libs/ /cc/cruise-control/build/dependant-libs/
COPY --from=build /workspace/kafka-cruise-control-start.sh /cc/
COPY docker/log4j2.properties /cc/log4j2.properties
ENV CRUISE_CONTROL_LOG4J_OPTS="-Dlog4j.configurationFile=file:/cc/log4j2.properties"
EXPOSE 9090
CMD ["./kafka-cruise-control-start.sh", "config/cruisecontrol.properties", "9090", "0.0.0.0"]
```

- **Self-contained build**: Gradle runs inside the build stage, so Docker is the only prerequisite.
  `.git` stays in the build context because the build reads the commit id from it.
- **Version**: The optional `VERSION` build argument sets the version of the jars, the same way `publish.yaml` does with `-Pversion`.
  Without it, the jars report their version as `unspecified`.
- **Java 17**: The Gradle toolchain requires Java 17 and cannot download one, so the build stage must be a JDK 17 image.
  The runtime uses Java 17 as well, matching CI.
- **Eclipse Temurin**: Both stages use Temurin, the distribution CI tests on.
  The runtime is the Ubuntu-based JRE image rather than Alpine, because the Kafka client's native zstd and snappy libraries have no Alpine (musl) builds for both `amd64` and `arm64`.
- **Small runtime image**: The runtime stage is a JRE, not a JDK, and only gets the jars, the start script and a log config.
  The build stage runs on the build host's platform, since the jars are platform-independent.
- **Existing start script**: The image starts Cruise Control the same way as a regular install, so `CRUISE_CONTROL_HEAP_OPTS`, `CRUISE_CONTROL_JVM_OPTS`, `JMX_PORT`, etc. work unchanged.
  The script `exec`s the JVM, so it receives `SIGTERM` when the container stops.
- **Fixed endpoint**: The REST API always listens on `0.0.0.0:9090`, overriding `webserver.http.port` and `webserver.http.address`.
- **Health check**: `GET /kafkacruisecontrol/state` serves as the liveness and readiness check for Compose and Kubernetes.
  The REST API only opens once Cruise Control has connected to Kafka and found the metrics reporter's topic, so the checks have to allow for a slow start: a startup probe in Kubernetes, `start_period` in Compose.
  With `webserver.security.enable=true`, the checks need the credentials of a user with the `USER` or `ADMIN` role.

#### Configuration

The image contains no Cruise Control configuration.
Users must provide their own, and can use environment variables on top of it.

**Config files (required)**: Provide a config directory at `/cc/config` with:

- `cruisecontrol.properties`,
- the capacity file (e.g. `capacityJBOD.json`) and any other files Cruise Control reads (e.g. `clusterConfigs.json`, and `brokerSets.json` while `BrokerSetAwareGoal` is in `goals`),
- optionally `cruise_control_jaas.conf`, which the start script picks up.

The easiest start is a copy of the repository's `config/` directory, with the values changed for the target cluster.
Without a config, the container fails at startup.

There are two ways to provide the directory:

- Mount it when starting the container, as in the example below.
- Build it into a custom image on top of this one:

  ```dockerfile
  FROM cruise-control
  COPY my-config/ /cc/config/
  ```

**Environment variables (optional)**:

- Any property can reference an environment variable with `${env:NAME}`, e.g. `bootstrap.servers=${env:BOOTSTRAP_SERVERS}`.
  This keeps per-environment values and secrets out of the config files.
- The start script reads JVM settings from variables such as `CRUISE_CONTROL_HEAP_OPTS`, `CRUISE_CONTROL_JVM_OPTS`, `CRUISE_CONTROL_JMX_OPTS` and `JMX_PORT`.
  The older `KAFKA_*` names still work but are deprecated.

```sh
docker run -p 9090:9090 \
  -v $(pwd)/my-config:/cc/config \
  -v cc-filestore:/cc/fileStore \
  -e BOOTSTRAP_SERVERS=kafka:9092 \
  -e CRUISE_CONTROL_HEAP_OPTS=-Xmx2G \
  cruise-control
```

`/cc/fileStore` is optional and keeps the failed-broker list across restarts.

**Future work**: Cruise Control could load default values from the repository's `config/` directory and let users override any property with an environment variable.
This proposal starts with user-provided config files because that is simpler and needs no changes to how Cruise Control reads its configuration.

#### Documentation

`docker/README.md` documents the image for users. A rough outline:

1. **Build the image**: Run this from the root of a git clone. Docker is the only prerequisite.

   ```sh
   docker build -t cruise-control .

   # Optionally, set the version of the jars
   docker build --build-arg VERSION=<version> -t cruise-control:<version> .
   ```

2. **Prerequisites**: The Kafka brokers need the Cruise Control metrics reporter with the default metric sampler. Cruise Control does not start until the reporter's topic exists.
3. **Provide your configuration**: The required files, and how to mount them or build them into a custom image.
4. **Pass environment variables**: `${env:NAME}` in `cruisecontrol.properties`, and the JVM variables that the start script reads.
5. **Run the image**: The `docker run` example above, the REST API port, logging and JMX.
6. **Persist state**: The `/cc/fileStore` volume.
7. **Image details**: Everything that is part of the image's contract (see [Compatibility](#compatibility)).

### Phase 2: Publish an official image

Publish the image from a dedicated GitHub Actions workflow (see [CI](#ci)).

- **Registry**: GHCR (`ghcr.io/cruise-control-for-kafka/cruise-control`), using the workflow's `GITHUB_TOKEN`.
- **Tags**: The release version (e.g. `3.1.0`) and `latest`.
  Release candidates (e.g. `3.1.0-rc1`) get only their version tag, never `latest`.
  Unreleased builds of the `main` branch get `main-<short commit hash>` (e.g. `main-95b3a1f`), and `main` always points to the newest of them.
  A `main-<short commit hash>` tag never moves to another image, but only the newest 30 are kept (see [CI](#ci)).
- **Architectures**: `linux/amd64` and `linux/arm64`.

### CI

One GitHub Actions workflow builds, scans and publishes the image:

| Trigger | Builds and scans | Pushes |
|:--------|:-----------------|:-------|
| Pull request that changes the `Dockerfile`, `.dockerignore`, `docker/` or the Gradle build | Yes | Nothing |
| Every push to `main` | Yes | `main-<short commit hash>` and `main` |
| Release, triggered the same way as `publish.yaml` (manually, with the release tag as input) | Yes | The release version, and `latest` unless it is a release candidate |

- **Version**: The workflow passes the version to the build as the `VERSION` build argument. Release builds check out the release tag and use it as the version.
- **CVE scan**: [Trivy](https://trivy.dev) scans the image before it is pushed.
  It covers both the `deb` packages of the base image and the jars in the image, i.e. Cruise Control's dependencies. It does not analyze Cruise Control's own source code.
  The build fails on `HIGH` and `CRITICAL` vulnerabilities that have a fix available.
  The workflow pins Trivy's action by commit SHA rather than by tag, since its tags were [compromised in March 2026](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23).
- **OCI labels**: The workflow adds the `source`, `version`, `revision` and `licenses` labels.
- **Base images**: The `Dockerfile` pins the base images by version and digest. Dependabot opens pull requests to update them, which the workflow then builds and scans like any other.
- **Cleanup**: After each push to `main`, a job deletes all but the newest 30 `main-<short commit hash>` images.
  It never deletes release versions, release candidates, `latest` or `main`.
  Behind each tag are untagged per-architecture images. The job deletes those together with their tag, and keeps the ones that the remaining tags use.

### Before publishing

The CI workflow above has to be in place, and the `Dockerfile` has to:

- Run as a non-root user that can write to `/cc/fileStore` and to `LOG_DIR` (default `/cc/logs`), which the start script creates.
- Pin its base images by version and digest.

## Affected/not affected projects

- **`cruise-control`**: Adds `Dockerfile`, `.dockerignore`, `docker/log4j2.properties`, `docker/README.md`, a GitHub Actions workflow for the image and a Dependabot config.
- **`cruise-control-proposals`**: Only this proposal.

## Compatibility

The change is additive: the Gradle build, start script, configuration format and JARs do not change.

The release notes only need the image name and tag.
`docker/README.md` documents the details that become part of the image's contract once it is published:

- image name and tags,
- working directory `/cc`, which relative paths in the config resolve against,
- `/cc/config` and `/cc/fileStore`,
- port `9090`,
- container user,
- Java runtime version.

## Rejected alternatives

N/A
