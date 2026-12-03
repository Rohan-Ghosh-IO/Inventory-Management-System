
# ==========================================
# Stage 1: Build React frontend
# ==========================================
FROM node:20-alpine AS builder

WORKDIR /app

# Production API URLs (same-origin through Nginx)
ARG VITE_AUTH_API_URL=/api/v1
ARG VITE_INVENTORY_API_URL=/api/v1

ENV VITE_AUTH_API_URL=$VITE_AUTH_API_URL
ENV VITE_INVENTORY_API_URL=$VITE_INVENTORY_API_URL

# Copy root workspace manifests
COPY package.json package-lock.json ./

# Copy workspace manifests
COPY backend/shared/package.json ./backend/shared/package.json
COPY backend/auth-service/package.json ./backend/auth-service/package.json
COPY backend/inventory-service/package.json ./backend/inventory-service/package.json
COPY frontend/package.json ./frontend/package.json

# Install dependencies
RUN npm ci

# Copy frontend source
COPY frontend/ ./frontend/

# Build frontend
RUN npm run build --workspace=frontend


# ==========================================
# Stage 2: Serve frontend using Nginx
# ==========================================
FROM nginx:1.27-alpine AS production

# Remove default Nginx configuration
RUN rm /etc/nginx/conf.d/default.conf

# Add custom Nginx configuration
COPY frontend/nginx.conf /etc/nginx/conf.d/default.conf

# Copy production frontend build
COPY --from=builder /app/frontend/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
