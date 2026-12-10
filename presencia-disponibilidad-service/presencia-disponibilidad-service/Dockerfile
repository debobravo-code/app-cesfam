FROM eclipse-temurin:21-jre

RUN groupadd --gid 10001 cesfam && \
    useradd --uid 10001 --gid cesfam --no-create-home --shell /usr/sbin/nologin cesfam

WORKDIR /app

COPY target/presencia-disponibilidad-service-0.0.1-SNAPSHOT.jar app.jar

USER cesfam

EXPOSE 8082

ENTRYPOINT ["java", "-jar", "app.jar"]
