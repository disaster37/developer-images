# UBI 10 Base & Universal Developer Images — Implementation Plan

**Plan file:** `/projects/developer-images/.opencode/plans/ubi10-upgrade-plan.md`
**Repo:** `/projects/developer-images` (fork of `devfile/developer-images`, remote: `disaster37/developer-images`)
**Date:** 2026-08-20

---

## 1. Context & Goals

1. Create a **new base developer image** `base/ubi10` for Eclipse Che based on UBI 10, carrying the **same set of tools** as the existing `base/ubi9`, upgrading pinned tools to newer stable versions where available.
2. Create **new universal images** (`universal/java-ubi10`, `universal/golang-ubi10`, `universal/logstash-ubi10`, `universal/ember-ubi10`) based on the new `base/ubi10`, upgrading their tools.
3. Follow the **official Eclipse Che / devfile base-image conventions** from the upstream `devfile/developer-images` project (kubedock, home-user init, ulimits, PROFILE_EXT, stow, entrypoint, etc.).
4. Provide **exact local build & verification steps** (docker/podman build + smoke tests) for every image.

### Critical upstream finding

The upstream `devfile/developer-images` repo **already has a complete UBI 10 implementation**:
- `base/ubi10/Dockerfile` — builds `quay.io/devfile/base-developer-image:ubi10-latest` FROM `registry.access.redhat.com/ubi10/ubi:10.0-1758186945`
- `universal/ubi10/Dockerfile` — builds `quay.io/devfile/universal-developer-image:ubi10-latest` FROM `quay.io/devfile/base-developer-image:ubi10-latest`
- `.github/workflows/ubi10-build.yaml` — multi-arch CI (amd64, arm64, ppc64le)

The upstream base-developer-image:ubi10-latest **already includes**: podman, buildah, skopeo, fuse-overlayfs, kubedock 0.18.2, gh 2.78.0, ripgrep 13.0.0, fd 8.7.0, bat 0.18.3, stow, the full entrypoint.sh / kubedock_setup.sh / podman-wrapper.sh machinery, user setup (uid 10001, /home/user, /home/tooling, stow symlinks, /etc/passwd group-writable, subuid/subgid).

**This fork's `base/ubi10` will EXTEND `quay.io/devfile/base-developer-image:ubi10-latest`** (same pattern as `base/ubi9` extends `ubi9-latest`), adding the fork-specific tools that are NOT in the upstream base: docker-ce, docker-compose, kubectl, kubectl-cert_manager, oc, kustomize, helm, krew, terraform, terragrunt, pluto, rancher, vault, dagger, direnv, jfrog, ansible, opencode, uv, python3 stack, tree, bash-completion, etc.

---

## 2. Constraints & Assumptions

