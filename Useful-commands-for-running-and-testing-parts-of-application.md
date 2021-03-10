Some important commands are described in `save-deploy/README.md`. This page contains some other snippets useful for manual testing.

* Build and deploy preprocessor:
```bash
$ ./gradlew :save-preprocesssor:bootBuildImage
$ ./gradlew generateComposeFile
$ docker-compose -f build/docker-compose.yaml up -d preprocessor
```