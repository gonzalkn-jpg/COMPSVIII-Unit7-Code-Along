# Create your Dockerfile here

# Use Node.js base image
FROM node:18-alpine

# Set working directory inside container
WORKDIR /app

#Copy package files first
COPY package*.json ./

# Install dependencies
RUN npm install

#Copy app code
COPY . .

# Create directory for data files
RUN mkdir -p /app/data

# Expose the port the app runs on
EXPOSE 5000

#Start the app
CMD ["npm", "start"]