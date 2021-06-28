## (I) Setup Project using Eclipse and Gradle
The following steps are necessary to set up a development environment for the project:
1. Installation of the Java Development Kit (JDK); version 13 is recommended.
2. Installation of the Eclipse IDE, required features are Gradle and EMF integration. Therefore we recommend to use the "Eclipse IDE for Enterprise Java Developers" and the release "2020-12" (see [Eclipse IDE for Enterprise Java Developers - Release 2020-12](https://www.eclipse.org/downloads/packages/release/2020-12/r/eclipse-ide-enterprise-java-developers)). You should also use the newest version of Gradle (at development time this was 6.4.1) to build the project within Eclipse.
3. **Optional:** In order to be able to open and edit all Ecore models, it is necessary to install the Palladio Component Model (PCM) as Eclipse plugin. See the following instructions: [PCM Installation](https://sdqweb.ipd.kit.edu/wiki/PCM_Installation); version 4.1.0 has been used during development.
4. Install [Lombok](https://projectlombok.org/) into your Eclipse IDE by downloading the installer from the referenced page and point it to your Eclipse location. More detailed instructions can be found [here](https://howtodoinjava.com/automation/lombok-eclipse-installation-examples/).
5. Clone this repository.
6. Import the Gradle projects by selecting the following menu item of Eclipse: File → Import and in the following list select "Existing Gradle project". In the following dialog, point to the directory “cipm.consistency.root” of the cloned repository (step 5).
7. Complete the import and wait until it is finished. After that, all subprojects should be available and no build errors should occur.

## (II) Starting the Application

***
**IMPORTANT**

Many parts of the implementation depend on the automated validation of the architectural models. The validation requires a running instance of the Headless-PCM Simulator (setup is explained [here](https://github.com/dmonsch/PCM-Headless/wiki)).
***

```yaml
---
project:
  rootPath: "./"
  sourceFolders:
  - "src/main/java"
models:
  repositoryPath: "models/teastore/teastore.repository"
  systemPath: "models/teastore/teastore.system"
  usagePath: "models/teastore/teastore.usagemodel"
  allocationPath: "models/teastore/teastore.allocation"
  envPath: "models/teastore/teastore.resourceenvironment"
  instrumentationModelPath: "models/teastore/teastore.imm"
  correspondencePath: "models/teastore/teastore.correspondences"
  runtimeEnvironmentPath: "models/teastore/teastore.rem"
entry:
  slidingWindowSize: 1000
  slidingWindowTrigger: 180
vfl:
  url: "127.0.0.1"
  port: 8080
  simulationTime: 1000000
  measurements: 10000
  validationShare: 0.1
calibration:
  powDepth: 2
validationPredicates:
  condition: "AND"
  value: 0.0
  rules:
  - id: "kstest"
    operator: "less"
    value: 0.15
  - id: "avg_rel"
    operator: "less"
    value: 0.2
``` 