FROM node:20-slim AS builder
ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL
RUN npm i -g pnpm
WORKDIR /app

# 1. Copiamos TODOS los archivos de configuración primero
COPY pnpm-workspace.yaml package.json pnpm-lock.yaml ./
COPY Front_Blog/package.json ./Front_Blog/
COPY Back_Blog/package.json ./Back_Blog/

# 2. Instalamos las dependencias
RUN pnpm install --frozen-lockfile

# 3. Copiamos TODO el código de la aplicación
COPY Front_Blog/ ./Front_Blog/
COPY Back_Blog/ ./Back_Blog/ 

# 4. Reparamos enlaces simbólicos de pnpm por si el COPY los alteró
RUN pnpm install --frozen-lockfile --prefer-offline

# 5. Ejecutamos el build (Vite generará los archivos en /app/Front_Blog/dist)
RUN pnpm --filter ./Front_Blog build


# --- ETAPA 2: EL RUNNER (EL QUE LEVANTA EL FRONTEND) ---
FROM nginx:alpine AS runner

# 6. Copiamos el HTML/JS compilado desde el builder hacia la carpeta pública de Nginx
COPY --from=builder /app/Front_Blog/dist /usr/share/nginx/html

# 7. Copiamos tu configuración de Nginx reemplazando la por defecto
COPY Front_Blog/nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]