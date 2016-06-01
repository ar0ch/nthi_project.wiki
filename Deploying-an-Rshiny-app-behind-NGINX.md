# Running the shinyapp
In `screen`, `tmux` or `dtach` 
```
 R -e "shiny::runApp(host='127.0.0.1',port=4545,'/opt/aniplot')"
```
## Debian/Ubuntu flavored distros

`apt-get install r-base r-base-dev gnuplot nginx` 



## R packages

```
install.packages('shiny')  
install.packages('plotly')  
install.packages('RColorBrewer')  
```

## Nginx config (SSL-enabled)
[example.conf](https://nthi.io/aroon/ani_vis/src/master/example_nginx.conf)
```
map $http_upgrade $connection_upgrade {
      default upgrade;
      ''      close;
    }
server {
    server_name          example.com www.example.com;
    listen               example.com:80;
    listen               [::]:80 ipv6only=on;
    index index.php index.html;
    rewrite		 ^ https://example.com$request_uri? permanent;
    root /var/www/;
}

  server {
      server_name          example.com;
	  listen example.com:443 deferred ssl http2;
	  listen [::]:443 deferred ssl http2 ipv6only=on;
      root /var/www/;
      index index.php index.html;
	  ssl_dhparam /etc/nginx/dhparams.pem;
      ssl_certificate      certs/example.com.crt;
      ssl_certificate_key  certs/example.com.key;
		  ssl_prefer_server_ciphers on;
		  ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
		  ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:AES:CAMELLIA:DES-CBC3-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA';
		  ssl_session_cache    shared:SSL:10m;
		  ssl_session_timeout  10m;
		  ssl_stapling on;
		  ssl_stapling_verify on;
		  ssl_trusted_certificate /etc/nginx/certs/example.com.crt;
		  resolver 8.8.4.4 8.8.8.8 valid=300s;
		  resolver_timeout 15s;
	  add_header Strict-Transport-Security "max-age=15768000; includeSubDomains; preload";
 	  add_header X-Frame-Options   sameorigin;
	  add_header Alternate-Protocol  443:npn-spdy/3;
	  location /ani/ {
	      rewrite https://example.com/ani/(.*)$ http://127.0.0.1:4545/ break;
	      proxy_pass http://127.0.0.1:4545/;
	      proxy_redirect http://127.0.0.1:4545/ $scheme://$host/ani/;
	      proxy_http_version 1.1;
	      proxy_set_header Upgrade $http_upgrade;
	      proxy_set_header Connection $connection_upgrade;
	      proxy_read_timeout 20d;
    }
}

```

## Systemd service file for easy management

Add the below to ani.services in `/etc/systemd/system/multi-user.target.wants/ani.service`

Start with `service ani start`

Use `sudo systemctl enable ani.service` to enable start on boot

```
[Unit]
Description=ANI Visualization
[Service]
Type=forking
ExecStart=/usr/bin/screen -d -m -fa -S anivis /usr/local/bin/R -e "shiny::runApp(host='127.0.0.1',port=4545,'/opt/aniplot')"
ExecStop=/usr/bin/screen -S anivis -X quit
[Install]
WantedBy=multi-user.target
```
