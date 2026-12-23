# syntax=docker/dockerfile:1.3-labs

FROM quay.io/devfile/base-developer-image:ubi10-latest
LABEL maintainer="disaster37"

ENV HOME=/home/tooling
USER 0

# $PROFILE_EXT contains all additions made to the bash environment
ENV PROFILE_EXT=/etc/profile.d/udi_environment.sh
RUN touch ${PROFILE_EXT} && chown 10001 ${PROFILE_EXT}

# brotli is required to run che-code.
# compat-openssl11 was required on el9 for che-code; on el10 it may not be available.
# Attempt install; if it fails, continue (el10 ships openssl 3.x).
RUN dnf update -y && \
    dnf install -y bash bash-completion iputils brotli && \
    (dnf install -y compat-openssl11 || echo "WARNING: compat-openssl11 not available on el10, skipping") && \
    dnf clean all

# CLI tools: sshpass & tree (not packaged in UBI/EPEL 10; install from CentOS Stream 10)
# fd-find (provides the `fd` binary) is available in EPEL 10
RUN <<EOF
set -euf -o pipefail
dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm
dnf install -y fd-find
# tree & sshpass are not packaged in UBI/EPEL 10; install from CentOS Stream 10.
# dnf does not verify signatures of directly-installed RPM files (localpkg_gpgcheck
# defaults to off), so pin and verify SHA-256 digests before installation.
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
curl -sSLO https://mirror.stream.centos.org/10-stream/BaseOS/x86_64/os/Packages/tree-2.1.0-8.el10.x86_64.rpm
curl -sSLO https://mirror.stream.centos.org/10-stream/AppStream/x86_64/os/Packages/sshpass-1.09-9.el10.x86_64.rpm
echo "2c95758ecc0ee3c3d49a4de46eace94ee260e125f2763f6ffc5c66c08cfaca36  tree-2.1.0-8.el10.x86_64.rpm" > SHA256SUMS
echo "02a611d1f1d700b0f853f30d875b5a2e8b599bcc0d2eb57a48e83979f80e03b5  sshpass-1.09-9.el10.x86_64.rpm" >> SHA256SUMS
sha256sum -c SHA256SUMS 2>&1 | grep OK
dnf install -y ./tree-2.1.0-8.el10.x86_64.rpm ./sshpass-1.09-9.el10.x86_64.rpm
cd -
rm -rf "${TEMP_DIR}"
dnf clean all
EOF

# Python 3.13 (el10 default) + nss_wrapper
RUN dnf -y install python3 python3-devel python3-setuptools python3-pip nss_wrapper && \
    dnf -y clean all --enablerepo='*'
RUN cd /usr/bin \
    && if [ ! -L python ]; then ln -s python3 python; fi \
    && if [ ! -L pydoc ]; then ln -s pydoc3 pydoc; fi \
    && if [ ! -L python-config ]; then ln -s python3-config python-config; fi
RUN pip install pylint yq
RUN <<EOF
set -euf -o pipefail
UV_VERSION=0.12.5
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
curl -sSLO "https://github.com/astral-sh/uv/releases/download/${UV_VERSION}/uv-x86_64-unknown-linux-gnu.tar.gz"
curl -sSLO "https://github.com/astral-sh/uv/releases/download/${UV_VERSION}/uv-x86_64-unknown-linux-gnu.tar.gz.sha256"
sha256sum -c "uv-x86_64-unknown-linux-gnu.tar.gz.sha256" 2>&1 | grep OK
tar xzf "uv-x86_64-unknown-linux-gnu.tar.gz"
mkdir -p /home/tooling/.local/bin
install -m 0755 "uv-x86_64-unknown-linux-gnu/uv" /home/tooling/.local/bin/uv
install -m 0755 "uv-x86_64-unknown-linux-gnu/uvx" /home/tooling/.local/bin/uvx
cd -
rm -rf "${TEMP_DIR}"
EOF

## direnv
RUN <<EOF
set -euf -o pipefail
DIRENV_VERSION=2.37.1
TEMP_DIR="$(mktemp -d)"
curl -L https://github.com/direnv/direnv/releases/download/v${DIRENV_VERSION}/direnv.linux-amd64 -o "${TEMP_DIR}/direnv.linux-amd64"
echo "1f1b93dd6f38523fde26dfac96151ef9d31a374e3005cd3345fb93555ae0c9b5  direnv.linux-amd64" > "${TEMP_DIR}/SHA256SUMS"
(cd "${TEMP_DIR}" && sha256sum -c SHA256SUMS 2>&1 | grep OK)
install -m 0755 "${TEMP_DIR}/direnv.linux-amd64" /usr/bin/direnv
rm -rf "${TEMP_DIR}"
EOF

