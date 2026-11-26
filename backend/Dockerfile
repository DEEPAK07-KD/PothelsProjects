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

FROM maven:3.9-eclipse-temurin-25 AS build
WORKDIR /app
COPY . .
RUN POM=$(find . -name pom.xml -not -path "*/target/*" | head -1) \
    && mvn -q -DskipTests -f "$POM" package \
    && mkdir -p /out \
    && cp "$(dirname "$POM")"/target/*.jar /out/app.jar

FROM eclipse-temurin:25-jre
WORKDIR /app
COPY --from=build /out/app.jar app.jar
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=70 -Xss512k"
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
