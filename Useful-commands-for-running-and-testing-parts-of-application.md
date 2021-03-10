Build and deploy preprocessor:
```bash
$ ./gradlew :save-preprocesssor:bootBuildImage
$ ./gradlew generateComposeFile
$ docker-compose -f build/docker-compose.yaml up -d preprocessor
```