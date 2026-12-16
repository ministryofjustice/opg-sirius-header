FROM cypress/included:16.5.1@sha256:82e8c3672e3c775d3da6510e6d221080d5a0ce6d8eb9a8b734498a921f6e6482

WORKDIR /root


ENV CYPRESS_VIDEO=false
ENV CYPRESS_baseUrl=http://opg-sirius-header:8080

COPY cypress.config.js .
COPY cypress cypress
COPY package.json .
COPY package-lock.json .

RUN npm ci --ignore-scripts

ENTRYPOINT ["npm", "run", "cypress-headless"]
