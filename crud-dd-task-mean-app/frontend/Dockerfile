# Frontend Dockerfile - Angular dev server

FROM node:18-alpine

WORKDIR /usr/src/app

# Install dependencies
COPY package*.json ./
RUN npm install

# Copy project files
COPY . .

# Angular dev server port
EXPOSE 4200

# Start Angular dev server, listening on 0.0.0.0
CMD ["npm", "run", "start", "--", "--host", "0.0.0.0", "--port", "4200"]

