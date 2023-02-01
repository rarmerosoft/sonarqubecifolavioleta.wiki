# Welcome to the sonarqube cifo la violeta wiki!

## How to use SonarQube
```
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=<nombproject> \
  -Dsonar.host.url=<ip> \
  -Dsonar.login=<token>
```