## Jfrog cli
RUN <<EOF
set -euf -o pipefail

JFROG_VERSION=1.54.1
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
curl -fL "https://releases.jfrog.io/artifactory/jfrog-cli/v1/${JFROG_VERSION}/jfrog-cli-linux-amd64/jfrog" -o jfrog
curl -fL "https://releases.jfrog.io/artifactory/jfrog-cli/v1/${JFROG_VERSION}/jfrog-cli-linux-amd64/jfrog.sha256" -o jfrog.sha256
# File jfrog.sha256 has invalid format to be checked with sha256sum (hash only, no filename).
echo "$(cat jfrog.sha256)  jfrog" > jfrog.sha256
sha256sum -c jfrog.sha256 2>&1 | grep OK
install -m 0755 jfrog /usr/local/bin/jfrog
cd -
rm -rf "${TEMP_DIR}"
EOF

## dagger.io
RUN <<EOF
set -euf -o pipefail
curl -fsSL https://dl.dagger.io/dagger/install.sh | DAGGER_VERSION=1.0.0 BIN_DIR=/usr/local/bin sh
EOF

## docker (docker-ce el10 repo confirmed available)
RUN <<EOF
set -euf -o pipefail

dnf install -y yum-utils
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
# docker-ce on el10 requires iptables-nft, which is not packaged in UBI/EPEL 10; install from CentOS Stream 10.
# dnf does not verify signatures of directly-installed RPM files, so pin and verify SHA-256 digests first.
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
curl -sSLO https://mirror.stream.centos.org/10-stream/BaseOS/x86_64/os/Packages/iptables-libs-1.8.11-16.el10.x86_64.rpm
curl -sSLO https://mirror.stream.centos.org/10-stream/AppStream/x86_64/os/Packages/iptables-nft-1.8.11-16.el10.x86_64.rpm
echo "1f39ec54d5e2a652b92cec991c6a14c7b87de2694f40391bb4892634a770b275  iptables-libs-1.8.11-16.el10.x86_64.rpm" > SHA256SUMS
echo "59557f59ed94ebd914350b5b9515c1d7e25a89e83b58b725ba0311f6279fd6b6  iptables-nft-1.8.11-16.el10.x86_64.rpm" >> SHA256SUMS
sha256sum -c SHA256SUMS 2>&1 | grep OK
dnf install -y ./iptables-libs-1.8.11-16.el10.x86_64.rpm ./iptables-nft-1.8.11-16.el10.x86_64.rpm
cd -
rm -rf "${TEMP_DIR}"
dnf install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
EOF

## docker compose (standalone v5 Go binary)
RUN <<EOF
set -euf -o pipefail
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
COMPOSE_VERSION="v5.5.0"
COMPOSE_ARCH="linux-x86_64"
COMPOSE_BIN="docker-compose-${COMPOSE_ARCH}"
COMPOSE_BIN_URL="https://github.com/docker/compose/releases/download/${COMPOSE_VERSION}/${COMPOSE_BIN}"
curl -sSLO "${COMPOSE_BIN_URL}"
curl -sSLO "${COMPOSE_BIN_URL}.sha256"
sha256sum -c "${COMPOSE_BIN}.sha256" 2>&1 | grep OK
chmod +x "${COMPOSE_BIN}"
mv "${COMPOSE_BIN}" /usr/local/bin/docker-compose
cd -
rm -rf "${TEMP_DIR}"
EOF

## kubectl
RUN <<EOF
set -euf -o pipefail
KUBECTL_VERSION="v1.30.1"
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"

curl -sSL "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl" -o kubectl
curl -sSL "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl.sha256" -o kubectl.sha256
# File kubectl.sha256 has invalid format to be checked with sha256sum (hash only, no filename).
echo "$(cat kubectl.sha256)  kubectl" > kubectl.sha256
sha256sum -c kubectl.sha256 2>&1 | grep OK
install -m 0755 kubectl /usr/bin/kubectl

