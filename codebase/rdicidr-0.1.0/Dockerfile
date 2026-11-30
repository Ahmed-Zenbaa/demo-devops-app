# Build Stage
FROM node:15 AS builder

WORKDIR /build

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# Production Stage
FROM node:15-alpine AS production

WORKDIR /app

# COPY package*.json ./
# RUN npm install --omit=dev

COPY --from=builder /build/build ./build
COPY --from=builder /build/public ./public
COPY --from=builder /build/src ./src

ENV PORT=8080
EXPOSE 8080

ENTRYPOINT ["npm", "start"]
