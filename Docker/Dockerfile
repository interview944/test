# Use an officialpython base image
FROM python:3.11-slim

# Set the working directory
WORKDIR /app

# Install bash using apt
RUN apt-get update && apt-get install -y bash && apt-get clean

# Copy the application file into the container
COPY app.py .

# Setup an app user so the container doesn't run as the root user
RUN useradd app
USER app

# Run the application
CMD ["python", "-u", "app.py"]

