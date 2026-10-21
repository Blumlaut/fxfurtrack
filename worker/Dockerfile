# Use Node.js image
FROM node:24.22.1

# Set working directory
WORKDIR /app

# Copy package.json and install dependencies
COPY package*.json ./
RUN npm install

# Copy health check script
COPY healthcheck.js ./

# Copy the rest of the application
COPY . .

# Start the worker service
CMD ["node", "worker.js"]

