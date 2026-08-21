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
    # NOTE: `set -u` and `set -f` are intentionally NOT used here. nvm.sh (a
    # third-party shell function library) is incompatible with nounset (it and
    # /etc/bashrc reference unbound variables) and relies on pathname expansion
    # (noglob breaks `nvm ls`/`nvm install`). `-o pipefail` is the important
    # hardening: it makes the sha256sum verification pipeline above fail closed.
    set -e -o pipefail
    curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh -o /tmp/nvm-install.sh
    echo "2d8359a64a3cb07c02389ad88ceecd43f2fa469c06104f92f98df5b6f315275f  /tmp/nvm-install.sh" | sha256sum -c - 2>&1 | grep OK
    bash /tmp/nvm-install.sh
    rm -f /tmp/nvm-install.sh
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
