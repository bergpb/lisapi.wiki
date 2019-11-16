* Follow steps in [Deploy with Supervisor](https://github.com/bergpb/lisapi/wiki/Deploy-with-Supervisor).

### Creating a Nginx configuration

1. Removing default and creating new configuration file:
```bash
sudo rm /etc/nginx/sites-enabled/default
sudo touch /etc/nginx/sites-available/lisapi
sudo ln -s /etc/nginx/sites-available/lisapi /etc/nginx/sites-enabled/lisapi
sudo nano /etc/nginx/sites-available/lisapi
```
Insert this content:
```bash
server {
    server_name _;
    location /static {
    alias /home/pi/lisapi/app/static;
        autoindex on;
        expires max;
    }
    location / {
        include proxy_params;
        proxy_pass http://localhost:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    location /socket.io {
        include proxy_params;
        proxy_http_version 1.1;
        proxy_buffering off;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_pass http://localhost:8000/socket.io;
    }
        error_log /var/log/nginx/lisapi_error.log;
        access_log /var/log/nginx/lisapi_access.log;
}
```
2. Save file.
3. Check config and restart ```nginx``` service:
```bash
sudo nginx -t
sudo service nginx restart
```
4. Access your remote url.
