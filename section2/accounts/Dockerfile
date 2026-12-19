
#base image java on docker hub we build everything on it

FROM eclipse-temurin:21-jdk
# Who made this image
LABEL "org.opencontainers.image.authors"="itenahmed"

# Copy the jar from my laptop into the image
COPY target/accounts-0.0.1-SNAPSHOT.jar accounts-0.0.1-SNAPSHOT.jar

# Command that runs when the container starts
# start the app when the container starts
ENTRYPOINT ["java", "-jar", "accounts-0.0.1-SNAPSHOT.jar"]