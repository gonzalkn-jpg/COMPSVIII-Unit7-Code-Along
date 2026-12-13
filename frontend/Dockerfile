# Create your Dockerfile here

#Stage 1: build React app
FROM node:18-alpine as builder

#Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

#Copy app code
COPY . .

#Build production app
RUN npm run build

#Stage 2: serve with nginx
FROM nginx:alpine

#Copy builts files
COPY --from=builder /app/dist /usr/share/nginx/html

#Expose 80
EXPOSE 80

#Start nginx
CMD ["nginx", "-g", "daemon off;"]
