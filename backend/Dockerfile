# Use official Node.js LTS image
FROM node:18-bullseye-slim

# Set working directory inside container
WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the backend source code
COPY . .

# Build TypeScript code
RUN npm run build

# Expose backend port
EXPOSE 5000

# Start the backend server
CMD ["node", "dist/index.js"]
