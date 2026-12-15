# syntax=docker/dockerfile:1@sha256:572cebbc2b15e6f84c077742952674889cb63cd5e9b80abdffcbe587b6f19183
# Base images are pinned by version AND digest (resolve with `crane digest`).
# Node 24 is the Active LTS line. trixie (Debian 13) rather than the bookworm
# `-slim` default: same Node build, but no zlib1g CRITICAL and fewer HIGH OS CVEs.
ARG NODE_IMAGE=node:24.22.1-trixie-slim@sha256:89c5244bc22a9bc3287d89ebc7e49b9cb5bb84cd40e6175ac3421d5a9f68b95a

# ---------------------------------------------------------------------------
# builder: full monorepo install (incl. dev deps) + webpack build of the api.
# Nothing from this stage ships except dist/ and the pruned prod node_modules.
# ---------------------------------------------------------------------------
FROM ${NODE_IMAGE} AS builder

WORKDIR /app
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
# tools/compat holds the file: dependency facades the pnpm-workspace.yaml
# overrides point at; they must be present before `pnpm install`.
COPY tools/compat ./tools/compat
# Exactly the pnpm in package.json `packageManager` (keep the two in sync).
RUN npm install -g --ignore-scripts pnpm@11.28.6
RUN pnpm install --ignore-scripts --frozen-lockfile
COPY . .

RUN pnpm run api

# Install ONLY the runtime externals the api imports. The webpack build
# (generatePackageJson) writes a package.json + pruned pnpm-lock.yaml listing
# just those, so dev tooling (nx, webpack, esbuild, jest, ...) and the
# frontend-only deps of the monorepo never reach the runtime image.
WORKDIR /runtime-deps
# Nx 23 writes a pruned pnpm-workspace.yaml next to the pruned lockfile (the
# overrides are already resolved into it, so it carries none; the root file's
# overrides would make --frozen-lockfile reject it). The supply-chain settings
# it does not carry are passed explicitly.
# local_path_modules/ holds the tools/compat facades the pruned lockfile points at.
RUN cp -r /app/dist/apps/ml-api/package.json /app/dist/apps/ml-api/pnpm-lock.yaml /app/dist/apps/ml-api/pnpm-workspace.yaml \
      /app/dist/apps/ml-api/local_path_modules ./ \
 && pnpm install --prod --frozen-lockfile --ignore-scripts --config.node-linker=hoisted \
      --config.trust-policy=no-downgrade --config.block-exotic-subdeps=true --config.strict-dep-builds=true

# ---------------------------------------------------------------------------
# runtime
# ---------------------------------------------------------------------------
FROM ${NODE_IMAGE} AS runtime

ARG API_PORT=3000
ENV API_PORT=$API_PORT
ARG GIT_TAG=unknown
ENV GIT_TAG=${GIT_TAG}
ENV NODE_ENV=production
ENV APP_ENV=production

# Pull in Debian security fixes released since the base image was built. Every
# rebuild re-runs this, so a release on a refreshed base ships new Debian fixes.
RUN apt-get update \
 && apt-get upgrade -y --no-install-recommends \
 && rm -rf /var/lib/apt/lists/*

# The runtime never installs packages: drop npm/corepack (and their bundled
# node_modules, a recurring source of CVEs) from the final image.
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
           /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack

WORKDIR /app
# Layout matches the previous image: cwd /app, bundle in dist/apps/ml-api,
# ONNX models in model_files/ (config/model.ts default paths are cwd-relative).
COPY --from=builder /runtime-deps/node_modules ./node_modules
COPY --from=builder /app/dist/apps/ml-api ./dist/apps/ml-api
COPY model_files ./model_files

# Run as the node image's built-in non-root `node` user (uid/gid 1000). The code,
# node_modules and model_files stay root-owned and read-only to it; the only
# path the api writes is the winston daily-rotate log directory, `logs/`
# relative to the working directory (config/winston.ts, config/logger.config.ts).
# Under readOnlyRootFilesystem mount an emptyDir at /app/logs (and /tmp).
RUN mkdir -p /app/logs && chown 1000:1000 /app/logs
# Numeric so Kubernetes can verify runAsNonRoot without a runAsUser override.
USER 1000:1000

EXPOSE $API_PORT
CMD ["node", "dist/apps/ml-api/main.js"]
