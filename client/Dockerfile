# Stage 1: Development
FROM node:22-alpine AS development
WORKDIR /app
EXPOSE 5173


# Stage 2: Builder
FROM node:22-alpine AS builder
WORKDIR /app
COPY . ./
RUN npm install
RUN npm run build


# Stage 3: Production
FROM node:22-alpine AS production
WORKDIR /app
COPY --from=builder /app/build ./build
COPY --from=builder /app/package*.json ./
RUN npm ci --only=production --omit=dev
ENV NODE_ENV=production
ENV HOST=0.0.0.0
ENV PORT=3000
EXPOSE 3000
CMD ["node", "build/index.js"]
