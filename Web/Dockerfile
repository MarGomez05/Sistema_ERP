# =====================================================================
# TAMACHIHUA-ERP · Frontend (Angular + Nginx)
# Build multi-etapa: compila Angular y lo publica con Nginx, que además
# hace de proxy inverso hacia el backend en /api.
# =====================================================================

# ---------- Etapa 1: compilación ----------
FROM node:24-alpine AS build

WORKDIR /app

# Se copian primero los manifiestos para aprovechar la caché de npm.
COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# ---------- Etapa 2: ejecución ----------
FROM nginx:alpine

# Configuración del sitio: SPA de Angular + proxy /api hacia el backend.
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Salida del build de Angular (application builder).
COPY --from=build /app/dist/tamachihua-web/browser /usr/share/nginx/html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -q --spider http://localhost/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
