## Developing
All SEU as Code plugins are implemented in Groovy, currently against version 2.3.3. Technically, it is possible to implement a plugin in Java, but this project is about promoting Groovy as a tooling language.

The plugin code should be developed to be compatible with JDK6. The `sourceCompatibility` and the `targetCompatibility` are set to 1.6 by default.


## Licensing
All source files should begin with the SEU as Code license header. The license is MIT. You do not need to insert the header manually, instead use the `license-gradle-plugin` tasks:
```bash
gradlew :seuac-base-plugin:licenseFormat
```


## Building
For building the SEU as Code plugins, please use the provided Gradle wrapper. Currently we use version 2.0. The build is multi-project. If you intend to build a plugin individually, you can issue something like:
```bash
gradlew :seuac-base-plugin:build
```


## Testing
All unit and integration tests for a plugin should be implemented using the Spock framework. The required test dependencies (Junit, Spock, Hamcrest) are provided to all `subprojects` by the master build file.


## Publishing
In order to publish a SEU as Code plugin to our QAware SEU Nexus repository successfully there are two prerequisites:
- You need to set the plugins version to a stable version number. The publishing of SNAPSHOTs is not allowed.
- You need a user account with publishing permission for the QAware SEU nexus repository.

If you fulfill these requirements, you can publish your plugin artifact using the publish task:
```bash
gradlew :seuac-base-plugin:publish -PqawareUsername=<username> -PqawarePassword=<password>
```