# Running Behind a Reverse Proxy (Nginx)

By default, you access Scribble via `http://YOUR_IP:12345`. While this works for testing, it isn't pretty, and it isn't secure. We can solve this by using a **reverse proxy**. There are a number of web servers that offer reverse proxy capabilities, this guide will make use of my personal favorite, **[Nginx](https://nginx.org)**.

Setting up a **Reverse Proxy** allows you to:

1. Access Scribble via a clean domain name (e.g., `https://scribble.example.com`).
2. **Enable SSL (HTTPS)** to encrypt your traffic (essential for keeping your API keys and passwords safe) -- I recomment **[Let's Encrypt](https://letsencrypt.org/)** for free, easy to set up SSL certificates.
3. **Helps secure your host** by not exposing the application port to the outside world.

## 🐳 Step 1: Update Docker Compose

If you are running Nginx inside a Docker container (highly recommended), you do not need to open Scribble's ports to the host machine at all. They can talk privately over the internal Docker network.

Open your `docker-compose.yaml` and **comment out** the ports section:

```yaml
services:
  scribble:
    image: goose-ws/scribble:latest
    container_name: scribble
    restart: unless-stopped
    # ports:              <-- COMMENT THIS OUT
    #   - "12345:5000"    <-- You don't need it exposed anymore!

```

## 📝 Step 2: Nginx Configuration

Below is a robust Nginx server block configuration. It's a copy of the [included Nginx server block](https://github.com/goose-ws/scribble/blob/main/nginx.conf).

**Key Features of this Config:**

* **Redirects HTTP to HTTPS:** Forces a secure connection.
* **Large Upload Support:** The `client_max_body_size 512M;` line is **critical**. Without it, Nginx will reject any files over the default 1MB.
* **Docker Resolver:** Uses `127.0.0.11` (Docker's internal DNS).

### `scribble.conf`

```nginx
server {
    listen 80;
    server_name scribble.domain.tld; # SET THIS
    root /var/www/scribble.domain.tld; # SET THIS
    access_log /var/log/nginx/scribble.access.log;
    error_log /var/log/nginx/scribble.error.log;
    location / { return 301 https://scribble.domain.tld$request_uri; }
    location /.well-known/ { allow all; }
}

server {
    listen 443 ssl;
    server_name scribble.domain.tld; # SET THIS
    root /var/www/scribble.domain.tld; # SET THIS
    ssl_certificate /etc/letsencrypt/live/scribble.domain.tld/fullchain.pem; # SET THIS
    ssl_certificate_key /etc/letsencrypt/live/scribble.domain.tld/privkey.pem; # SET THIS
    access_log /var/log/nginx/scribble.access.log;
    error_log /var/log/nginx/scribble.error.log;

    location / {
        resolver 127.0.0.11 valid=30s;
        set $upstream_app scribble;
        set $upstream_port 12345;
        set $upstream_proto http;
        client_max_body_size 512M; # Set upload limit to reasonable size
        proxy_pass $upstream_proto://$upstream_app:$upstream_port;
        proxy_set_header X-Forwarded-For    $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto  $scheme;
        proxy_set_header Host               $host;
        proxy_set_header Upgrade            $http_upgrade;
        proxy_set_header Connection         "upgrade";
        proxy_http_version                  1.1;
    }

    location /.well-known/ {
        allow all;
    }
}


```

Drop this into your nginx configuration directory, reload (or restart) nginx, and you're all set!