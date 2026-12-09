FROM node:24-slim

WORKDIR /app

RUN npm install -g pnpm@12.21.0

COPY package.json pnpm-workspace.yaml pnpm-lock.yaml ./
COPY artifacts/api-server/package.json ./artifacts/api-server/
COPY artifacts/katala/package.json ./artifacts/katala/
COPY lib/api-client-react/package.json ./lib/api-client-react/
COPY lib/api-spec/package.json ./lib/api-spec/
COPY lib/api-zod/package.json ./lib/api-zod/
COPY lib/db/package.json ./lib/db/
COPY scripts/package.json ./scripts/

RUN pnpm install --frozen-lockfile --filter @workspace/db... \
  --allow-build=esbuild --allow-build=bcrypt

COPY tsconfig.base.json tsconfig.json ./
COPY lib/db ./lib/db

CMD ["pnpm", "--filter", "@workspace/db", "push"]
