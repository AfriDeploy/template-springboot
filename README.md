# AfriDeploy Spring Boot Starter

Minimal Spring Boot 3.3.5 (Java 21) REST starter.

**Important — this repo ships a pre-built `app.jar` at the root, committed
to source control.** AfriDeploy's current Java build path does not run
Maven/Gradle itself (`internal/builds/runtime.go`'s generic Java Dockerfile
is `COPY . .` + `java -jar *.jar`, no compile step) — it expects a
ready-to-run jar to already exist in the repo. If you change `src/`, you
must rebuild locally (`mvn clean package`) and re-commit the resulting
`target/app.jar` over the root-level `app.jar` before AfriDeploy will pick
up your changes.

## Local development

```
mvn spring-boot:run
```

## Routes

- `GET /` — hello-world JSON response
- `GET /health` — health check

## Rebuilding `app.jar`

```
mvn -DskipTests clean package
cp target/app.jar ./app.jar
git add app.jar && git commit -m "rebuild app.jar"
```
