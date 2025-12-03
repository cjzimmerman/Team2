
# Docker file for users api
 
FROM node:18-alpine
WORKDIR /app
 
ENV DATABASE_HOST="postgres"
ENV DATABASE_PORT="5432"
ENV DATABASE_USERNAME="postgres"
ENV DATABASE_PASSWORD=foo
ENV DATABASE_NAME="postgres"
 
COPY . .
 
RUN npm install
 
EXPOSE 3000
 
ENTRYPOINT ["node", "src/index.js"]