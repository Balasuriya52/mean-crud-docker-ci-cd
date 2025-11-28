# Backend Dockerfile - Node + Express API

FROM node:18-alpine

# Create app directory
WORKDIR /usr/src/app

# Install dependencies
COPY package*.json ./
RUN npm install

# Copy source code
COPY . .

# Expose backend port
EXPOSE 8080

# Default Mongo URL (overridden by docker-compose)
ENV MONGODB_URI=mongodb://mongodb:27017/dd_db

# Start backend server
CMD ["node", "server.js"]
