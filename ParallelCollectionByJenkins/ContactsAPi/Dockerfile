# Use the official Node.js 20 image as the base image
FROM node:20

# Set the working directory in the container
WORKDIR /app

# Install Newman and required reporters
RUN npm install -g newman newman-reporter-html newman-reporter-htmlextra

# Ensure the results directory exists
RUN mkdir -p /app/results

# Copy your Postman collection, environment, and data files
COPY ContactsAPICollection.json .
COPY ContactsApiEnv.json .

# Set the command to run Newman with data-driven testing
CMD ["newman", "run", "ContactsAPICollection.json", "-e", "ContactsApiEnv.json", "-r", "cli,htmlextra", "--reporter-htmlextra-export", "/app/results/contactsapi.html"]

