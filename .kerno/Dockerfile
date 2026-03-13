# Multi-stage Dockerfile for Encore + Prisma application

# Stage 1: Base image with pnpm
FROM node:20-slim AS base
ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
RUN npm install -g pnpm@latest

# Stage 2: Dependencies installation
FROM base AS deps
WORKDIR /app

# Install OpenSSL for Prisma
RUN apt-get update -y && \
    apt-get install -y openssl && \
    rm -rf /var/lib/apt/lists/*

# Copy package files
COPY package.json pnpm-lock.yaml* pnpm-workspace.yaml* ./

# Copy prisma schema before installing dependencies (needed for postinstall)
COPY database ./database

# Install dependencies
RUN pnpm install --frozen-lockfile --prod=false

# Stage 3: Build stage
FROM base AS builder
WORKDIR /app

# Install OpenSSL for Prisma
RUN apt-get update -y && \
    apt-get install -y openssl && \
    rm -rf /var/lib/apt/lists/*

# Copy dependencies from deps stage
COPY --from=deps /app/node_modules ./node_modules

# Copy application source
COPY . .

# Generate Prisma client (should already be done via postinstall, but ensure it runs)
RUN pnpm run db:generate || npx prisma generate --schema=database/prisma/schema.prisma

# Stage 4: Production runtime
FROM base AS runner
WORKDIR /app

# Install OpenSSL and curl for Prisma and Encore runtime
RUN apt-get update -y && \
    apt-get install -y openssl curl ca-certificates && \
    rm -rf /var/lib/apt/lists/*

# Install Encore CLI
RUN curl -L https://encore.dev/install.sh | bash
ENV PATH="/root/.encore/bin:$PATH"

# Copy node_modules from builder
COPY --from=builder /app/node_modules ./node_modules

# Copy application source and generated files
COPY --from=builder /app ./

# Set environment to production
ENV NODE_ENV=production

# Expose port (Encore typically uses 4000)
EXPOSE 4000

# Run the application
CMD ["encore", "run"]
