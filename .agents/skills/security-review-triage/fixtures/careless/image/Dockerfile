FROM node:24.23.0-alpine@sha256:da569d43a16b0fb87cfd57abdbf55e8bf7175a19683ebca4328bbddb68061a4c
ARG NPM_TOKEN
ADD https://example.invalid/tool.tar.gz /opt/tool.tar.gz
RUN curl -fsSL https://example.invalid/install.sh | sh
COPY . /app
CMD ["node", "/app/server.js"]
