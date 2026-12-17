FROM ubuntu:latest@sha256:a8417def3fc37c2d8cf513fe69ef871d415a45a27847779fae461c5047710edd

RUN apt-get update && apt-get -y install curl jq git

# download hub release, extract binary to /usr/local/bin
ENV HUB_VERSION=2.12.7
RUN curl -s -L -o /tmp/hub.tgz https://github.com/github/hub/releases/download/v$HUB_VERSION/hub-linux-amd64-$HUB_VERSION.tgz && \
    tar zxf /tmp/hub.tgz -C /tmp && \
    mv /tmp/hub-linux-amd64-$HUB_VERSION/bin/hub /usr/local/bin

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

ENTRYPOINT ["/entrypoint.sh"]