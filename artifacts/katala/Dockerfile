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

RUN pnpm install --frozen-lockfile --filter @workspace/katala... \
  --allow-build=esbuild --allow-build=@swc/core --allow-build=unrs-resolver --allow-build=msw

FROM deps AS dev

COPY tsconfig.base.json tsconfig.json ./
COPY lib/api-client-react ./lib/api-client-react
COPY lib/api-zod ./lib/api-zod
COPY artifacts/katala ./artifacts/katala

ENV NODE_ENV=development
ENV PORT=5173
ENV BASE_PATH=/
EXPOSE 5173

CMD ["pnpm", "--filter", "@workspace/katala", "dev"]

FROM deps AS builder

COPY tsconfig.base.json tsconfig.json ./
COPY lib/api-client-react ./lib/api-client-react
COPY lib/api-zod ./lib/api-zod
COPY artifacts/katala ./artifacts/katala

ARG BASE_PATH=/
ARG VITE_MIDTRANS_CLIENT_KEY=

ENV PORT=5173
ENV BASE_PATH=${BASE_PATH}
ENV VITE_MIDTRANS_CLIENT_KEY=${VITE_MIDTRANS_CLIENT_KEY}

RUN pnpm --filter @workspace/katala build

FROM nginx:1.27-alpine AS runner

COPY --from=builder /app/artifacts/katala/dist/public /usr/share/nginx/html
COPY docker/nginx/default.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

HEALTHCHECK --interval=15s --timeout=5s --start-period=5s --retries=3 \
  CMD wget -qO- http://127.0.0.1/ >/dev/null || exit 1
