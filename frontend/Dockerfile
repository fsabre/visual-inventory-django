FROM node:26.13.1-alpine3.23 AS builder
WORKDIR /app

COPY package.json package-lock.json .
RUN npm install

COPY index.html tsconfig.app.json tsconfig.json tsconfig.node.json vite.config.ts .
COPY public public
COPY src src
RUN npm run build

FROM caddy:2.11.9-alpine
COPY --from=builder /app/dist /var/www/app
