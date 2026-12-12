FROM ubuntu:22.04

EXPOSE 5001
WORKDIR /usr/src/app

RUN apt-get update \
    && apt-get install -y curl ca-certificates \
    && curl -fsSL https://deb.nodesource.com/setup_16.x | bash - \
    && apt-get install -y nodejs \
    && node -v \
    && npm -v
    
RUN echo "Test installation of nodejs" && node -v && npm -v


COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

RUN npm install -g serve

CMD ["serve", "-s", "-l", "5001", "build"]
