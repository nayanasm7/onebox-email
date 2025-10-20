# Use official Node.js LTS image
FROM node:18-alpine

# Set working directory inside container
WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the frontend source code
COPY . .

# Build Next.js frontend
RUN npm run build

# Expose frontend port
EXPOSE 3000

# Start frontend server
CMD ["npm", "start"]
