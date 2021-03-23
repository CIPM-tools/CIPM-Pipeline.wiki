First of all, please install **Maven **and **Gradle**, so that the respective commands are available from command line. See the instructions for Gradle [here](https://gradle.org/install/) and the instructions for Maven [here](https://maven.apache.org/install.html). In addition, you need **Docker ** installed and running.

The **first step** for setting up both case studies is identical. It is necessary to prepare the Docker images which includes threetasks:
1. Clone this repository on your local machine.
2. Navigate to the parent Gradle project within your favorite command line tool (the parent Gradle project is "cipm.consistency.root" within the cloned repository).
3. Execute `gradle prepareDocker` which builds all projects and creates the Docker image files for both case studies.

## TeaStore Setup
The following steps are necessary to setup the TeaStore case study together with our approach:
1. Navigate to the "cipm.consistency.tools.evaluation.docker" project within the parent project.
2. Further navigate to the "teastore" folder.
3. If you have never built the Docker images before (usually when you execute this steps for the first time), execute the scripts "built-cipm-images" and "built-teastore-images" (use the .sh scripts or the .bat scripts, depending on your operating system).

## CoCoME Setup
The following steps are necessary to setup the CoCoME case study together with our approach:
1. Navigate to the "cipm.consistency.tools.evaluation.docker" project within the parent project.
2. Further navigate to the "cocome" folder.