FROM mcr.microsoft.com/devcontainers/jekyll

USER root

# Remove the problematic Yarn APT repository
RUN rm -f /etc/apt/sources.list.d/yarn.list \
    && apt-get update