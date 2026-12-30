# Relay

Local Java 21 Spring Boot scaffold for simulated cash distributions. Use fictional data only.
Requires JDK 21, Docker with Compose and internet access for dependency downloads.

## First run on Linux

Generate the wrapper once with Gradle 8.14.3 or use this container from the project root.

```sh
docker run --rm -u "$(id -u):$(id -g)" -e GRADLE_USER_HOME=/tmp/gradle -v "$PWD:/project" -w /project gradle:8.14.3-jdk21 gradle wrapper
./gradlew test
docker compose up -d --wait
./gradlew bootRun
```

Open http://localhost:8080/actuator/health in a browser. Stop with Ctrl+C and run
`docker compose down`. Tests start a separate PostgreSQL container.

## REL-002

Start in src/main/java/com/relay/distribution. Write a plain Java test in the
matching test package for initiating a draft twice. Decide how the second
call should behave. Keep this exercise independent of HTTP and persistence.
Add Flyway migrations under src/main/resources/db/migration when modelling persistence.
No business endpoints or schema have been implemented yet.
