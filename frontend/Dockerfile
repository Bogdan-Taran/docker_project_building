FROM node:lts-alpine AS build-stage
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .

FROM build-stage AS dev
CMD ["npm", "run", "dev"]

FROM build-stage AS prod
RUN npm run build