FROM node:18-alpine

WORKDIR /usr/src/app

# Copy package.json and package-lock.json first for caching
COPY package*.json ./

RUN npm install

# Copy everything else from the build context (./api)
COPY . .

# Start the app
CMD ["npm", "start"]