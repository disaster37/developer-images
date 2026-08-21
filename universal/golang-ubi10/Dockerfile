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
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
curl -sSLO "https://go.dev/dl/go${GO_VERSION}.linux-amd64.tar.gz"
curl -sSLO "https://dl.google.com/go/go${GO_VERSION}.linux-amd64.tar.gz.sha256"
# File go${GO_VERSION}.linux-amd64.tar.gz.sha256 has invalid format to be checked with sha256sum (hash only, no filename).
echo "$(cat go${GO_VERSION}.linux-amd64.tar.gz.sha256)  go${GO_VERSION}.linux-amd64.tar.gz" > "go${GO_VERSION}.linux-amd64.tar.gz.sha256"
sha256sum -c "go${GO_VERSION}.linux-amd64.tar.gz.sha256" 2>&1 | grep OK
tar xz -C /usr/local/go --strip-components=1 -f "go${GO_VERSION}.linux-amd64.tar.gz"
cd -
rm -rf "${TEMP_DIR}"

go install github.com/acroca/go-symbols@latest
go install github.com/cweill/gotests/gotests@latest
go install github.com/davidrjenni/reftools/cmd/fillstruct@latest
go install github.com/haya14busa/goplay/cmd/goplay@latest
go install github.com/stamblerre/gocode@latest
mv /go/bin/gocode /go/bin/gocode-gomod
go install github.com/mdempsky/gocode@latest
go install github.com/ramya-rao-a/go-outline@latest
go install github.com/rogpeppe/godef@latest
go install github.com/sqs/goreturns@latest
go install github.com/uudashr/gopkgs/v2/cmd/gopkgs@latest
go install github.com/zmb3/gogetdoc@latest
go install honnef.co/go/tools/cmd/staticcheck@latest
go install golang.org/x/tools/cmd/gorename@latest
go install github.com/go-delve/delve/cmd/dlv@latest
go install golang.org/x/tools/gopls@latest
go install mvdan.cc/gofumpt@latest
TEMP_DIR="$(mktemp -d)"
cd "${TEMP_DIR}"
curl -sSLO "https://github.com/golangci/golangci-lint/releases/download/v2.12.2/golangci-lint-2.12.2-linux-amd64.tar.gz"
curl -sSLO "https://github.com/golangci/golangci-lint/releases/download/v2.12.2/golangci-lint-2.12.2-checksums.txt"
sha256sum --ignore-missing -c "golangci-lint-2.12.2-checksums.txt" 2>&1 | grep OK
tar xzf "golangci-lint-2.12.2-linux-amd64.tar.gz"
mkdir -p /usr/local/go/bin
install -m 0755 "golangci-lint-2.12.2-linux-amd64/golangci-lint" /usr/local/go/bin/golangci-lint
cd -
rm -rf "${TEMP_DIR}"

chmod -R 1777 "$GOPATH"
EOF

RUN chown -R 10001 /home/tooling

USER 10001
ENV HOME=/home/user
