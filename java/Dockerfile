# Java runtime for Minecraft servers run by Craterium (https://github.com/Craterium/Craterium).
#
# Eclipse Temurin JRE on Ubuntu, plus tini as PID 1 and a non-root user.
# Nothing else: the server JAR and its files are mounted at /data.
#
#   docker build --build-arg JAVA_MAJOR=21 -t craterium/java:temurin-21 java/
ARG JAVA_MAJOR=21
FROM eclipse-temurin:${JAVA_MAJOR}-jre

ARG JAVA_MAJOR
# tini forwards SIGTERM to Java and reaps zombies; the panel stops servers through
# the console ("stop"), SIGTERM is the fallback
RUN apt-get update \
 && apt-get install -y --no-install-recommends tini \
 && apt-get upgrade -y \
 && rm -rf /var/lib/apt/lists/* \
 # the panel usually runs the container as the owner of the server folder;
 # this user is the default when it does not
 && groupadd --system --gid 10001 craterium \
 && useradd --system --uid 10001 --gid craterium --home-dir /data --no-create-home --shell /usr/sbin/nologin craterium \
 && mkdir /data && chown craterium:craterium /data

USER 10001:10001
WORKDIR /data
ENV CRATERIUM_JAVA_MAJOR=${JAVA_MAJOR}

# replaces the base image's certificate entrypoint: servers need no custom CAs,
# and it would try to write to the (read-only) root filesystem
ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["java", "-version"]

LABEL org.opencontainers.image.title="craterium-java" \
      org.opencontainers.image.description="Eclipse Temurin JRE for Minecraft servers managed by Craterium" \
      org.opencontainers.image.source="https://github.com/Craterium/images" \
      org.opencontainers.image.licenses="Apache-2.0"
