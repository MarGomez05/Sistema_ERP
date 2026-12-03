# =====================================================================
# TAMACHIHUA-ERP · Backend (Spring Boot)
# Build multi-etapa: compila con Maven y ejecuta solo el JRE.
# =====================================================================

# ---------- Etapa 1: compilación ----------
FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace

# Se copia primero el POM para aprovechar la caché de dependencias.
COPY pom.xml ./
RUN mvn -B -q -Dmaven.test.skip=true dependency:go-offline

COPY src ./src
RUN mvn -B -Dmaven.test.skip=true package

# ---------- Etapa 2: ejecución ----------
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

# Usuario sin privilegios para ejecutar la aplicación.
RUN addgroup -S app && adduser -S app -G app

COPY --from=build /workspace/target/*.jar /app/app.jar
RUN chown -R app:app /app

USER app

EXPOSE 8080

ENV TZ=America/El_Salvador \
    JAVA_OPTS="-XX:MaxRAMPercentage=75 -Djava.security.egd=file:/dev/./urandom"

ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar /app/app.jar"]
