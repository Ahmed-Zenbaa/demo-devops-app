# Build Stage
FROM node:15 AS builder

WORKDIR /build

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build
RUN ls -la

# Production Stage
FROM node:15-alpine AS production

WORKDIR /app

COPY package*.json ./
RUN npm install --omit=dev

COPY --from=builder /build/dist ./dist

ENV PORT=8080
EXPOSE 8080

ENTRYPOINT ["npm", "start"]
