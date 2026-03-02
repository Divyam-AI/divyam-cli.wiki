# Contributing to CLI

## Table of Contents

- [Modules](#modules)
- [Gradle Tasks](#gradle-tasks)
  - [Generate the Divyam Client](#generate-the-divyam-client)
  - [Compile and Run CLI](#compile-and-run-cli)
  - [Build Native Binary](#build-native-binary)
  - [Build DEB and RPM Artifacts](#build-deb-and-rpm-artifacts)
  - [Clean All Generated Artifacts](#clean-all-generated-artifacts)

---

The CLI uses Kotlin as the primary language for both development and build. The build system uses [Gradle](https://docs.gradle.org/current/userguide/userguide.html) with [Kotlin DSL](https://docs.gradle.org/current/userguide/kotlin_dsl.html).

You can use any IDE that supports Kotlin and Gradle. For example:
- [IntelliJ](https://www.jetbrains.com/idea/)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Cursor](https://cursor.com/)
- [Eclipse](https://www.eclipse.org/downloads/)

## Modules
The project consists of the following modules:
- [client](https://github.com/Divyam-AI/divyam-cli/tree/main/client/) - The ktor based Kotlin client for accessing Divyam REST services
- [cli](https://github.com/Divyam-AI/divyam-cli/tree/main/cli) - The Divyam CLI
- [mock](https://github.com/Divyam-AI/divyam-cli/tree/main/cli) - A mock 
  implementation of Divyam API for testing.

## Gradle tasks
Gradle build tool can be run from the repository root as:
```shell
./gradlew 
```

### Generate the Divyam client
 
The divyam client is auto generated using the Divyam [openapi specification](../blob/main/client/specs/openapi.json).

The client is always generated as a part of the build process. To generate the client code manually run

```shell
cd client
../gradlew openApiGenerate
```

### Compile and run CLI
This is a quick way to test/troubleshoot the CLI using Gradle. From the 
`cli` folder with args set to Divyan CLI args, run:
```shell
../gradlew run args="--help"
../gradlew run --args="model-info ls -e $DIVYAM_ENDPOINT -u $DIVYAM_ADMIN_USER -p $DIVYAM_ADMIN_PASSWD --org-id $DIVYAM_ORG_ID --service-account-id $DIVYAM_SA_ID"
```

### Build native binary
For testing the native binary, generate the native binary , from the
repository root, using the following command:
```shell
./gradlew nativeCompile
```

The generated binary will be created here: `cli/build/native/nativeCompile/divyam`

From repository root you can execute the binary as:
```shell
cli/build/native/nativeCompile/divyam
```

### Build DEB and RPM artifacts
Run the following from the repository root to generate deb and rpm artifacts

```shell
./gradlew deb rpm
```

The distribution packages will be located in `cli/build/distributions` folder.

### Clean all generated artifacts
Run the following from the repository root
```shell
./gradlew clean
```