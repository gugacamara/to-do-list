FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
# Esse comando é placeholder para a primeira build
RUN npm install || true 
COPY . .
EXPOSE 5173
CMD ["npm", "run", "dev", "--", "--host"]