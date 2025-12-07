# build
FROM node:22-alpine AS builder

WORKDIR /app
COPY package*.json ./

# instalacion de dependencias
RUN npm ci

# meter el proyecto en el contenedor
COPY . .

# compilar typescript y generar /app/dist
RUN npm run build

# runtime
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

# copiar unicamente las carpetas necesarias desde el build
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/auth ./auth

ENV NODE_ENV=production
ENV PORT=3000

# exponer el puerto
EXPOSE 3000

# comando de arranque
CMD ["node", "dist/server.js"]
