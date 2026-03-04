# Use OpenJDK 17 as the base image to run Java applications
FROM openjdk:17-jdk-slim

# Set the working directory inside the container to /app
# All commands will run inside this folder
WORKDIR /app

# Copy the compiled Spring Boot JAR file from the target folder
# into the container and rename it as app.jar
COPY target/demo-0.0.1-SNAPSHOT.jar app.jar

# Inform Docker that the application will use port 8080
# This is the port where the Spring Boot server runs
EXPOSE 8080

# Command to run when the container starts
# This runs the Spring Boot application using Java
ENTRYPOINT ["java","-jar","app.jar"]