# Usamos una imagen ligera de Node.js
FROM node:20-alpine

# Establecemos el directorio de trabajo
WORKDIR /app

# Copiamos solo los archivos de dependencias primero para aprovechar el caché
COPY package*.json ./

# Instalamos las dependencias
RUN npm install

# Copiamos el resto de tu código fuente
COPY . .

# Exponemos el puerto que usa Vite por defecto
EXPOSE 5173

# Iniciamos el servidor de desarrollo exponiendo el host para que sea accesible fuera del contenedor
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]