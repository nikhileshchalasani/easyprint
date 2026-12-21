FROM node:20-slim

ENV NODE_ENV=production
ENV PORT=8080
ENV UPLOAD_DIRECTORY=/mnt/uploads

WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .

EXPOSE 8080
CMD ["node", "server.js"]
