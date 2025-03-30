FROM node:16-alpine

WORKDIR /app

# Copy package files and install dependencies
COPY package*.json ./
RUN npm ci --production

# Copy application code
COPY . .

# Expose the application port
EXPOSE 8080

# Start the application
CMD ["node", "index.js"]