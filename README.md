# COMP301 practice project

Post-lab AI-assisted practice implementation; not an independently authored assignment submission. Build and runtime tests have not been verified. Original inventory service source retained.

## Run
Install Java 21 and Maven. Open two terminals in the respective project folders and run `mvn spring-boot:run`, inventory first (8081), then vehicle service (8080). H2 console: http://localhost:8080/h2-console, JDBC URL `jdbc:h2:mem:vehiclesdb`, user `sa`, empty password. The supplied Spring Boot version is retained.

## Test
Run requests in `requests.http` in IntelliJ HTTP Client in order on a fresh database. Expected statuses are comments, not measured results. Stop inventory and repeat the successful appointment request to check 503.
