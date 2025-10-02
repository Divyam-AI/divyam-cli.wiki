The CLI uses Kotlin as the primary language for both development and build. The build system uses [Gradle](https://docs.gradle.org/current/userguide/userguide.html) with [Kotlin DSL](https://docs.gradle.org/current/userguide/kotlin_dsl.html).

You can use any IDE that supports Kotlin and Gradle. For example:
- [IntelliJ](https://www.jetbrains.com/idea/)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Cursor](https://cursor.com/)
- [Eclipse](https://www.eclipse.org/downloads/)

## Modules
The project consists of two modules:
- [client](https://github.com/Divyam-AI/divyam-cli/tree/main/client/) - The ktor based Kotlin client for accessing Divyam REST services
- [cli](https://github.com/Divyam-AI/divyam-cli/tree/main/cli) - The Divyam CLI

## Gradle tasks
Gradle build tool can be run from the repository root as:
```shell
./gradlew 
```

### Sync data model
The client uses data models from the Git submodules located in the [data-model-sync](https://github.com/Divyam-AI/divyam-cli/tree/main/client/data-model-sync) folder. This has two modules:
- divyam-api - which is the Divyam router controller repository
- divyam-libs - which is the Divyam python libs repository

These are set to use the main branch. However, you can check out and move them to a commit that you want for development using `git checkout` and `git pull` commands.

To import the python models from these to the Kotlin client, from the 
repository root, run:
```shell
./gradlew generateDataModels
```

### Compile and run CLI
This is a quick way to test/troubleshoot the CLI using Gradle. From the 
`cli` folder with args set to Divyan CLI args, run:
```shell
../gradlew run args="--help"
../gradlew run --args="model-info ls -e $DIVYAM_ENDPOINT \ 
-u $DIVYAM_ADMIN_USER -p $DIVYAM_ADMIN_PASSWD --org-id $DIVYAM_ORG_ID --service-account-id $DIVYAM_SA_ID"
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