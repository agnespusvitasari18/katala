FROM node:24-slim AS base

WORKDIR /app
RUN npm install -g pnpm@12.21.0

FROM base AS deps

COPY package.json pnpm-workspace.yaml pnpm-lock.yaml ./
COPY artifacts/api-server/package.json ./artifacts/api-server/
COPY artifacts/katala/package.json ./artifacts/katala/
COPY lib/api-client-react/package.json ./lib/api-client-react/
COPY lib/api-spec/package.json ./lib/api-spec/
COPY lib/api-zod/package.json ./lib/api-zod/
COPY lib/db/package.json ./lib/db/
COPY scripts/package.json ./scripts/

RUN pnpm install --frozen-lockfile --filter @workspace/api-server... \
  --allow-build=esbuild --allow-build=bcrypt

FROM deps AS dev

COPY tsconfig.base.json tsconfig.json ./
COPY lib/db ./lib/db
COPY lib/api-zod ./lib/api-zod
COPY artifacts/api-server ./artifacts/api-server

ENV NODE_ENV=development
EXPOSE 3000
WORKDIR /app/artifacts/api-server

CMD ["node", "./build.mjs", "--watch", "--run"]

FROM deps AS builder

COPY tsconfig.base.json tsconfig.json ./
COPY lib/db ./lib/db
COPY lib/api-zod ./lib/api-zod
COPY artifacts/api-server ./artifacts/api-server

RUN pnpm --filter @workspace/api-server build \
  && pnpm --filter @workspace/api-server deploy --prod --legacy /prod/api-server \
  && cp -r /app/artifacts/api-server/dist /prod/api-server/dist

FROM node:24-slim AS runner

WORKDIR /app
ENV NODE_ENV=production

COPY --from=builder --chown=node:node /prod/api-server ./

USER node
EXPOSE 3000

HEALTHCHECK --interval=15s --timeout=5s --start-period=15s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:' + (process.env.PORT || 3000) + '/api/healthz').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

CMD ["node", "--enable-source-maps", "dist/index.mjs"]
