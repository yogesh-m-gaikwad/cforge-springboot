# cforge-springboot

Spring Boot service stack for CircuitForge.

## Structure

```text
cforge-springboot/
  services/
    auth/       # active service (bootstrapped)
    workspace/  # planned
    project/    # planned
    drawing/    # planned
    analysis/   # planned
    export/     # planned
    collab/     # planned
  pom.xml       # parent multi-module build
```

## Build

From repo root:

```bash
./mvnw clean test
```

Build only auth service:

```bash
./mvnw -pl services/auth -am clean test
```

Run auth service:

```bash
./mvnw -pl services/auth spring-boot:run
```

Windows PowerShell:

```powershell
.\mvnw.cmd -pl services/auth spring-boot:run
```

## Contract Alignment

- Follow `cforge-core` contracts.
- Keep behavior aligned with `cforge-nestjs` reference stack.
- Route traffic through `cforge-gateway`.