CMCTL_VERSION="v2.0.0"
curl -sSLO "https://github.com/cert-manager/cmctl/releases/download/${CMCTL_VERSION}/kubectl_cert-manager_linux_amd64"
curl -sSLO "https://github.com/cert-manager/cmctl/releases/download/${CMCTL_VERSION}/checksums.txt"
sha256sum --ignore-missing -c "checksums.txt" 2>&1 | grep OK
install -m 0755 kubectl_cert-manager_linux_amd64 /usr/local/bin/kubectl-cert_manager
cd -
rm -rf "${TEMP_DIR}"
EOF

## oc
ENV OC_VERSION=4.20
RUN <<EOF
set -euf -o pipefail
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
curl -sSLO "https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/stable-${OC_VERSION}/openshift-client-linux.tar.gz"
curl -sSLO "https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/stable-${OC_VERSION}/sha256sum.txt"
sha256sum --ignore-missing -c "sha256sum.txt" 2>&1 | grep OK
tar -C /usr/local/bin -xzf openshift-client-linux.tar.gz
chmod +x /usr/local/bin/oc
cd -
rm -rf "${TEMP_DIR}"
EOF

## kustomize
RUN <<EOF
set -euf -o pipefail
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
KUSTOMIZE_VERSION="5.8.0"
KUSTOMIZE_ARCH="linux_amd64"
KUSTOMIZE_TGZ="kustomize_v${KUSTOMIZE_VERSION}_${KUSTOMIZE_ARCH}.tar.gz"
KUSTOMIZE_TGZ_URL="https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2Fv${KUSTOMIZE_VERSION}/${KUSTOMIZE_TGZ}"
KUSTOMIZE_CHECKSUMS_URL="https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2Fv${KUSTOMIZE_VERSION}/checksums.txt"
curl -sSLO "${KUSTOMIZE_TGZ_URL}"
curl -sSLO "${KUSTOMIZE_CHECKSUMS_URL}"
sha256sum --ignore-missing -c "checksums.txt" 2>&1 | grep OK
tar -zxvf "${KUSTOMIZE_TGZ}"
mv kustomize /usr/local/bin/
cd -
rm -rf "${TEMP_DIR}"
EOF

## helm
RUN <<EOF
set -euf -o pipefail
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
HELM_VERSION="4.0.4"
HELM_ARCH="linux-amd64"
HELM_TGZ="helm-v${HELM_VERSION}-${HELM_ARCH}.tar.gz"
HELM_TGZ_URL="https://get.helm.sh/${HELM_TGZ}"
curl -sSLO --retry 5 --retry-all-errors "${HELM_TGZ_URL}"
curl -sSLO --retry 5 --retry-all-errors "${HELM_TGZ_URL}.sha256sum"
sha256sum -c "${HELM_TGZ}.sha256sum" 2>&1 | grep OK
tar -zxvf "${HELM_TGZ}"
mv "${HELM_ARCH}"/helm /usr/local/bin/helm
cd -
rm -rf "${TEMP_DIR}"
EOF

## Ansible
RUN <<EOF
set -euf -o pipefail
pip install ansible ansible-core ansible-compat molecule molecule-plugins[docker] docker ansible-lint
pip install boto3
pip install pywinrm
pip install pytest-testinfra
pip install flake8
EOF

## krew
RUN <<EOF
set -euf -o pipefail
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
KREW_VERSION="0.4.5"
KREW_ARCH="linux_amd64"
KREW_TGZ="krew-${KREW_ARCH}.tar.gz"
KREW_TGZ_URL="https://github.com/kubernetes-sigs/krew/releases/download/v${KREW_VERSION}/${KREW_TGZ}"
curl -sSLO "${KREW_TGZ_URL}"
curl -sSLO "${KREW_TGZ_URL}.sha256"

# File ${KREW_TGZ_URL}.sha256 has invalid format to be checked with sha256sum.
# It needs to create a valid one.
echo "$(cat ${KREW_TGZ}.sha256)  ${KREW_TGZ}" > "${KREW_TGZ}.sha256"

sha256sum -c "${KREW_TGZ}.sha256" 2>&1 | grep OK

