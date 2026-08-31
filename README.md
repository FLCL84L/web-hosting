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

### Other details
For the domain I used the domain.digiplat.org service that provides free subdomains. And as of the time Im writing this the web app Im running on the site is my [Vinyl Project](https://github.com/FLCL84L/vinyl) but Im working on a new one and the site is not online 24/7, I turn it on sporadically when Im testing something.

### Video of the website running
This is a video demonstration of the current state of the online site as the time Im writing this:

<video src="https://github.com/user-attachments/assets/9204d6b0-d6e9-4a25-b72c-ade21a2a6a8e" controls></video>

Note: after the recording I realised there is no audio capture on the method I used but there is music playing on the web app.
