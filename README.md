# Craterium images

Container images used by [Craterium](https://github.com/Craterium/Craterium).

## `ghcr.io/craterium/java`

Java runtimes for Minecraft servers that Craterium runs with the Docker runtime.

| Tag | Java | Minecraft |
|---|---|---|
| `temurin-8` | 8 | up to 1.16.5 |
| `temurin-11` | 11 | forks and tools that need it |
| `temurin-17` | 17 | 1.17 to 1.20.4 |
| `temurin-21` | 21 | 1.20.5 to 1.21.x |
| `temurin-25` | 25 | 26.x |

Each tag also has dated, immutable versions: `temurin-21-20261130`.

What is inside: the official [Eclipse Temurin](https://adoptium.net) JRE image (Ubuntu), [tini](https://github.com/krallin/tini) as PID 1, and a non-root user `craterium` (UID/GID 10001). The working directory is `/data`, where Craterium mounts the server folder. Nothing else.

The images are rebuilt every Monday on the newest base image, signed with [cosign](https://github.com/sigstore/cosign) (keyless, GitHub OIDC) and published for `linux/amd64` and `linux/arm64` with an SBOM and provenance. Verify a pull:

```bash
cosign verify ghcr.io/craterium/java:temurin-21 \
  --certificate-identity-regexp '^https://github.com/Craterium/images/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

### How Craterium runs them

Craterium runs the container as the owner of the server folder, with a read-only root filesystem, a tmpfs `/tmp`, all capabilities dropped, `no-new-privileges`, a PID limit and a memory limit. CI runs the same way as a smoke test, so the images keep working under those restrictions.

Until these images are published, Craterium falls back to `eclipse-temurin:<major>-jre`.

### Build locally

```bash
docker build --build-arg JAVA_MAJOR=21 -t craterium/java:temurin-21 java/
```

## License

Apache-2.0. The images contain Eclipse Temurin (GPLv2 with the Classpath Exception) and Ubuntu packages under their own licenses.
