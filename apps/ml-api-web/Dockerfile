# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183
# Not published by any workflow today; kept buildable and hardened like the
# others. Base images are pinned by version AND digest.
FROM node:24.22.1-trixie-slim@sha256:89c5244bc22a9bc3287d89ebc7e49b9cb5bb84cd40e6175ac3421d5a9f68b95a AS builder
WORKDIR /build
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
# tools/compat holds the file: dependency facades the pnpm-workspace.yaml
# overrides point at; they must be present before `pnpm install`.
COPY tools/compat ./tools/compat
# Exactly the pnpm in package.json `packageManager` (keep the two in sync).
RUN npm install -g --ignore-scripts pnpm@11.28.6

RUN pnpm install --ignore-scripts --frozen-lockfile
COPY . .

ENV API_URL=$API_URL
ENV NODE_ENV=production

RUN pnpm run web

# Non-root nginx (uid/gid 101); scripts/vite-nginx.conf listens on 8080.
# ghcr.io/nginx/nginx-unprivileged, not Docker Hub's nginxinc/nginx-unprivileged: upstream stopped
# publishing to Docker Hub after 1.30.6/1.31.7 (2026-10-19), so Renovate saw no new version there
# while nginx shipped CVE fixes (1.30.7+). The image pins nginx to an exact version in
# /etc/apk/world (nginx=1.30.x-rN), so `apk upgrade` below never moves it: an nginx fix
# needs this base bump (Renovate does it).
FROM ghcr.io/nginx/nginx-unprivileged:1.30.9-alpine@sha256:4d4a6da0f8f556d28219a23cf9560936a6c340575989adb5446e56847bf74829 AS deployer

USER root
RUN apk upgrade --no-cache

COPY --from=builder /build/dist/apps/ml-api-web /usr/share/nginx/html/
COPY --from=builder /build/scripts/vite-nginx.conf /etc/nginx/conf.d/default.conf
RUN chmod -R a+rX /usr/share/nginx/html

USER 101:101
EXPOSE 8080
