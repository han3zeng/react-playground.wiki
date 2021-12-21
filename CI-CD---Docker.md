## Docker
```Dockerfile

FROM node:16-slim as base

WORKDIR /usr/src/app

COPY package*.json ./

FROM base as test
RUN npm ci
COPY . .
RUN npm run test:prod

FROM base as prod
RUN npm ci --only=production
COPY . ./
RUN npm run build

CMD [ "npm", "start" ]


```

* npm ci is a command for auto-build env like cloud build. However, if you implement your own react-starter you many install build process packages in devDependencies, this may cause auto-build errors. So you have to use `npm ci` instead to install both devDependencies and dependencies.
