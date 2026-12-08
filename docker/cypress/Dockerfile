FROM cypress/included:16.5.0@sha256:160c5b9f08a50d3d57dcb979d06ddb21dab0d2e0cc1c30095a4926eba70679ef

WORKDIR /root


ENV CYPRESS_VIDEO=false
ENV CYPRESS_baseUrl=http://opg-sirius-header:8080

COPY cypress.config.js .
COPY cypress cypress
COPY package.json .
COPY package-lock.json .

RUN npm ci --ignore-scripts

ENTRYPOINT ["npm", "run", "cypress-headless"]
