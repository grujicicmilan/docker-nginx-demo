# Dockerized Nginx Web Server

This project demonstrates a simple Nginx web server running inside a Docker container.

## Technologies
- Docker
- Nginx
- Linux

## How to run

```bash
docker build -t nginx-demo .
docker run -d -p 8080:80 nginx-demo
