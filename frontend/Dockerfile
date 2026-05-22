FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
COPY --from=deps /app/.next .next
COPY --from=deps /app/public ./public
COPY --from=deps /app/package*.json ./
RUN npm install --production
EXPOSE 3000
ENV NODE_ENV=production
CMD ["npm", "run", "start"]
