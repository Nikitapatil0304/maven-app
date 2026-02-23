🚀 Java Maven Application – CI/CD Ready Project

This project is a Java-based application built using Apache Maven and packaged as an executable JAR.
It is structured for CI/CD integration and production deployment.

📌 Project Details

Group ID: com.fortune.app

Artifact ID: my-app

Packaging: JAR

Java Version: 17+

Build Tool: Apache Maven

Main class:

com.fortune.app.App
🛠 Tech Stack

Java

Apache Maven

JUnit 5 (Testing)

⚙️ Build Instructions

Clone the repository:

git clone <your-repo-url>
cd my-app

Build the project:

mvn clean package

Generated JAR will be available in:

target/my-app-1.0-SNAPSHOT.jar

Run the application:

java -jar target/my-app-1.0-SNAPSHOT.jar
🔐 Version Enforcement

This project uses Maven Enforcer Plugin to ensure:

Minimum Maven version compliance

Required Java version compatibility

This prevents environment-related build failures in CI/CD pipelines.

🔄 CI/CD Ready

The project is structured to integrate easily with:

GitHub Actions

Jenkins

Docker-based deployments

AWS / Cloud environments

🎯 Key Highlights

Clean Maven project structure

Executable JAR packaging

Environment validation using Enforcer plugin

Production-ready build configuration
