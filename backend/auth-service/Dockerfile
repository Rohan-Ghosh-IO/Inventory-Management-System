
# Stage 1: Build the application
FROM node:20-alpine AS builder

RUN apk add --no-cache openssl
WORKDIR /app

# Copy workspace configuration
COPY package.json package-lock.json ./
COPY backend/package.json ./backend/
COPY backend/shared/package.json ./backend/shared/
COPY backend/auth-service/package.json ./backend/auth-service/

# Install dependencies for the monorepo
RUN npm ci

# Copy shared package and Auth Service source
COPY backend/shared ./backend/shared
COPY backend/auth-service ./backend/auth-service

# Generate Prisma Client
COPY backend/prisma ./backend/prisma
RUN npx prisma generate --schema=backend/prisma/schema.prisma

# Build shared package first
RUN npm run build --workspace=backend/shared

# Build Auth Service
RUN npm run build --workspace=backend/auth-service


# Stage 2: Production image
FROM node:20-alpine AS production

RUN apk add --no-cache openssl
WORKDIR /app

ENV NODE_ENV=production

# Copy workspace configuration
COPY package.json package-lock.json ./
COPY backend/package.json ./backend/
COPY backend/shared/package.json ./backend/shared/
COPY backend/auth-service/package.json ./backend/auth-service/

# Install production dependencies
RUN npm ci --omit=dev

# Copy compiled application
COPY --from=builder /app/backend/shared/dist ./backend/shared/dist
COPY --from=builder /app/backend/auth-service/dist ./backend/auth-service/dist
COPY --from=builder /app/backend/prisma ./backend/prisma

# Copy generated Prisma Client
COPY --from=builder /app/node_modules/.prisma ./node_modules/.prisma

EXPOSE 5001

CMD ["node", "backend/auth-service/dist/server.js"]
