FROM node:21 AS frontend-builder
WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

ARG VITE_API_PATH
ENV VITE_API_PATH=$VITE_API_PATH

RUN npm run build

FROM nginxinc/nginx-unprivileged:alpine
COPY --from=frontend-builder /app/dist /usr/share/nginx/html

EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]
