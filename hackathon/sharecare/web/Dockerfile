FROM --platform=linux/amd64 node:11.13.0-alpine
 
# create destination directory
RUN mkdir -p /usr/src/nuxt-app
WORKDIR /usr/src/nuxt-app
 
# update and install dependency
RUN apk update && apk upgrade
RUN apk add git
 
# copy the app, note .dockerignore
COPY . /usr/src/nuxt-app/
RUN npm install
 
# build necessary, even if no static files are needed,
# since it builds the server as well
RUN npm run build
 
# expose 5000 on container
EXPOSE 5000
 
# set app serving to permissive / assigned
ENV NUXT_HOST=0.0.0.0
# set app port
ENV NUXT_PORT=5000
 
# start the app
CMD [ "npm", "start" ]


# 1. pick a node 11.13.0-alpine image

# 2. create destination directory

# 3. update and install dependency

# 4. copy the app into the work directory and install packages needed for NodeJS

# 5. build necessary, even if no static files are needed,
# since it builds the server as well

# 6. expose the port on container

# 7. set app serving to permissive / assigned

# 8. set app port

# 9. start the app
