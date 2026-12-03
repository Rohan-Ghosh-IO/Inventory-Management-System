
# Stage 1: Build the application
FROM node:20-alpine AS builder

# Install OpenSSL for Prisma
RUN apk add --no-cache openssl

WORKDIR /app

# Copy workspace configuration
COPY package.json package-lock.json ./
COPY backend/package.json ./backend/
COPY backend/shared/package.json ./backend/shared/
COPY backend/inventory-service/package.json ./backend/inventory-service/

# Install dependencies
RUN npm ci

# Copy shared package and Inventory Service source
COPY backend/shared ./backend/shared
COPY backend/inventory-service ./backend/inventory-service

# Copy Prisma schema and generate Prisma Client
COPY backend/prisma ./backend/prisma
RUN npx prisma generate --schema=backend/prisma/schema.prisma

# Build shared package first
RUN npm run build --workspace=backend/shared

# Build Inventory Service
RUN npm run build --workspace=backend/inventory-service


# Stage 2: Production image
FROM node:20-alpine AS production

# Install OpenSSL for Prisma runtime
RUN apk add --no-cache openssl

WORKDIR /app

ENV NODE_ENV=production

# Copy workspace configuration
COPY package.json package-lock.json ./
COPY backend/package.json ./backend/
COPY backend/shared/package.json ./backend/shared/
COPY backend/inventory-service/package.json ./backend/inventory-service/

# Install production dependencies
RUN npm ci --omit=dev

# Copy compiled application
COPY --from=builder /app/backend/shared/dist ./backend/shared/dist
COPY --from=builder /app/backend/inventory-service/dist ./backend/inventory-service/dist
COPY --from=builder /app/backend/prisma ./backend/prisma

# Copy generated Prisma Client
COPY --from=builder /app/node_modules/.prisma ./node_modules/.prisma

EXPOSE 5002

CMD ["node", "backend/inventory-service/dist/server.js"]