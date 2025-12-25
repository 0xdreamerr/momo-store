FROM node:18-alpine AS builder

ENV NODE_OPTIONS="--openssl-legacy-provider"

WORKDIR /usr/src/app

COPY package*.json ./

RUN npm install 

COPY . .

ENV NODE_ENV=production
RUN npm run build

FROM nginx:alpine

COPY --from=builder /usr/src/app/dist /usr/share/nginx/html/momo-store

COPY default.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
