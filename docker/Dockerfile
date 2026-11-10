FROM eclipse-temurin:21-jre-alpine-3.24

LABEL org.opencontainers.image.authors="Ofelia" \
      org.opencontainers.image.vendor="Ofelia" \
      org.opencontainers.image.title="Bonita" \
      org.opencontainers.image.url="https://www.ofelia.com" \
      org.opencontainers.image.documentation="https://documentation.ofelia.com" \
      org.opencontainers.image.source="https://github.com/bonitasoft/bonita-distrib"

# Execute instructions less likely to change first

# Install packages
RUN apk add --no-cache tzdata curl unzip bash su-exec jattach

RUN mkdir /opt/custom-init.d/

# create user to launch Bonita as non-root
RUN addgroup -S -g 1000 bonita \
 && adduser -u 1000 -S -G bonita -h /opt/bonita/ -s /sbin/nologin bonita

# Install Bundle

## ARGS and ENV required to download and unzip the toncat bundle
# use --build-arg key=value in docker build command to override arguments
ARG BONITA_VERSION
ARG BRANDING_VERSION
ARG BONITA_SHA256
ARG BASE_URL
ARG BONITA_URL
ARG PROGRADE_VERSION=1.1.1
ARG PROGRADE_JAR_SHA1="300d7ee29d79cc0ad8aad8e7abe17588ad3d33c5"

ENV BONITA_VERSION=${BONITA_VERSION:-10.3.0}
ENV BRANDING_VERSION=${BRANDING_VERSION:-2025.1-u0}
ENV BONITA_SHA256=${BONITA_SHA256:-44c078fad0ffeec0afac2bf512040be16af4b722369039fe3daef1c091594637}
ENV ZIP_FILE=BonitaCommunity-${BRANDING_VERSION}.zip
ENV BASE_URL=${BASE_URL:-https://search.maven.org/remotecontent?filepath=org/bonitasoft/distrib/bundle-tomcat}
ENV BONITA_URL=${BONITA_URL:-${BASE_URL}/${BONITA_VERSION}/bundle-tomcat-${BONITA_VERSION}.zip}

## Must copy files first because the bundle is either taken from url or from local /opt/files if present
RUN mkdir /opt/files
COPY files /opt/files

RUN if [ -f "/opt/files/BonitaCommunity-${BRANDING_VERSION}.zip" ]; then \
      echo "File already present in /opt/files"; \
    else \
      curl -fsSL ${BONITA_URL} -o /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip \
      && echo "$BONITA_SHA256 */opt/files/$ZIP_FILE" | sha256sum -c -; \
    fi \
  && unzip -q /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip -d /opt/bonita/ \
  && mv /opt/bonita/BonitaCommunity-${BRANDING_VERSION}/* /opt/bonita \
  && rmdir /opt/bonita/BonitaCommunity-${BRANDING_VERSION} \
  && rm -f /opt/files/BonitaCommunity-${BRANDING_VERSION}.zip \
  && mkdir -p /opt/bonita/conf/logs/ \
  && mkdir -p /opt/bonita/logs/ \
  && mv /opt/files/log4j2/log4j2-appenders.xml /opt/bonita/conf/logs/ \
  && mv /opt/bonita/server/conf/log4j2-loggers.xml /opt/bonita/conf/logs/ \
  && mkdir -p /opt/bonita/conf/prograde \
  && mv /opt/files/prograde.policy /opt/bonita/conf/prograde/ \
  && wget -nv -O pro-grade.jar https://repo1.maven.org/maven2/net/sourceforge/pro-grade/pro-grade/${PROGRADE_VERSION}/pro-grade-${PROGRADE_VERSION}.jar \
  && echo "${PROGRADE_JAR_SHA1}  pro-grade.jar" | sha1sum -c - \
  && mv pro-grade.jar /opt/bonita/server/lib/ext/pro-grade.jar \
  && chown -R bonita:bonita /opt/bonita \
  && chmod go+w /opt/ \
  && chmod -R +rX /opt \
  && chmod go+w /opt/bonita \
  && chmod 777 /opt/bonita/server/logs \
  && chmod 777 /opt/bonita/logs/ \
  && chmod 777 /opt/bonita/server/temp \
  && chmod 777 /opt/bonita/server/work \
  && chmod -R go+w /opt/bonita/server/conf \
  && chmod -R go+w /opt/bonita/server/bin \
  && chmod -R go+w /opt/bonita/server/lib/bonita \
  && chmod -R go+w /opt/bonita/setup

# ENV only required at runtime
ENV HTTP_API=false
ENV HTTP_API_USERNAME=http-api
ENV HTTP_API_PASSWORD=""
ENV MONITORING_USERNAME=monitoring
ENV MONITORING_PASSWORD=mon1tor1ng_adm1n
ENV JMX_REMOTE_ACCESS=false
ENV REMOTE_IP_VALVE_ENABLED=false
ENV PRO_GRADE=true
ENV PRO_GRADE_POLICY_PATH=/opt/bonita/conf/prograde

# Allow to redirect access logs to stdout:
ENV ACCESSLOGS_STDOUT_ENABLED=false
# Allow to redirect access logs to file:
ENV ACCESSLOGS_FILES_ENABLED=false
# If access log files enabled, where to put the access log files:
ENV ACCESSLOGS_PATH=/opt/bonita/logs
# access log files enabled, should we append new HOSTNAME directory to full path:
ENV ACCESSLOGS_PATH_APPEND_HOSTNAME=false
# max days access log files are conserved:
ENV ACCESSLOGS_MAX_DAYS=30
# AUDIT_LOG_STDOUT_ENABLED and AUDIT_LOG_FILES_ENABLED, not set by default: write the audit log (one JSON event per
# line) to standard output (default true) and to /opt/bonita/logs/audit.log (default false). When none is set,
# log4j2-appenders.xml is used as it is, and the default one writes the events on stdout.
# audit log files enabled, should we append new HOSTNAME directory to their path:
ENV AUDIT_LOG_APPEND_HOSTNAME=false
# max Http threads Tomcat will use to serve HTTP/1.1 requests:
ENV HTTP_MAX_THREADS=20

COPY templates /opt/templates

# exposed ports (Tomcat, JMX)
EXPOSE 8080 9000

# command to run when the container starts
ENTRYPOINT ["/__cacert_entrypoint.sh", "/opt/files/startup.sh"]
CMD ["/opt/bonita/server/bin/catalina.sh","run"]

