First of all, please install **Maven **and **Gradle**, so that the respective commands are available from command line. See the instructions for Gradle [here](https://gradle.org/install/) and the instructions for Maven [here](https://maven.apache.org/install.html). In addition, you need **Docker ** installed and running.

The **first step** for setting up both case studies is identical. It is necessary to prepare the Docker images which includes threetasks:
1. Clone this repository on your local machine.
2. Navigate to the parent Gradle project within your favorite command line tool (the parent Gradle project is "cipm.consistency.root" within the cloned repository).
3. Execute `gradle prepareDocker` which builds all projects and creates the Docker image files for both case studies.

## TeaStore Setup


## CoCoME Setup