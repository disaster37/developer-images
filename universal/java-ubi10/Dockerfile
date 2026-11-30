# syntax=docker/dockerfile:1.3-labs

FROM quay.io/webcenter/developer-image:base-ubi10-latest

LABEL summary="Java developer image"
LABEL description="Image to develop with java"
LABEL io.k8s.display-name="Java"

ENV HOME=/home/tooling

# Java
# NOTE: get.sdkman.io regenerates this bootstrap script on every SDKMAN CLI
# release. When SDKMAN is updated upstream the pinned SHA-256 below must be
# refreshed, otherwise the checksum check fails.
RUN curl -fsSL "https://get.sdkman.io/?rcupdate=false" -o /tmp/sdkman-install.sh \
    && echo "434360efbde4d2ee31940ff28130fc6ec66121f1e1afc84aa37504752c4babb0  /tmp/sdkman-install.sh" | sha256sum -c - 2>&1 | grep OK \
    && bash /tmp/sdkman-install.sh \
    && rm -f /tmp/sdkman-install.sh \
    && bash -c ". /home/tooling/.sdkman/bin/sdkman-init.sh \
             && sed -i "s/sdkman_auto_answer=false/sdkman_auto_answer=true/g" /home/tooling/.sdkman/etc/config \
	     && sed -i "s/sdkman_auto_env=false/sdkman_auto_env=true/g" /home/tooling/.sdkman/etc/config \
             && sdk install java 8.0.472-tem \
             && sdk install java 11.0.29-tem \
             && sdk install java 17.0.17-tem \
             && sdk install java 21.0.9-tem \
             && sdk install java 23.0.2-tem \
             && sdk install java 25.0.1.r25-mandrel \
             && sdk default java 17.0.17-tem \
             && sdk install gradle \
             && sdk install maven \
             && sdk install jbang \
             && sdk flush archives \
             && sdk flush temp" \
         && chgrp -R 0 /home/tooling && chmod -R g=u /home/tooling

# sdk home java <version>
ENV JAVA_HOME_8=/home/tooling/.sdkman/candidates/java/8.0.472-tem
ENV JAVA_HOME_11=/home/tooling/.sdkman/candidates/java/11.0.29-tem
ENV JAVA_HOME_17=/home/tooling/.sdkman/candidates/java/17.0.17-tem
ENV JAVA_HOME_21=/home/tooling/.sdkman/candidates/java/21.0.9-tem
ENV JAVA_HOME_23=/home/tooling/.sdkman/candidates/java/23.0.2-tem
ENV JAVA_HOME_25=/home/tooling/.sdkman/candidates/java/25.0.1.r25-mandrel

# Java-related environment variables are described and set by ${PROFILE_EXT}, which will be loaded by ~/.bashrc
# To make Java working for dash and other shells, it needs to initialize them in the Dockerfile.
ENV SDKMAN_CANDIDATES_API="https://api.sdkman.io/2"
ENV SDKMAN_CANDIDATES_DIR="/home/tooling/.sdkman/candidates"
ENV SDKMAN_DIR="/home/tooling/.sdkman"
ENV SDKMAN_VERSION="5.20.0"

ENV GRADLE_HOME="/home/tooling/.sdkman/candidates/gradle/current"
ENV JAVA_HOME="/home/tooling/.sdkman/candidates/java/current"
ENV MAVEN_HOME="/home/tooling/.sdkman/candidates/maven/current"

ENV GRAALVM_HOME=/home/tooling/.sdkman/candidates/java/25.0.1.r25-mandrel

ENV PATH="/home/tooling/.local/share/coursier/bin:/home/tooling/.sdkman/candidates/gradle/current/bin:/home/tooling/.sdkman/candidates/java/current/bin:/home/tooling/.sdkman/candidates/maven/current/bin:/home/tooling/.krew/bin:$PATH"

USER 0

# Scala (pinned to immutable commits + content-hash verified)
RUN <<EOF
set -euf -o pipefail
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
curl -fsSL "https://raw.githubusercontent.com/coursier/coursier/eba99658585265d881f207bda10e06ada11ab0d8/coursier" -o cs
curl -fsSL "https://raw.githubusercontent.com/dwijnand/sbt-extras/aefe8ae5982ad5b4aee01fd11bc8c021b7888c1e/sbt" -o sbt
curl -fsSL "https://raw.githubusercontent.com/lefou/millw/8d89314ef7c770a8dbd83ec2b83da7ac178e3eec/millw" -o mill
echo "631e8fbc1a3beb71a7130539b3b01852cfbe02edb94c5e9c6785981a0aee1e9c  cs" > SHA256SUMS
echo "44e5b53d7faa236e2e400fe180e21032a9873ebfd68b38f0f405bfd38f15fccc  sbt" >> SHA256SUMS
echo "14fccb8eb757fe9d6271e15755c581f87facca2cfe5c0df372ad9f057e6f805f  mill" >> SHA256SUMS
sha256sum -c SHA256SUMS 2>&1 | grep OK
install -m 0755 cs /usr/local/bin/cs
install -m 0755 sbt /usr/local/bin/sbt
install -m 0755 mill /usr/local/bin/mill
cd -
rm -rf "${TEMP_DIR}"
EOF

USER 10001
ENV HOME=/home/user
