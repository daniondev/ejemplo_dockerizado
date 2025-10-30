# Frontend Angular usando ng serve (desarrollo)
FROM node:18-alpine

WORKDIR /app

# instalar dependencias
COPY package*.json ./
RUN npm ci

# copiar código
COPY . .

# exponer puerto de ng serve
EXPOSE 4200

# arrancar ng serve escuchando en 0.0.0.0
CMD ["sh", "-c", "npm run start -- --host 0.0.0.0 --port 4200"]