Welcome to the reverse-proxy wiki!

Reverse Proxy: If you want both Tomcat and Jenkins to be accessible on the same port (e.g., port 80 or 443 for HTTP and HTTPS traffic), you can use a reverse proxy server like Apache HTTP Server or Nginx. The reverse proxy can route incoming requests to the appropriate service based on the URL path or other criteria.

Configure the reverse proxy to listen on the desired port (e.g., 80 or 443).
Set up rules to proxy requests to Tomcat and Jenkins based on their respective URLs.
Using a reverse proxy allows you to consolidate multiple services under a single domain or IP address while avoiding port conflicts.
