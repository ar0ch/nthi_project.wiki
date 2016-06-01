# Running the shinyapp
In `screen`, `tmux` or `dtach` 
```
 R -e "shiny::runApp(host='127.0.0.1',port=4545,'/opt/aniplot')"
```
## Debian/Ubuntu flavored distros

`apt-get install r-base r-base-dev gnuplot` 

Get Caddy from http://caddyserver.com/

If running as a non-root user (and you don't have root at all), pick a port >1024. 

If running as a non-root user but you have root access, you can use the below to allow `caddy` to bind port 80 and 443

`setcap cap_net_bind_service=+ep /opt/caddy`



## R packages

```
install.packages('shiny')  
install.packages('plotly')  
install.packages('RColorBrewer')  
```

## Caddy file

Place the below into the same folder as the `caddy` executable, named `Caddyfile`. Run `caddy` in screen/tmux/whatever

[example_caddyfile](https://nthi.io/aroon/ani_vis/src/master/example_caddyfile)
```
ani.nthi.io {
        errors /var/logs/caddy/errors_ani.log
        log /var/logs/caddy/log_ani.log
	proxy /websocket/ http://127.0.0.1:4545 {
	websocket }
        proxy / http://127.0.0.1:4545 {
	proxy_header Host {host}
	proxy_header X-Real-IP {remote}
	proxy_header X-Forwarded-Proto {scheme}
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

