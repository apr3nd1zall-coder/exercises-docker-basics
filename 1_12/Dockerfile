FROM ubuntu:24.04
RUN apt-get update && apt-get install -y --no-install-recommends nodejs npm && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY . .
RUN npm ci && npm install -g serve@14.2.4
ENV NODE_OPTIONS=--openssl-legacy-provider
RUN npm run build
EXPOSE 5001
CMD ["serve", "-s", "build", "-l", "5001"]
FROM node:22-bookworm-slim
WORKDIR /app
COPY . .
RUN npm ci && npm install --no-save --package-lock=false postcss-safe-parser@6.0.0 && npm install -g serve@14.2.4
ENV NODE_OPTIONS=--openssl-legacy-provider
RUN npm run build
EXPOSE 5001
CMD ["serve", "-s", "build", "-l", "5001"]
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y --no-install-recommends nodejs npm && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY . .
RUN npm ci && npm install --no-save --package-lock=false postcss-safe-parser@6.0.0 && npm install -g serve@14.2.4
ENV NODE_OPTIONS=--openssl-legacy-provider
RUN npm run build
EXPOSE 5001
CMD ["serve", "-s", "build", "-l", "5001"]
