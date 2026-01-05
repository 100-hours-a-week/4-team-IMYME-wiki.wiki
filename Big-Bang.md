## 

## 2. 도메인 및 라우팅

### 2-1 DNS 설정

### 2-2 Nginx 설정

```jsx
sudo nano /etc/nginx/sites-available/default
```

```
server {
    listen 80;
    server_name moa.com www.moa.com;

    location / {
        root /var/www/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://localhost:8080/;
        proxy_set_header Host $host;
    }

    location /ai/ {
        proxy_pass http://localhost:5000/;
        proxy_set_header Host $host;
    }
}
```