tar -zxv --no-same-owner -f "${KREW_TGZ}"
./"krew-${KREW_ARCH}" install krew
echo 'export PATH="${KREW_ROOT:-$HOME/.krew}/bin:$PATH"' >> ${PROFILE_EXT}
export PATH="${KREW_ROOT:-$HOME/.krew}/bin:$PATH"
# kubens and kubectx
kubectl krew install ns
kubectl krew install ctx
cd -
rm -rf "${TEMP_DIR}"
EOF
ENV PATH="/home/tooling/.krew/bin:$PATH"

## terraform-cli
RUN <<EOF
set -euf -o pipefail
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
TF_VERSION="1.14.0"
TF_ARCH="linux_amd64"
TF_ZIP="terraform_${TF_VERSION}_${TF_ARCH}.zip"
TF_ZIP_URL="https://releases.hashicorp.com/terraform/${TF_VERSION}/${TF_ZIP}"
TF_CHECKSUMS_URL="https://releases.hashicorp.com/terraform/${TF_VERSION}/terraform_${TF_VERSION}_SHA256SUMS"
curl -sSLO "${TF_ZIP_URL}"
curl -sSLO "${TF_CHECKSUMS_URL}"
sha256sum --ignore-missing -c "terraform_${TF_VERSION}_SHA256SUMS" 2>&1 | grep OK
unzip ${TF_ZIP}
chmod +x terraform
mv terraform /usr/local/bin
cd -
rm -rf "${TEMP_DIR}"
EOF

## terragrunt-cli (v1.x — binary name: terragrunt_linux_amd64)
RUN <<EOF
set -euf -o pipefail
TERRAGRUNT_VERSION="v1.1.3"
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
TG_BIN="terragrunt_linux_amd64"
TG_URL="https://github.com/gruntwork-io/terragrunt/releases/download/${TERRAGRUNT_VERSION}/${TG_BIN}"
TG_SHA_URL="https://github.com/gruntwork-io/terragrunt/releases/download/${TERRAGRUNT_VERSION}/SHA256SUMS"
curl -sSLO "${TG_URL}"
curl -sSLO "${TG_SHA_URL}"
sha256sum --ignore-missing -c "SHA256SUMS" 2>&1 | grep OK
chmod +x "${TG_BIN}"
mv "${TG_BIN}" /usr/bin/terragrunt
cd -
rm -rf "${TEMP_DIR}"
EOF

## pluto
RUN <<EOF
set -euf -o pipefail
PLUTO_VERSION="5.24.3"
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
curl -sSLO "https://github.com/FairwindsOps/pluto/releases/download/v${PLUTO_VERSION}/pluto_${PLUTO_VERSION}_linux_amd64.tar.gz"
curl -sSLO "https://github.com/FairwindsOps/pluto/releases/download/v${PLUTO_VERSION}/checksums.txt"
sha256sum --ignore-missing -c "checksums.txt" 2>&1 | grep OK
tar xvz -f "pluto_${PLUTO_VERSION}_linux_amd64.tar.gz" -C /usr/local/bin --strip-components=0
chmod +x /usr/local/bin/pluto
cd -
rm -rf "${TEMP_DIR}"
EOF

## rancher
RUN <<EOF
set -euf -o pipefail
RANCHER_VERSION="v2.15.0"
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
curl -sSLO "https://github.com/rancher/cli/releases/download/${RANCHER_VERSION}/rancher-linux-amd64-${RANCHER_VERSION}.tar.gz"
curl -sSLO "https://github.com/rancher/cli/releases/download/${RANCHER_VERSION}/sha256sum.txt"
sha256sum --ignore-missing -c "sha256sum.txt" 2>&1 | grep OK
tar xvz -f "rancher-linux-amd64-${RANCHER_VERSION}.tar.gz" -C /usr/local/bin --strip-components=2
chmod +x /usr/local/bin/rancher
cd -
rm -rf "${TEMP_DIR}"
EOF

## vault
RUN <<EOF
set -euf -o pipefail
VAULT_VERSION="2.0.4"
TEMP_DIR="$(mktemp -d)"
cd ${TEMP_DIR}
curl -sSLO "https://releases.hashicorp.com/vault/${VAULT_VERSION}/vault_${VAULT_VERSION}_linux_amd64.zip"
curl -sSLO "https://releases.hashicorp.com/vault/${VAULT_VERSION}/vault_${VAULT_VERSION}_SHA256SUMS"
sha256sum --ignore-missing -c "vault_${VAULT_VERSION}_SHA256SUMS" 2>&1 | grep OK
unzip vault_${VAULT_VERSION}_linux_amd64.zip
mv vault /usr/bin/vault
chmod +x /usr/bin/vault
cd -
rm -rf "${TEMP_DIR}"
EOF

