FROM maven:3.10.2@sha256:6cf6dbf7adbc1b36134edad7a1f0f0b3c1b2426f0ad9d1816e8aced6cee814c8

HEALTHCHECK NONE

SHELL ["/bin/bash", "-euo", "pipefail", "-c"]

# The Maven wrapper (mvnw) needs unzip to install the .zip distribution whose
# checksum is in maven-wrapper.properties. Without unzip, it downloads the
# .tar.gz distribution instead, which fails the checksum validation.
RUN apt-get update \
    && apt-get install -y --no-install-recommends unzip=6.0-29ubuntu1 \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

COPY maven-check-versions.sh /opt/maven-check-versions.sh

RUN chmod ugo+rx /opt/maven-check-versions.sh

ARG MAVEN_OPTS="-Dhttps.protocols=TLSv1.2 -Dmaven.repo.local=/opt/maven/.m2/repository -Dorg.slf4j.simpleLogger.log.org.apache.maven.cli.transfer.Slf4jMavenTransferListener=WARN -Djava.awt.headless=true"
ENV MAVEN_OPTS="${MAVEN_OPTS}"

ARG MAVEN_CLI_OPTS="--batch-mode --errors --fail-at-end --show-version -DinstallAtEnd=true -DdeployAtEnd=true"
ENV MAVEN_CLI_OPTS="${MAVEN_CLI_OPTS}"

RUN mkdir -m 777 /opt/maven

ARG MAVEN_USER_HOME="/opt/maven/.m2"
ENV MAVEN_USER_HOME="${MAVEN_USER_HOME}"

USER ubuntu

WORKDIR /opt/project

ENTRYPOINT ["/opt/maven-check-versions.sh"]

CMD []
