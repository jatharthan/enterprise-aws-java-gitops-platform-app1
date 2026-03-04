FROM eclipse-temurin:17-jre

# Simply the artifact path
ARG artifact=target/customer-portal.jar

WORKDIR /opt/app

COPY ${artifact} app.jar

# This should not be changed
ENTRYPOINT ["java","-jar","app.jar"]
