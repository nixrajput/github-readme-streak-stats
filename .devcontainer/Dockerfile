FROM mcr.microsoft.com/devcontainers/php:8.5-trixie@sha256:d97527358866dc51c034031fb257bbfb1a3a8b86047c498ad72118a2b2c30177

ADD first-run-notice.txt /usr/local/etc/vscode-dev-containers/first-run-notice.txt

RUN apt-get update -y && \
    apt-get install -y libicu-dev inkscape && \
    docker-php-ext-install intl
