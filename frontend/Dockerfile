FROM node:26.13.1-alpine3.23 AS builder
ARG BACKEND_URL
ENV VITE_BACKEND_URL=${BACKEND_URL}
WORKDIR /app

COPY package.json package-lock.json .
RUN npm install

COPY index.html tsconfig.app.json tsconfig.json tsconfig.node.json vite.config.ts .
COPY public public
COPY src src
RUN npm run build

FROM caddy:2.11.9-alpine
COPY --from=builder /app/dist /var/www/app