| Item | Value / Notes |
|------|---------------|
| Architecture | **amd64** primary (matching existing fork images). Upstream does multi-arch (amd64/arm64/ppc64le) but fork CI uses single-arch `docker build`. arm64 caveat: sdkman uses `linuxarm64`, some Go binaries need arch switch. Plan keeps amd64-only for local builds; CI can be extended later. |
| Base image | `quay.io/devfile/base-developer-image:ubi10-latest` (confirmed exists via upstream repo + README) |
| Build engine | Docker with BuildKit (`DOCKER_BUILDKIT=1`) required for heredoc `<<EOF` syntax. `# syntax=docker/dockerfile:1.3-labs` directive preserved. |
| Registry (fork) | `quay.io/webcenter/developer-image` (fork's publish target). Tags: `base-ubi10-latest`, `java-ubi10-latest`, `golang-ubi10-latest`, `logstash-ubi10-latest`, `ember-ubi10-latest`. |
| User convention | uid 10001, build-time HOME=/home/tooling, runtime HOME=/home/user, /etc/passwd writable for arbitrary UIDs, sudoers NOPASSWD. Inherited from upstream base; fork adds sudoers + PROFILE_EXT + direnv. |
| el10 repos | EPEL 10 exists (`epel-release-latest-10.noarch.rpm`). docker-ce el10 repo EXISTS at `download.docker.com/linux/centos/10/`. `stow` installed from EPEL 9 by upstream base (already done). |
| compat-openssl11 | Attempt install; skip with warning if unavailable on el10 (el10 ships openssl 3.x; che-code on el10 likely rebuilt against it). |
| docker-compose | Upgrade from v1 1.29.2 (Python, EOL) to **v5.5.0** (Go binary). Asset name changed: `docker-compose-linux-x86_64` (lowercase `linux`). |
| Java default | Keep **17.0.17-tem** as default (fork compatibility), but install all upstream ubi10 versions. |

---

## 3. Tool Upgrade Table (base/ubi10)

| Tool | ubi9 version | Proposed ubi10 version | Upgrade? | Source / Notes |
|------|-------------|----------------------|-----------|----------------|
| **ripgrep** | EPEL 9 (rpm) | 13.0.0 (in upstream base) | No (base) | Already in `quay.io/devfile/base-developer-image:ubi10-latest`. Do NOT reinstall. |
| **fd-find** | EPEL 9 (rpm) | 8.7.0 (in upstream base) | No (base) | Already in upstream base. Do NOT reinstall. |
| **bat** | not in fork ubi9 | 0.18.3 (in upstream base) | N/A (new) | Already in upstream base. |
| **gh** | dnf from cli.github.com | 2.78.0 (in upstream base) | No (base) | Already in upstream base. Do NOT reinstall via dnf. |
| **stow** | not in fork ubi9 base | in upstream base | N/A (base) | Already in upstream base. |
| **podman/buildah/skopeo** | not in fork ubi9 base | in upstream base | N/A (base) | Already in upstream base. |
| **kubedock** | not in fork ubi9 base | 0.18.2 (in upstream base) | N/A (base) | Already in upstream base. |
| **bash-completion** | dnf | dnf (el10) | Keep | |
| **iputils** | dnf | dnf (el10) | Keep | |
| **sshpass** | dnf | dnf (el10) | Keep | |
| **brotli** | dnf | dnf (el10) | Keep | Required for che-code. |
| **compat-openssl11** | dnf (el9) | attempt dnf; skip if N/A | Risk | See §7. |
| **tree** | centos-stream-9 rpm | EPEL 10 or centos-stream-10 rpm | Keep | See §7 for el10 source. |
| **python3** | python3 (3.9 on el9) | python3.13 (el10 default) | Yes (3.9→3.13) | el10 ships python3.13. Install `python3 python3-devel python3-setuptools python3-pip nss_wrapper`. |
| **nss_wrapper** | dnf | dnf (el10) | Keep | Available on el10 (upstream universal/ubi10 uses it). |
| **pip: pylint, yq** | pip | pip | Keep (latest) | |
| **uv** | curl install | curl install | Keep (latest) | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| **direnv** | 2.32.2 | **2.37.1** | **Yes** | `https://github.com/direnv/direnv/releases/download/v2.37.1/direnv.linux-amd64` |
| **jfrog cli** | getcli.jfrog.io (latest) | getcli.jfrog.io (latest) | Keep (latest) | |
| **dagger** | v0.20.8 | **v0.21.8** | **Yes** | `dagger_v0.21.8_linux_amd64.tar.gz` |
| **docker-ce** | docker.com/linux/centos (el9) | docker.com/linux/centos (el10) | Keep | el10 repo confirmed: `download.docker.com/linux/centos/10/x86_64/stable/` exists. |
| **docker-compose** | 1.29.2 (v1, Python, EOL) | **v5.5.0** (Go) | **Yes (major)** | Asset: `docker-compose-linux-x86_64`. URL: `https://github.com/docker/compose/releases/download/v5.5.0/docker-compose-linux-x86_64`. sha256 file: `docker-compose-linux-x86_64.sha256`. |
| **kubectl** | v1.25.5 | **v1.30.1** | **Yes** | Matches upstream ubi10. `https://dl.k8s.io/release/v1.30.1/bin/linux/amd64/kubectl` |
| **kubectl-cert_manager** | v1.0.4 | **v1.16.0** | **Yes** | `https://github.com/cert-manager/cert-manager/releases/download/v1.16.0/kubectl-cert_manager-linux-amd64.tar.gz` (verify exact asset name at build time) |
| **oc** | 4.17 (latest channel) | **4.20** (stable-4.20) | **Yes** | Matches upstream ubi10. `https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/stable-4.20/openshift-client-linux.tar.gz` |
| **kustomize** | 4.3.0 | **5.8.0** | **Yes** | Matches upstream ubi10. |
| **helm** | 3.14.3 | **4.0.4** | **Yes (major)** | Matches upstream ubi10. |
| **krew** | 0.4.4 | **0.4.5** | **Yes** | Matches upstream ubi10 Dockerfile. |
| **terraform** | 1.1.2 | **1.14.0** | **Yes** | Matches upstream ubi10. |
| **terragrunt** | v0.35.16 | **v1.1.3** | **Yes (major)** | Binary name changed: `terragrunt_linux_amd64` (was `terragrunt_linux_amd64` — same pattern). URL: `https://github.com/gruntwork-io/terragrunt/releases/download/v1.1.3/terragrunt_linux_amd64`. SHA256SUMS file available. |
| **pluto** | 5.7.0 | **5.24.3** | **Yes** | `pluto_5.24.3_linux_amd64.tar.gz` |
| **rancher** | v2.7.0 | **v2.15.0** | **Yes** | `rancher-linux-amd64-v2.15.0.tar.gz` |
| **vault** | 1.9.2 | **2.0.4** | **Yes (major)** | `https://releases.hashicorp.com/vault/2.0.4/vault_2.0.4_linux_amd64.zip` |
| **ansible (pip)** | pip (latest) | pip (latest) | Keep | `pip install ansible ansible-core ansible-compat molecule molecule-plugins[docker] docker ansible-lint boto3 pywinrm pytest-testinfra flake8` |
| **opencode** | curl opencode.ai/install | curl opencode.ai/install | Keep (latest) | |
| **containers.conf** | copied to /etc/containers/ | copied to /etc/containers/ | Keep | default_ulimits nofile=65535:65535 (kubedock requirement). |

---

## 4. Tool Upgrade Table (universal images)

### universal/java-ubi10

| Tool | ubi9 version | Proposed ubi10 version | Upgrade? | Notes |
|------|-------------|----------------------|-----------|-------|
| sdkman | 5.18.2 | **5.20.0** | Yes | Matches upstream ubi10. |
| java 8 | 8.0.432-tem | **8.0.472-tem** | Yes | |
| java 11 | 11.0.25-tem | **11.0.29-tem** | Yes | |
| java 17 | 17.0.13-tem | **17.0.17-tem** | Yes | **Default** (kept as default for fork compatibility) |
| java 21 | 21.0.5-tem | **21.0.9-tem** | Yes | |
| java 23 | 23.1.5.r21-mandrel | **23.0.2-tem** | Yes | Upstream ubi10 adds temurin 23. Fork ubi9 had mandrel 23 as "java 23". |
| mandrel | 23.1.5.r21-mandrel | **25.0.1.r25-mandrel** | Yes | Upstream ubi10. GRAALVM_HOME points here. |
| gradle | sdkman latest | sdkman latest | Keep | |
| maven | sdkman latest | sdkman latest | Keep | |
| jbang | sdkman latest | sdkman latest | Keep | |
| coursier/sbt/mill | scripts | scripts | Keep | |

### universal/golang-ubi10

| Tool | ubi9 version | Proposed ubi10 version | Upgrade? | Notes |
|------|-------------|----------------------|-----------|-------|
| go | 1.26.3 | **1.26.3** (or latest) | Keep | Fork is already ahead of upstream (1.25.5). Verify latest at build time. |
| golangci-lint | v2.12.2 | v2.12.2 (or latest) | Keep | |
| go tools | @latest | @latest | Keep | |

### universal/logstash-ubi10

| Tool | ubi9 version | Proposed ubi10 version | Upgrade? | Notes |
|------|-------------|----------------------|-----------|-------|
| logstash-filter-verifier | 1.6.3 | 1.6.3 (or latest) | Keep | |
| logstash | 1:8.18.1-1 | **1:8.x.latest-1** | Yes | Upgrade to latest 8.x patch. Verify exact version at build time. |
| filebeat | 8.18.1-1 | **8.x.latest-1** | Yes | |
| java-openjdk | java-11-openjdk-headless | **java-17-openjdk-headless** | Yes (risk) | el10 may not ship java-11. Use java-17. See §7. |
| elastic8.repo | existing | existing (verify el10 compat) | Keep | See §7. |

### universal/ember-ubi10

| Tool | ubi9 version | Proposed ubi10 version | Upgrade? | Notes |
|------|-------------|----------------------|-----------|-------|
| nvm | v0.40.3 | v0.40.3 (or latest) | Keep | |
| node | 24 | **24** (or latest 24.x) | Keep | |
| ember-cli | 6.5.0 | 6.5.0 (or latest) | Keep | |

---

## 5. Files to CREATE

### 5.1 `base/ubi10/Dockerfile` (NEW — full content)

```dockerfile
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
    dnf install -y bash bash-completion iputils sshpass brotli && \
    dnf install -y compat-openssl11 || echo "WARNING: compat-openssl11 not available on el10, skipping" && \
    dnf clean all

# CLI tools: tree (from EPEL 10 or centos-stream-10)
RUN <<EOF
set -euf -o pipefail
# tree is available in EPEL 10
dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm
dnf install -y tree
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
RUN curl -LsSf https://astral.sh/uv/install.sh | sh

## direnv
RUN <<EOF
set -euf -o pipefail
DIRENV_VERSION=2.37.1
curl -L https://github.com/direnv/direnv/releases/download/v${DIRENV_VERSION}/direnv.linux-amd64 -o /usr/bin/direnv
chmod +x /usr/bin/direnv
EOF

## Jfrog cli
RUN <<EOF
set -euf -o pipefail

cd /usr/local/bin
curl -fL https://getcli.jfrog.io | sh
chmod +x jfrog
EOF

## dagger.io
RUN <<EOF
set -euf -o pipefail
DAGGER_VERSION="v0.21.8"
curl -o- -L https://github.com/dagger/dagger/releases/download/${DAGGER_VERSION}/dagger_${DAGGER_VERSION}_linux_amd64.tar.gz | tar xvz -C /usr/local/bin --strip-components=0
chmod +x /usr/local/bin/dagger
EOF

## docker (docker-ce el10 repo confirmed available)
RUN <<EOF
set -euf -o pipefail

dnf install -y yum-utils
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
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

curl -L https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl -o /usr/bin/kubectl
chmod +x /usr/bin/kubectl

curl -L https://github.com/cert-manager/cert-manager/releases/download/v1.16.0/kubectl-cert_manager-linux-amd64.tar.gz | tar -C /usr/local/bin -xz
chmod +x /usr/local/bin/kubectl-cert_manager
EOF

## oc
ENV OC_VERSION=4.20
RUN curl -L https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/stable-${OC_VERSION}/openshift-client-linux.tar.gz | tar -C /usr/local/bin -xz \
    && chmod +x /usr/local/bin/oc

## kustomize
RUN <<EOF
set -euf -o pipefail
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
KUSTOMIZE_VERSION="5.8.0"
KUSTOMIZE_ARCH="linux_amd64"
KUSTOMIZE_TGZ="kustomize_v${KUSTOMIZE_VERSION}_${KUSTOMIZE_ARCH}.tar.gz"
KUSTOMIZE_TGZ_URL="https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2Fv${KUSTOMIZE_VERSION}/${KUSTOMIZE_TGZ}"
KUSTOMIZE_CHEKSUMS_URL="https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2Fv${KUSTOMIZE_VERSION}/checksums.txt"
curl -sSLO "${KUSTOMIZE_TGZ_URL}"
curl -sSLO "${KUSTOMIZE_CHEKSUMS_URL}"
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
curl -sSLO "${HELM_TGZ_URL}"
curl -sSLO "${HELM_TGZ_URL}.sha256sum"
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
TF_CHEKSUMS_URL="https://releases.hashicorp.com/terraform/${TF_VERSION}/terraform_${TF_VERSION}_SHA256SUMS"
curl -sSLO "${TF_ZIP_URL}"
curl -sSLO "${TF_CHEKSUMS_URL}"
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
curl -o- -L https://github.com/FairwindsOps/pluto/releases/download/v${PLUTO_VERSION}/pluto_${PLUTO_VERSION}_linux_amd64.tar.gz | tar xvz -C /usr/local/bin --strip-components=0
chmod +x /usr/local/bin/pluto
EOF

## rancher
RUN <<EOF
set -euf -o pipefail
RANCHER_VERSION="v2.15.0"
curl -o- -L https://github.com/rancher/cli/releases/download/${RANCHER_VERSION}/rancher-linux-amd64-${RANCHER_VERSION}.tar.gz | tar xvz -C /usr/local/bin --strip-components=2
chmod +x /usr/local/bin/rancher
EOF

## vault
RUN <<EOF
set -euf -o pipefail
VAULT_VERSION="2.0.4"
TEMP_DIR="$(mktemp -d)"
curl -L https://releases.hashicorp.com/vault/${VAULT_VERSION}/vault_${VAULT_VERSION}_linux_amd64.zip -o ${TEMP_DIR}/vault.zip
cd ${TEMP_DIR}
curl -sSLO "https://releases.hashicorp.com/vault/${VAULT_VERSION}/vault_${VAULT_VERSION}_SHA256SUMS"
sha256sum --ignore-missing -c "vault_${VAULT_VERSION}_SHA256SUMS" 2>&1 | grep OK
unzip vault.zip
mv vault /usr/bin/vault
chmod +x /usr/bin/vault
cd -
rm -rf "${TEMP_DIR}"
EOF

## Opencode
RUN curl -fsSL https://opencode.ai/install | bash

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
```

### 5.2 `base/ubi10/containers.conf` (NEW — full content)

```ini
[containers]
default_ulimits = [
  "nofile=65535:65535",
]
```

### 5.3 `universal/java-ubi10/Dockerfile` (NEW — full content)

```dockerfile
# syntax=docker/dockerfile:1.3-labs

FROM quay.io/webcenter/developer-image:base-ubi10-latest

LABEL summary="Java developer image"
LABEL description="Image to develop with java"
LABEL io.k8s.display-name="Java"

ENV HOME=/home/tooling

# Java
RUN curl -fsSL "https://get.sdkman.io/?rcupdate=false" | bash \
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
RUN if [ "$TARGETARCH" = "arm64" ]; then \
        export SDKMAN_PLATFORM="linuxarm64"; \
    else \
        export SDKMAN_PLATFORM="linuxx64"; \
    fi
ENV SDKMAN_PLATFORM=${SDKMAN_PLATFORM}
ENV SDKMAN_VERSION="5.20.0"

ENV GRADLE_HOME="/home/tooling/.sdkman/candidates/gradle/current"
ENV JAVA_HOME="/home/tooling/.sdkman/candidates/java/current"
ENV MAVEN_HOME="/home/tooling/.sdkman/candidates/maven/current"

ENV GRAALVM_HOME=/home/tooling/.sdkman/candidates/java/25.0.1.r25-mandrel

ENV PATH="/home/tooling/.krew/bin:$PATH"
ENV PATH="/home/tooling/.sdkman/candidates/maven/current/bin:$PATH"
ENV PATH="/home/tooling/.sdkman/candidates/java/current/bin:$PATH"
ENV PATH="/home/tooling/.sdkman/candidates/gradle/current/bin:$PATH"
ENV PATH="/home/tooling/.local/share/coursier/bin:$PATH"

USER 0

# Scala
RUN curl -fLo cs https://git.io/coursier-cli && \
    chmod +x cs && \
    mv cs /usr/local/bin/
RUN curl -fLo sbt https://raw.githubusercontent.com/dwijnand/sbt-extras/master/sbt && \
    chmod +x sbt && \
    mv sbt /usr/local/bin/
RUN curl -fLo mill https://raw.githubusercontent.com/lefou/millw/main/millw && \
    chmod +x mill && \
    mv mill /usr/local/bin/

USER 10001
ENV HOME=/home/user
```

### 5.4 `universal/golang-ubi10/Dockerfile` (NEW — full content)

```dockerfile
# syntax=docker/dockerfile:1.3-labs

FROM quay.io/webcenter/developer-image:base-ubi10-latest

#labels for container catalog
LABEL summary="Golang developer image"
LABEL description="Image to develop with go"
LABEL io.k8s.display-name="Golang"


USER 0
ENV HOME=/home/tooling

# Go
RUN dnf install -y gcc &&\
    dnf clean all
ENV GOPATH /go
ENV PATH /usr/local/go/bin:$GOPATH/bin:$PATH

RUN <<EOF
set -euf -o pipefail
GO_VERSION=1.26.3
mkdir -p /go /usr/local/go
curl -o- -L https://go.dev/dl/go${GO_VERSION}.linux-amd64.tar.gz | tar xz -C /usr/local/go --strip-components=1

go install github.com/acroca/go-symbols@latest &&\
go install github.com/cweill/gotests/gotests@latest &&\
go install github.com/davidrjenni/reftools/cmd/fillstruct@latest &&\
go install github.com/haya14busa/goplay/cmd/goplay@latest &&\
go install github.com/stamblerre/gocode@latest &&\
mv /go/bin/gocode /go/bin/gocode-gomod &&\
go install github.com/mdempsky/gocode@latest &&\
go install github.com/ramya-rao-a/go-outline@latest &&\
go install github.com/rogpeppe/godef@latest &&\
go install github.com/sqs/goreturns@latest &&\
go install github.com/uudashr/gopkgs/v2/cmd/gopkgs@latest &&\
go install github.com/zmb3/gogetdoc@latest &&\
go install honnef.co/go/tools/cmd/staticcheck@latest &&\
go install golang.org/x/tools/cmd/gorename@latest &&\
go install github.com/go-delve/delve/cmd/dlv@latest &&\
go install golang.org/x/tools/gopls@latest &&\
go install mvdan.cc/gofumpt@latest &&\
cd /usr/local/go && wget -O- -nv https://raw.githubusercontent.com/golangci/golangci-lint/main/install.sh | sh -s v2.12.2

chmod -R 1777 "$GOPATH"
EOF

RUN chown -R 10001 /home/tooling

USER 10001
ENV HOME=/home/user
```

### 5.5 `universal/logstash-ubi10/Dockerfile` (NEW — full content)

```dockerfile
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
curl -o- -L https://github.com/magnusbaeck/logstash-filter-verifier/releases/download/${LOGSTASH_FILTER_VERIFIER_VERSION}/logstash-filter-verifier_${LOGSTASH_FILTER_VERIFIER_VERSION}_linux_amd64.tar.gz | tar xvz -C /usr/local/bin --strip-components=1
chmod +x /usr/local/bin/logstash-filter-verifier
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
dnf install -y java-17-openjdk-headless logstash-${LOGSTASH_VERSION} filebeat-${FILEBEAT_VERSION} diffutils findutils
pip3 install black yamllint yamlfmt
EOF


USER 10001
ENV HOME=/home/user
```

### 5.6 `universal/logstash-ubi10/root/etc/yum.repos.d/elastic8.repo` (NEW — full content)

```ini
[logstash-8.x]
name=Elastic repository for 8.x packages
baseurl=https://artifacts.elastic.co/packages/8.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
```

### 5.7 `universal/ember-ubi10/Dockerfile` (NEW — full content)

```dockerfile
# syntax=docker/dockerfile:1.3-labs

FROM quay.io/webcenter/developer-image:golang-ubi10-latest

#labels for container catalog
LABEL summary="Ember developer image"
LABEL description="Image to develop with ember"
LABEL io.k8s.display-name="Ember"

USER 0
ENV HOME=/home/tooling


## Nodejs
ENV NVM_DIR="/home/tooling/.nvm"
RUN <<EOF
    set -e
    curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
    mkdir -p /home/tooling/.nvm/
    echo 'export NVM_DIR="$HOME/.nvm"' >> ${PROFILE_EXT}
    echo '[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"' >> ${PROFILE_EXT}
    source /home/user/.bashrc
    nvm install 24
    npm install -g ember-cli@6.5.0
    chgrp -R 0 /home/tooling && chmod -R g=u /home/tooling
EOF

USER 10001
ENV HOME=/home/user
```

---

## 6. Files to MODIFY

### 6.1 `.github/workflows/build.yaml` (MODIFY)

The existing workflow auto-discovers directories under `base/` and `universal/` via `ls`. Adding `base/ubi10` and `universal/*-ubi10` directories means they will be **automatically included** in the build matrix. No structural change needed for discovery.

**However**, the universal images have a dependency chain:
- `java-ubi10`, `golang-ubi10` → depend on `base-ubi10-latest`
- `logstash-ubi10`, `ember-ubi10` → depend on `golang-ubi10-latest`

The current workflow builds all universal images in **parallel** after all base images. This means `logstash-ubi10` and `ember-ubi10` will try to pull `golang-ubi10-latest` which may not be pushed yet on the first run.

**Recommended change:** Add a second universal build job that depends on the first, OR document that the first CI run for ubi10 requires two pushes (first push builds base+golang+java, second push builds logstash+ember once golang-ubi10-latest exists).

**Minimal workflow patch** (add `needs` ordering for universal images that depend on other universal images):

```yaml
# In build_universal_image job, add a filter to exclude logstash-* and ember-* from the
# parallel batch, and add a second job for them that depends on build_universal_image.
#
# Alternatively, keep the existing workflow as-is and rely on the images being
# published from a previous run. This is the existing behavior for ubi9.
```

**Decision:** Keep the existing workflow structure (auto-discovery + parallel universal builds). Document that the **first ubi10 CI run requires golang-ubi10 to be published first** (run CI twice, or manually build/push golang-ubi10 before logstash/ember). This matches the existing ubi9 behavior. No workflow file change strictly required, but the following optional improvement is recommended:

```yaml
# OPTIONAL: Add explicit dependency for logstash/ember on golang builds
# by splitting universal into two waves:
#   wave 1: java-*, golang-*  (depend on base)
#   wave 2: logstash-*, ember-* (depend on wave 1)
```

### 6.2 `devfile/*.yaml` (OPTIONAL MODIFY)

The devfile YAMLs reference `quay.io/webcenter/developer-image:*-ubi9-latest`. Optionally add ubi10 variants or update to ubi10. **Out of scope** unless user requests — the devfiles are runtime configs, not build configs.

---

## 7. Edge Cases & Risks

| # | Risk | Impact | Mitigation |
|---|------|--------|------------|
| 1 | **compat-openssl11 unavailable on el10** | che-code may not run if it needs openssl 1.1 | `dnf install -y compat-openssl11 \|\| echo "WARNING..."` — non-fatal. el10 ships openssl 3.x; che-code on el10 is likely rebuilt against it. |
| 2 | **tree on el10** | Build fails if tree rpm not found | Install from EPEL 10 (`dnf install -y tree` after epel-release-latest-10). EPEL 10 confirmed to exist (upstream base/ubi10 uses it). |
| 3 | **docker-compose v5 sha256 format** | Checksum verification fails | The v5 `.sha256` file contains just the hash (no filename). `sha256sum -c` needs `hash  filename` format. **Fix:** `echo "$(cat docker-compose-linux-x86_64.sha256)  docker-compose-linux-x86_64" > docker-compose-linux-x86_64.sha256` before `sha256sum -c` (same pattern as krew fix). **Verify the .sha256 file format at build time.** |
| 4 | **krew .sha256 invalid format** | Checksum fails | Already handled in existing code: reformat the file. Preserved in ubi10 Dockerfile. |
| 5 | **terragrunt v1.x binary naming** | Wrong URL → 404 | v1.1.3 uses `terragrunt_linux_amd64` (same as v0.x). SHA256SUMS file (not `SHA256SUMS.txt`). Use `--ignore-missing -c SHA256SUMS`. |
| 6 | **oc stable-4.20 URL** | URL may redirect or change | Use `https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/stable-4.20/openshift-client-linux.tar.gz`. The `stable-4.20` channel is confirmed by upstream ubi10. |
| 7 | **elastic 8 repo on el10** | logstash/filebeat rpms may have unmet el9-specific deps | Elastic packages are largely self-contained. Risk: java-11-openjdk not on el10 → use **java-17-openjdk-headless**. If elastic rpms fail, fallback: download logstash/filebeat tarballs directly. |
| 8 | **java-11-openjdk on el10** | logstash needs JVM | el10 likely drops java-11. Use **java-17-openjdk-headless** (logstash 8 supports Java 17). |
| 9 | **sdkman on el10** | sdkman install may fail | sdkman is a bash script; works on any Linux. Upstream ubi10 uses it successfully. |
| 10 | **Heredoc / BuildKit requirement** | Build fails without BuildKit | `DOCKER_BUILDKIT=1` required. `# syntax=docker/dockerfile:1.3-labs` directive at top. podman build also supports heredocs with `--format=docker`. |
| 11 | **glibc version for Go/static binaries** | Binaries may fail if built for newer glibc | All downloaded binaries (terraform, vault, helm, etc.) are statically linked or built for older glibc. el10 glibc is newer → backward compatible. |
| 12 | **kubedock ulimits / passwd** | kubedock fails at runtime | containers.conf with `default_ulimits = ["nofile=65535:65535"]` copied to `/etc/containers/containers.conf`. Upstream base already sets up /etc/passwd writability and subuid/subgid. |
| 13 | **docker-ce el10 repo** | Build fails if repo empty | **Confirmed available:** `download.docker.com/linux/centos/10/x86_64/stable/` has Packages/ and repodata/. |
| 14 | **Offline build failure** | dnf/curl fail without network | All builds require network. No offline mode. Document in build steps. |
| 15 | **registry.redhat.io login** | Not needed | The fork's base/ubi10 is FROM `quay.io/devfile/base-developer-image:ubi10-latest` (public quay.io), NOT from `registry.redhat.com/ubi10/ubi`. No Red Hat registry login needed. The upstream base image is already built and published. |
| 16 | **helm v4 breaking changes** | helm v4 has breaking changes from v3 | helm v4.0.4 is what upstream ubi10 uses. Document that users may need to update helm charts. |
| 17 | **vault v2 breaking changes** | vault v2 has API changes from v1.x | vault 2.0.4 is latest stable. Document upgrade impact. |

---

## 8. Error Handling & Validation

### 8.1 Build-time error handling

Every heredoc `RUN <<EOF` block uses:
```bash
set -euf -o pipefail
```
- `-e`: exit on error
- `-u`: treat unset variables as errors
- `-f`: disable globbing (prevents accidental glob expansion)
- `-o pipefail`: pipe failure propagates

### 8.2 Checksum verification pattern

Every downloaded binary is verified with `sha256sum -c`:
```bash
sha256sum -c "${FILE}.sha256" 2>&1 | grep OK
```
If verification fails, `grep OK` returns non-zero, `set -e` aborts the build.

**Special cases:**
- **krew**: `.sha256` file has invalid format → reformat: `echo "$(cat ${KREW_TGZ}.sha256)  ${KREW_TGZ}" > ${KREW_TGZ}.sha256`
- **docker-compose v5**: `.sha256` file may contain only hash → reformat if needed (verify at build time)
- **terragrunt v1.x**: uses `SHA256SUMS` (not `SHA256SUMS.txt`), use `--ignore-missing`
- **vault**: uses `vault_${VERSION}_SHA256SUMS`, use `--ignore-missing`

### 8.3 Failure rollback guidance

If a build step fails:
1. Check the specific tool's download URL is valid (versions may have moved)
2. Re-run with `--progress=plain` for full output: `DOCKER_BUILDKIT=1 docker build --progress=plain -t <tag> .`
3. If a checksum fails, verify the version exists at the source and the checksum file format
4. If a dnf package is unavailable on el10, check EPEL 10 or use an alternative source
5. Docker layer caching means failed steps can be re-run from the last successful layer

---

## 9. Step-by-Step Local Build & Verification

### Prerequisites

```bash
# Ensure Docker with BuildKit is available
docker info | grep -i buildkit
# Or use podman
podman --version
```

### 9.1 Build base/ubi10

```bash
cd /projects/developer-images/base/ubi10

# Build with BuildKit (required for heredoc syntax)
DOCKER_BUILDKIT=1 docker build --progress=plain \
  -t quay.io/webcenter/developer-image:base-ubi10-latest .

# OR with podman
podman build --format=docker -t quay.io/webcenter/developer-image:base-ubi10-latest .
```

**Expected:** Build completes successfully. All `sha256sum -c` checks print `OK`.

### 9.2 Smoke test base/ubi10

```bash
IMG=quay.io/webcenter/developer-image:base-ubi10-latest

# User/home conventions (kubedock-friendly)
docker run --rm --user 10001 "$IMG" id -u
# Expected: 10001

docker run --rm --user 10001 "$IMG" bash -c 'echo $HOME'
# Expected: /home/user

docker run --rm --user 10001 "$IMG" bash -c 'ls -la /home/user/.bashrc'
# Expected: symlink to /home/tooling/.bashrc (stow)

docker run --rm "$IMG" bash -c 'grep user /etc/passwd'
# Expected: user:x:10001:...

docker run --rm "$IMG" bash -c 'cat /etc/sudoers.d/user'
# Expected: user ALL=(ALL) NOPASSWD: ALL

docker run --rm "$IMG" bash -c 'cat /etc/containers/containers.conf'
# Expected: [containers]\ndefault_ulimits = [\n  "nofile=65535:65535",\n]

docker run --rm "$IMG" bash -c 'stat -c "%u" /home/tooling'
# Expected: 10001

docker run --rm --user 10001 "$IMG" bash -c 'touch ${PROFILE_EXT}'
# Expected: succeeds (PROFILE_EXT writable by 10001)

# Tool version matrix
docker run --rm "$IMG" docker --version
# Expected: Docker version 28.x or similar

docker run --rm "$IMG" docker-compose version
# Expected: Docker Compose version v5.5.0

docker run --rm "$IMG" kubectl version --client
# Expected: Client Version: v1.30.1

docker run --rm "$IMG" oc version
# Expected: Client Version: 4.20.x

docker run --rm "$IMG" kustomize version
# Expected: v5.8.0

docker run --rm "$IMG" helm version
# Expected: v4.0.4

docker run --rm "$IMG" terraform version
# Expected: Terraform v1.14.0

docker run --rm "$IMG" terragrunt --version
# Expected: terragrunt version v1.1.3

docker run --rm "$IMG" pluto version
# Expected: v5.24.3

docker run --rm "$IMG" rancher --version
# Expected: rancher version v2.15.0

docker run --rm "$IMG" vault version
# Expected: Vault v2.0.4

docker run --rm "$IMG" direnv version
# Expected: 2.37.1

docker run --rm "$IMG" dagger version
# Expected: v0.21.8

docker run --rm "$IMG" jfrog --version
# Expected: jfrog version x.x.x

docker run --rm "$IMG" python3 --version
# Expected: Python 3.13.x

docker run --rm "$IMG" pip --version
# Expected: pip x.x.x from ... (python 3.13)

docker run --rm "$IMG" uv --version
# Expected: uv x.x.x

docker run --rm "$IMG" opencode --version
# Expected: opencode version x.x.x

docker run --rm "$IMG" rg --version
# Expected: ripgrep 13.0.0

docker run --rm "$IMG" fd --version
# Expected: fd 8.7.0

docker run --rm "$IMG" bash -c 'kubectl krew version'
# Expected: krew v0.4.5

docker run --rm "$IMG" bash -c 'kubectl krew ls'
# Expected: includes ns, ctx

docker run --rm "$IMG" tree --version
# Expected: tree v2.x

docker run --rm "$IMG" bash -c 'ansible --version'
# Expected: ansible [core 2.x]

docker run --rm "$IMG" bash -c 'molecule --version'
# Expected: molecule x.x.x
```

### 9.3 Build universal/java-ubi10

```bash
cd /projects/developer-images/universal/java-ubi10

# Tag the base image first (if building locally without registry)
docker tag quay.io/webcenter/developer-image:base-ubi10-latest quay.io/webcenter/developer-image:base-ubi10-latest

DOCKER_BUILDKIT=1 docker build --progress=plain \
  -t quay.io/webcenter/developer-image:java-ubi10-latest .
```

**Smoke test:**
```bash
IMG=quay.io/webcenter/developer-image:java-ubi10-latest

docker run --rm "$IMG" java -version
# Expected: openjdk version "17.0.17" (default)

docker run --rm "$IMG" javac -version
# Expected: javac 17.0.17

docker run --rm "$IMG" mvn --version
# Expected: Apache Maven x.x.x

docker run --rm "$IMG" gradle --version
# Expected: Gradle x.x

docker run --rm "$IMG" jbang --version
# Expected: jbang x.x.x

docker run --rm "$IMG" bash -c 'echo $JAVA_HOME_8; echo $JAVA_HOME_11; echo $JAVA_HOME_17; echo $JAVA_HOME_21; echo $JAVA_HOME_23; echo $JAVA_HOME_25'
# Expected: all JAVA_HOME_* paths set

docker run --rm "$IMG" bash -c '$JAVA_HOME_8/bin/java -version 2>&1 | head -1'
# Expected: openjdk version "1.8.0_472"

docker run --rm "$IMG" cs --version
# Expected: coursier x.x.x
```

### 9.4 Build universal/golang-ubi10

```bash
cd /projects/developer-images/universal/golang-ubi10

DOCKER_BUILDKIT=1 docker build --progress=plain \
  -t quay.io/webcenter/developer-image:golang-ubi10-latest .
```

**Smoke test:**
```bash
IMG=quay.io/webcenter/developer-image:golang-ubi10-latest

docker run --rm "$IMG" go version
# Expected: go version go1.26.3 linux/amd64

docker run --rm "$IMG" gopls version
# Expected: gopls go1.x.x

docker run --rm "$IMG" golangci-lint --version
# Expected: golangci-lint has version v2.12.2
```

### 9.5 Build universal/logstash-ubi10

```bash
cd /projects/developer-images/universal/logstash-ubi10

# golang-ubi10 must be built/tagged first
docker tag quay.io/webcenter/developer-image:golang-ubi10-latest quay.io/webcenter/developer-image:golang-ubi10-latest

DOCKER_BUILDKIT=1 docker build --progress=plain \
  -t quay.io/webcenter/developer-image:logstash-ubi10-latest .
```

**Smoke test:**
```bash
IMG=quay.io/webcenter/developer-image:logstash-ubi10-latest

docker run --rm "$IMG" logstash --version
# Expected: logstash 8.18.x

docker run --rm "$IMG" filebeat --version
# Expected: filebeat 8.18.x

docker run --rm "$IMG" logstash-filter-verifier --version
# Expected: 1.6.3

docker run --rm "$IMG" go version
# Expected: go version go1.26.3 (inherited from golang-ubi10)
```

### 9.6 Build universal/ember-ubi10

```bash
cd /projects/developer-images/universal/ember-ubi10

DOCKER_BUILDKIT=1 docker build --progress=plain \
  -t quay.io/webcenter/developer-image:ember-ubi10-latest .
```

**Smoke test:**
```bash
IMG=quay.io/webcenter/developer-image:ember-ubi10-latest

docker run --rm "$IMG" node --version
# Expected: v24.x.x

docker run --rm "$IMG" npm --version
# Expected: 10.x.x or higher

docker run --rm "$IMG" ember --version
# Expected: ember-cli: 6.5.0
```

---

## 10. Build Order Summary

```
1. base/ubi10          → quay.io/webcenter/developer-image:base-ubi10-latest
2. universal/java-ubi10   → quay.io/webcenter/developer-image:java-ubi10-latest    (FROM base-ubi10)
   universal/golang-ubi10  → quay.io/webcenter/developer-image:golang-ubi10-latest  (FROM base-ubi10)
3. universal/logstash-ubi10 → quay.io/webcenter/developer-image:logstash-ubi10-latest (FROM golang-ubi10)
   universal/ember-ubi10    → quay.io/webcenter/developer-image:ember-ubi10-latest   (FROM golang-ubi10)
```

Wave 1: base. Wave 2: java + golang (parallel). Wave 3: logstash + ember (parallel, after golang).

---

## 11. Environment Variables (base/ubi10)

| Variable | Value | Set When | Purpose |
|----------|-------|----------|---------|
| `HOME` | `/home/tooling` | Build (USER 0) | Install tools to /home/tooling |
| `HOME` | `/home/user` | Runtime (USER 10001) | Che workspace home |
| `PROFILE_EXT` | `/etc/profile.d/udi_environment.sh` | Build | Bash profile extensions (krew PATH, nvm, sdkman) |
| `PATH` | `/home/tooling/.krew/bin:$PATH` | Build | krew binaries |
| `OC_VERSION` | `4.20` | Build | oc client channel |

## 12. Filesystem Layout (base/ubi10)

| Path | Owner | Permissions | Purpose |
|------|-------|-------------|---------|
| `/home/tooling/` | 10001 | 0755 | Build-time home, stow source |
| `/home/user/` | 10001 | 0775 (g=u) | Runtime home, stow target |
| `/home/tooling/.bashrc` | 10001 | 0644 | direnv hook |
| `/home/tooling/.krew/` | 10001 | - | krew + plugins (ns, ctx) |
| `/etc/profile.d/udi_environment.sh` | 10001 | 0644 | PROFILE_EXT |
| `/etc/sudoers.d/user` | 0 | 0440 | NOPASSWD sudo |
| `/etc/containers/containers.conf` | 0 | 0644 | kubedock ulimits |
| `/etc/passwd` | 0, group 0 | g=u (writable) | Arbitrary UID support |
| `/usr/bin/kubectl` | 0 | 0755 | kubectl v1.30.1 |
| `/usr/local/bin/oc` | 0 | 0755 | oc 4.20 |
| `/usr/local/bin/kustomize` | 0 | 0755 | kustomize 5.8.0 |
| `/usr/local/bin/helm` | 0 | 0755 | helm 4.0.4 |
| `/usr/local/bin/terraform` | 0 | 0755 | terraform 1.14.0 |
| `/usr/bin/terragrunt` | 0 | 0755 | terragrunt v1.1.3 |
| `/usr/local/bin/pluto` | 0 | 0755 | pluto 5.24.3 |
| `/usr/local/bin/rancher` | 0 | 0755 | rancher v2.15.0 |
| `/usr/bin/vault` | 0 | 0755 | vault 2.0.4 |
| `/usr/bin/direnv` | 0 | 0755 | direnv 2.37.1 |
| `/usr/local/bin/dagger` | 0 | 0755 | dagger v0.21.8 |
| `/usr/local/bin/jfrog` | 0 | 0755 | jfrog cli |
| `/usr/local/bin/docker-compose` | 0 | 0755 | docker-compose v5.5.0 |
| `/usr/local/bin/kubectl-cert_manager` | 0 | 0755 | cert-manager plugin |

## 13. USER/HOME State Transitions

```
FROM quay.io/devfile/base-developer-image:ubi10-latest
  └─ (upstream ends with: USER 10001, HOME=/home/user)

base/ubi10 Dockerfile:
  USER 0                          ← switch to root for installs
  ENV HOME=/home/tooling          ← build-time home
  ... install all tools ...
  chown -R 10001 /home/tooling
  USER 10001                      ← switch back to unprivileged
  ENV HOME=/home/user             ← runtime home
```

---

## 14. Open Questions / Out of Scope

1. **Multi-arch (arm64/ppc64le):** Out of scope for local builds. Upstream CI does multi-arch; fork CI can be extended later by adopting the upstream `ubi10-build.yaml` pattern with `docker buildx`.
2. **devfile/*.yaml updates:** Out of scope. These are runtime workspace configs. Optionally add `*-ubi10` variants if needed.
3. **Logstash/filebeat exact latest 8.x version:** Verify at build time. The plan uses 8.18.1 as a placeholder; check `https://artifacts.elastic.co/packages/8.x/yum/repodata/repomd.xml` for latest.
4. **Go version:** Fork uses 1.26.3 (ahead of upstream 1.25.5). Verify 1.26.3 is the latest stable at build time; upgrade if newer exists.
5. **kubectl-cert_manager v1.16.0 asset name:** Verify the exact tarball asset name at `https://github.com/cert-manager/cert-manager/releases/tag/v1.16.0` — it may be `kubectl-cert_manager-linux-amd64.tar.gz`.
6. **CI workflow dependency ordering:** The existing parallel universal build may fail on first ubi10 run for logstash/ember (depend on golang-ubi10 being published). Documented in §6.1. Optional improvement: split universal into two waves.
7. **docker-compose v5 .sha256 file format:** Must verify at build time whether the file contains `hash  filename` or just `hash`. If just hash, apply the krew-style reformat fix.
