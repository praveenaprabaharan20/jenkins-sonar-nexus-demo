# Jenkins + SonarQube + Nexus Java Demo

A small Java 17 / Maven project for a Jenkins CI pipeline. Jenkins checks out this repository, compiles the code, runs JUnit tests, packages a JAR, runs SonarQube analysis, waits for the Quality Gate, and publishes the JAR to Nexus.

## Project structure

```text
jenkins-sonar-nexus-demo/
├── src/
│   ├── main/java/com/example/App.java
│   └── test/java/com/example/AppTest.java
├── .gitignore
├── Jenkinsfile
├── pom.xml
└── README.md
```

## Before running the Jenkins pipeline

Configure these items in your Jenkins environment:

1. A Jenkins agent with **JDK 17 and Maven 3.9+** available on `PATH`. The pipeline runs `mvn` directly. Running Maven in a separate temporary Docker container does not install Maven inside the Jenkins agent.
2. Jenkins plugins: Pipeline, Git, JUnit, Credentials Binding, and SonarQube Scanner for Jenkins.
3. In **Manage Jenkins → System → SonarQube servers**, add a server named exactly `SonarQube`.
4. Add a **Secret text** credential with ID `sonar-token` containing a SonarQube analysis token.
5. Configure a SonarQube webhook pointing to `http://jenkins:8080/sonarqube-webhook/` when Jenkins and SonarQube share the Docker Compose network. The Jenkins URL must be reachable from SonarQube.
6. Create a Maven **hosted** release repository in Nexus with repository name `student-releases`.
7. Create a Nexus deployment account with permission to add/read artifacts in that repository. Add it to Jenkins as a **Username with password** credential with ID `nexus-deploy`.
8. Ensure Jenkins can resolve and reach the Nexus hostname `nexus` on port `8081` from its Docker network. If your container/service name differs, update the repository URL in the Jenkinsfile.

The Jenkinsfile uses the exact credential IDs and SonarQube server name listed above. Do not commit passwords or tokens to GitHub.

## Test the project on EC2

From the project directory:

```bash
docker run --rm \
  -v "$PWD":/workspace \
  -w /workspace \
  maven:3.9-eclipse-temurin-21 \
  mvn -B clean verify
```

Expected result: `BUILD SUCCESS`.

The command uses a temporary Maven container. It tests the project but does not make Maven available inside the Jenkins container/agent.

The generated JAR is:

```text
target/jenkins-sonar-demo-1.0.0.jar
```

## Upload directly to GitHub (browser)

1. Sign in to GitHub and create a **new repository** named `jenkins-sonar-nexus-demo`.
2. Choose Public or Private according to your preference.
3. Do not initialize it with a README, `.gitignore`, or license, because this folder already contains those files.
4. Open the new empty repository.
5. Select **Add file → Upload files**.
6. Extract the downloaded ZIP on your computer.
7. Open the extracted `jenkins-sonar-nexus-demo` folder and select its contents: `src` folder, `.gitignore`, `Jenkinsfile`, `pom.xml`, and `README.md`.
8. Drag the selected items into GitHub's upload area. Upload the contents of the project folder, not the outer ZIP file and not an extra nested project folder.
9. Enter a commit message such as `Add Java Maven demo and Jenkins pipeline`.
10. Select **Commit changes**.

Verify that the repository root shows `src/`, `pom.xml`, `Jenkinsfile`, `.gitignore`, and `README.md`.

## Upload using Git from EC2 instead

After extracting/copying the project folder onto EC2:

```bash
cd ~/jenkins-sonar-nexus-demo
git init
git config user.name "Your Name"
git config user.email "you@example.com"
git add .
git commit -m "Add Java Maven demo and Jenkins pipeline"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/jenkins-sonar-nexus-demo.git
git push -u origin main
```

Replace `YOUR_USERNAME` and use GitHub's supported authentication method when prompted. Do not put a personal access token directly in the remote URL or commit it to the repository.

If you already created the GitHub repository and it contains commits, avoid overwriting its history; clone it first or reconcile the histories before pushing.

## Create the Jenkins job

1. In Jenkins, select **New Item**.
2. Enter `Java-CI-CD-Pipeline` and choose **Pipeline**.
3. Under **Pipeline**, set **Definition** to `Pipeline script from SCM`.
4. Set SCM to `Git`.
5. Enter your GitHub repository URL.
6. For a public repository, credentials can be `None`.
7. Set branch specifier to `*/main`.
8. Set script path to `Jenkinsfile`.
9. Save and select **Build Now**.

## Expected pipeline stages

1. Checkout
2. Build
3. Unit Test
4. Package
5. SonarQube Analysis
6. Quality Gate
7. Publish to Nexus

After a successful run, verify the analysis in SonarQube and the JAR/POM under the `student-releases` repository in Nexus.

## Important lab notes

- The sample app is intentionally small; a default SonarQube Quality Gate may pass without much code coverage.
- The Quality Gate stage requires the SonarQube webhook. Without it, `waitForQualityGate` may time out.
- Re-publishing the same Maven release version can fail because release repositories commonly reject redeployment. Increment the version in `pom.xml` for another release.
- The example uses HTTP for an isolated lab network. Use HTTPS and appropriately scoped credentials in real environments.
- This pipeline builds, checks and publishes an artifact. It does not deploy the application to a running server or Kubernetes cluster.
