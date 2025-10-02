FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm ci --silent
COPY . .
RUN mkdir -p uploads
EXPOSE 4000
CMD ["node", "index.js"]
