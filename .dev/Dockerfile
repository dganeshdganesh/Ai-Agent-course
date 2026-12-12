
FROM mcr.microsoft.com/devcontainers/python:1-3.11-bookworm

# Install Node.js 22
USER root
RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash - && \
    apt-get install -y nodejs && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Copy Python requirements
COPY requirements.txt /tmp/requirements.txt

# Switch to non-root user
USER vscode
ENV PATH=/home/vscode/.local/bin:$PATH

# Install dependencies
RUN pip install --user --no-cache-dir -r /tmp/requirements.txt

EXPOSE 10000
