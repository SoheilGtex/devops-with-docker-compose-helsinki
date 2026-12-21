FROM ubuntu:24.04 AS builder

WORKDIR /usr/src/app

RUN apt-get update && apt-get install -y curl ca-certificates
RUN curl -fsSL https://deb.nodesource.com/setup_16.x | bash -
RUN apt-get install -y nodejs

COPY package*.json ./
RUN npm ci

COPY . .

ENV REACT_APP_BACKEND_URL=http://localhost:8080

RUN npm run build

FROM node:22-alpine

WORKDIR /usr/src/app

RUN npm install -g serve@14.2.4

COPY --from=builder /usr/src/app/build ./build

EXPOSE 5001

CMD ["serve", "-s", "-l", "5001", "build"]
