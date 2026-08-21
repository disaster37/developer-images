# syntax=docker/dockerfile:1.3-labs

FROM quay.io/webcenter/developer-image:golang-ubi10-latest

#labels for container catalog
LABEL summary="Logstash developer image"
LABEL description="Image to develop with logstash"
LABEL io.k8s.display-name="Logstash"



USER 0
ENV HOME=/home/tooling


## Logstash-filter-verifier

RUN <<EOF
set -euf -o pipefail

LOGSTASH_FILTER_VERIFIER_VERSION="1.6.3"
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
curl -sSLO "https://github.com/magnusbaeck/logstash-filter-verifier/releases/download/${LOGSTASH_FILTER_VERIFIER_VERSION}/logstash-filter-verifier_${LOGSTASH_FILTER_VERIFIER_VERSION}_linux_amd64.tar.gz"
echo "1ca1a278525361f0509fd560a295d16dc8d38d3a031256c61cd79f2eba31116a  logstash-filter-verifier_${LOGSTASH_FILTER_VERIFIER_VERSION}_linux_amd64.tar.gz" > SHA256SUMS
sha256sum -c SHA256SUMS 2>&1 | grep OK
tar xvz -C /usr/local/bin --strip-components=1 -f "logstash-filter-verifier_${LOGSTASH_FILTER_VERIFIER_VERSION}_linux_amd64.tar.gz"
chmod +x /usr/local/bin/logstash-filter-verifier
cd -
rm -rf "${TEMP_DIR}"
EOF

## Logstash / filebeat
COPY root/ /
RUN <<EOF
set -euf -o pipefail

# Verify latest 8.x versions at build time; these are the latest known patch versions
LOGSTASH_VERSION="1:8.18.1-1"
FILEBEAT_VERSION="8.18.1-1"
update-crypto-policies --set LEGACY
rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
dnf install -y java-21-openjdk-headless logstash-${LOGSTASH_VERSION} filebeat-${FILEBEAT_VERSION} diffutils findutils
# yamlfmt is intentionally omitted: it pins ruamel.yaml<0.18, which conflicts with the
# ansible-lint requirement (ruamel.yaml>=0.18.11) inherited from the base image and breaks it.
pip3 install black yamllint
EOF


USER 10001
ENV HOME=/home/user
