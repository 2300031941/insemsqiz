# Use OpenJDK 8 as base image
FROM openjdk:8-jdk-alpine

# Set working directory
WORKDIR /app

# Copy Maven wrapper and pom.xml
COPY mvnw .
COPY mvnw.cmd .
COPY pom.xml .
COPY .mvn .mvn

# Copy source code
COPY src ./src

# Make mvnw executable
RUN chmod +x mvnw

# Build the application
RUN ./mvnw clean package -DskipTests

# Expose port
EXPOSE 9096

# Run the application
CMD ["java", "-jar", "target/quiz-builder-backend-0.0.1-SNAPSHOT.jar"]