## Opencode
RUN <<EOF
set -euf -o pipefail
OPENCODE_VERSION="v2.6.7"
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
curl -fsSL "https://github.com/anomalyco/opencode/releases/download/${OPENCODE_VERSION}/opencode-linux-x64.tar.gz" -o opencode-linux-x64.tar.gz
curl -sSLO "https://github.com/anomalyco/opencode/releases/download/${OPENCODE_VERSION}/SHA256SUMS"
sha256sum --ignore-missing -c "SHA256SUMS" 2>&1 | grep OK
tar xzf opencode-linux-x64.tar.gz
mkdir -p /home/tooling/.opencode/bin
install -m 0755 opencode /home/tooling/.opencode/bin/opencode
echo 'export PATH="$HOME/.opencode/bin:$PATH"' >> ${PROFILE_EXT}
cd -
rm -rf "${TEMP_DIR}"
EOF

## Headroom (LLM context compression wrapper for opencode)
RUN pip install "headroom-ai[all]"

# Requirement for mcp (playwright for opencode)
# Node.js/npm are not shipped with UBI10, so install them from the UBI repos.
RUN dnf install -y nodejs nodejs-npm && \
    dnf clean all

# Playwright's `install-deps` does not support EL10, so Chromium's runtime
# libraries are installed explicitly.
# Browsers are stored in a shared location: the build runs with
# HOME=/home/tooling while the image runs with HOME=/home/user, so the default
# ~/.cache/ms-playwright path would not be found at runtime.
ENV PLAYWRIGHT_BROWSERS_PATH=/usr/local/share/ms-playwright
RUN <<EOF
set -euf -o pipefail
dnf install -y \
    alsa-lib \
    at-spi2-atk \
    at-spi2-core \
    atk \
    cairo \
    cups-libs \
    dbus-libs \
    libdrm \
    libX11 \
    libXcomposite \
    libXdamage \
    libXext \
    libXfixes \
    libxkbcommon \
    libXrandr \
    libxcb \
    mesa-libgbm \
    nspr \
    nss \
    pango
dnf clean all
npm install -g @playwright/mcp@latest
# Use the standard Playwright installer to download the bundled Chromium.
# `playwright-mcp install-browser` is not a reliable install command.
npx playwright install chromium
chmod -R 777 /usr/local/share/ms-playwright
EOF

# Playwright MCP defaults to the "chrome" channel, which looks for Google Chrome
# at /opt/google/chrome/chrome — not installed in this image. This config file
# forces the bundled Chromium (no channel) in headless mode. It is placed in a
# well-known location and referenced via PLAYWRIGHT_MCP_CONFIG so it applies
# regardless of how the MCP server is launched by opencode.
RUN <<EOF
set -euf -o pipefail
mkdir -p /etc/playwright-mcp
cat > /etc/playwright-mcp/config.json <<'JSON'
{
  "browser": {
    "browserName": "chromium",
    "launchOptions": {
      "headless": true,
      "args": ["--no-sandbox", "--disable-setuid-sandbox", "--disable-dev-shm-usage"]
    }
  }
}
JSON
chmod 644 /etc/playwright-mcp/config.json
EOF
ENV PLAYWRIGHT_MCP_CONFIG=/etc/playwright-mcp/config.json

# GH github
RUN dnf install -y 'dnf-command(config-manager)' &&\
    dnf config-manager --add-repo https://cli.github.com/packages/rpm/gh-cli.repo &&\
    dnf install -y gh &&\
    dnf clean all

# Configure container engine (kubedock ulimits)
COPY --chown=0:0 containers.conf /etc/containers/containers.conf

# Configure auto completion
RUN <<EOF
oc completion bash > /usr/share/bash-completion/completions/oc
kubectl completion bash > /usr/share/bash-completion/completions/kubectl
EOF

RUN \
    # Configure sudo
    echo "user ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers.d/user &&\

    # Configure direnv
    echo 'eval "$(direnv hook bash)"' >> /home/tooling/.bashrc &&\
    
    chown -R 10001 /home/tooling

USER 10001

ENV HOME=/home/user
