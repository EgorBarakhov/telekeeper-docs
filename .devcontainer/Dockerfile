FROM mcr.microsoft.com/vscode/devcontainers/base:alpine

# Install additional packages including git
RUN apk update && apk add --no-cache \
    git \
    graphviz \
    nano \
    && rm -rf /var/cache/apk/*

WORKDIR /workspace

CMD ["sh"]
