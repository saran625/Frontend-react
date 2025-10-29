# frontend/Dockerfile
# build stage
FROM node:20-alpine as builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# production nginx stage
FROM nginx:stable-alpine
COPY --from=builder /app/build /usr/share/nginx/html
# Optional: custom nginx conf to enable SPA routing (history API)
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
