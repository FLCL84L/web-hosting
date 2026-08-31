# Web Hosting

## This project is consists of hosting a web page on a dedicated laptop with ubuntu server as the operating system and with nginx and cloudflare tunneling as tools.

### Basic idea:

                   Internet
                       │
                 HTTPS request
                       │
                       ▼
              Cloud tunnel provider
              (Cloudflare Tunnel)
                       │
                 encrypted tunnel
                       │
                       ▼
                  Ubuntu laptop
                       │
                     nginx
                       │
                       ▼
                    website
              /var/www/website-folder
