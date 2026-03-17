# Vagrant Ubuntu Nginx Setup

This project demonstrates how to create an Ubuntu VM using Vagrant and install Nginx.

## Steps

Start VM
vagrant up

SSH into VM
vagrant ssh

Install nginx
sudo apt update
sudo apt install nginx -y

Test server
curl 127.0.0.1
