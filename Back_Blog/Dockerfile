FROM node:20-slim AS builder
RUN npm i -g pnpm
WORKDIR /app

# Copiamos la estructura del monorepo y los package.json
COPY pnpm-workspace.yaml package.json pnpm-lock.yaml ./
COPY Back_Blog/package.json ./Back_Blog/
COPY Front_Blog/package.json ./Front_Blog/

# Copiamos el código fuente del backend
COPY Back_Blog/ ./Back_Blog/

# CORRECCIÓN: Agregamos --legacy para permitir el deploy en pnpm v10+
RUN pnpm --filter ./Back_Blog deploy --legacy /app/isolated

FROM node:20-slim AS runner
WORKDIR /app

# Copiamos el proyecto aislado
COPY --from=builder /app/isolated ./

EXPOSE 3000
CMD ["node", "app.js"]