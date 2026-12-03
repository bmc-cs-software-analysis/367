FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

# Java 8 (required by Symbolic PathFinder), plus tools to fetch the JPF zips
RUN apt-get update && apt-get install -y \
    openjdk-8-jdk \
    unzip \
    wget \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

ENV JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
ENV PATH="$JAVA_HOME/bin:$PATH"

# Download and unzip jpf-core, jpf-symbc, and the HW09 targets
WORKDIR /opt/jpf
ARG RELEASE=https://github.com/bmc-cs-software-analysis/367/releases/download/hw09-jpf
RUN wget -q $RELEASE/jpf-core.zip && \
    wget -q $RELEASE/jpf-symbc.zip && \
    wget -q -O targets.zip $RELEASE/lab9-targets.zip && \
    unzip -q jpf-core.zip && unzip -q jpf-symbc.zip && unzip -q targets.zip -d targets && \
    rm -rf *.zip __MACOSX targets/__MACOSX

# Make sure the two JPF folders end up at /opt/jpf/jpf-core and /opt/jpf/jpf-symbc
RUN for d in jpf-core jpf-symbc; do \
        if [ ! -d "/opt/jpf/$d" ]; then \
            mv "$(find /opt/jpf -maxdepth 3 -type d -name $d | head -1)" "/opt/jpf/$d"; \
        fi; \
    done && \
    test -f /opt/jpf/jpf-core/build/RunJPF.jar

# JPF configuration (replaces the manual ~/.jpf/site.properties step)
RUN mkdir -p /root/.jpf && printf '%s\n' \
    'jpf-core=/opt/jpf/jpf-core' \
    'jpf-symbc=/opt/jpf/jpf-symbc' \
    'extensions+=,jpf-symbc' > /root/.jpf/site.properties

# Native solver libraries shipped with jpf-symbc
ENV LD_LIBRARY_PATH=/opt/jpf/jpf-symbc/lib

# Shortcut: `jpf Target.jpf` instead of `java -jar .../RunJPF.jar Target.jpf`
RUN printf '#!/bin/bash\nexec java -jar /opt/jpf/jpf-core/build/RunJPF.jar "$@"\n' > /usr/local/bin/jpf && \
    chmod +x /usr/local/bin/jpf

WORKDIR /src
CMD ["/bin/bash"]
