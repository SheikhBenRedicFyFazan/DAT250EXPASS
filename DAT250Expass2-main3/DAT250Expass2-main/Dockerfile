# ----------- Build Stage -----------
FROM gradle:8.5-jdk21 AS builder

WORKDIR /app

# Copy Gradle wrapper and build files
COPY build.gradle.kts settings.gradle.kts gradlew /app/
COPY gradle /app/gradle

# Copy source code
COPY src /app/src

# Build the application
RUN ./gradlew bootJar --no-daemon

# Runtime Stage
FROM eclipse-temurin:21-jre

# Create non-root user
RUN useradd -m guest

WORKDIR /app

# Copy the built JAR from the builder stage
COPY --from=builder /app/build/libs/*.jar app.jar

# Change ownership and switch user
RUN chown guest:guest /app/app.jar
USER guest

# Run the Spring Boot app
CMD ["java", "-jar", "app.jar"]
