# FROM eclipse-temurin:21-jdk AS build
# WORKDIR /app
# COPY . .
# RUN chmod +x mvnw
# RUN ./mvnw -DskipTests clean package

# FROM eclipse-temurin:21-jre
# WORKDIR /app
# COPY --from=build /app/target/*.jar app.jar
# EXPOSE 8080
# ENTRYPOINT ["java", "-jar", "app.jar"]

FROM eclipse-temurin:25-jdk AS build
WORKDIR /app
COPY projectpothels/ .
RUN chmod +x mvnw && ./mvnw -q -DskipTests package

FROM eclipse-temurin:25-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=70 -Xss512k"
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
