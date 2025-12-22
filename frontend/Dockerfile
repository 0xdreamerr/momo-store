FROM node:18-alpine AS builder

ARG VUE_APP_API_URL
ENV NODE_OPTIONS="--openssl-legacy-provider"
ENV VUE_APP_API_URL=$VUE_APP_API_URL

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install 

COPY . .

RUN npm run build

FROM nginx:alpine

COPY --from=builder /usr/src/app/dist /usr/share/nginx/html/momo-store

COPY default.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
