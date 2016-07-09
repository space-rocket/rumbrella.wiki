# 1. Install packages
`apt-get update`

`apt-get install sudo`

`sudo apt-get update`

`sudo apt-get install nginx`

`wget https://packages.erlang-solutions.com/erlang-solutions_1.0_all.deb && dpkg -i erlang-solutions_1.0_all.deb`

`sudo apt-get update`

`sudo apt-get install esl-erlang`

`sudo apt-get install elixir`

`mix local.hex`

`wget https://packages.erlang-solutions.com/erlang-solutions_1.0_all.deb && sudo dpkg -i erlang-`

`solutions_1.0_all.deb`

`sudo apt-get update`

`sudo apt-get install esl-erlang`

`rm erlang-solutions_1.0_all.deb`

`mix archive.install https://github.com/phoenixframework/archives/raw/master/phoenix_new.ez`

`curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -`

`sudo apt-get install ${NODEPKG}`

`sudo apt-get install inotify-tools`

`sudo apt-get install -y nodejs`

`sudo apt-get install -y build-essential`

# 2. Postgres setup

`sudo apt-get install postgresql postgresql-client postgresql-doc`

`sudo su - postgres`

`createuser -dRSP rumbl --pwprompt`

`createdb -O rumbl rumbl`

`psql`

`\list`

`\q`

`exit`

# 3. NginX setup

`sudo rm /etc/nginx/sites-available/rumbl && sudo rm /etc/nginx/sites-enabled/rumbl && sudo nano /etc/nginx/sites-available/rumbl`

`sudo nano /etc/nginx/sites-available/rumbl`

```
upstream rumbl {
    server 127.0.0.1:8888;
}
# The following map statement is required
# if you plan to support channels. See https://www.nginx.com/blog/websocket-nginx/
map $http_upgrade $connection_upgrade {
    default upgrade;
    '' close;
}
server{
    listen 80;
    server_name .rumbl.ignitor.io;

    location / {
        try_files $uri @proxy;
    }

    location @proxy {
        include proxy_params;
        proxy_redirect off;
        proxy_pass http://rumbl;
        # The following two headers need to be set in order
        # to keep the websocket connection open. Otherwise you'll see
        # HTTP 400's being returned from websocket connections.
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }
}
```

`sudo ln -s /etc/nginx/sites-available/rumbl /etc/nginx/sites-enabled/rumbl`

`sudo service nginx restart`

# 4. Install App

`sudo userdel rumbl `

`sudo rm -rf /home/rumbl`

`sudo adduser rumbl`

`sudo passwd rumbl`

`sudo su - rumbl`

`git clone -b exrm https://git@github.com/space-rocket/rumbrella.git rumbl`

`mkdir -p /home/rumbl/app`

`cp rumbl/rel/rumbl/releases/0.0.1/rumbl.tar.gz /home/rumbl/app`

`sudo chown rumbl:rumbl /home/rumbl/app -R`


`cd /home/rumbl/app`

`tar xfz /home/rumbl/app/rumbl.tar.gz`

`/home/rumbl/app/bin/rumbl start`

`/home/rumbl/app/bin/rumbl ping`

`/home/rumbl/app/bin/rumbl stop`

`nano config/prod.secret.exs`

```
config :rumbl, Rumbl.Repo,
  adapter: Ecto.Adapters.Postgres,
  username: "rumbl",
  password: "rumbl",
  database: "rumbl_prod",
  pool_size: 20
```

`npm install`


# 5. Systemd setup

`ls /etc/systemd/system/`

`sudo rm /etc/systemd/system/rumbl.service && sudo nano /etc/systemd/system/rumbl.service`

```
[Unit]
Description=rumbl service

[Service]
WorkingDirectory=/home/rumbl/app
ExecStart=/home/rumbl/app/apps/rumbl/rel/rumbl/bin/rumbl foreground
Environment=MIX_ENV=prod PORT=8888
Restart=always
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=rumbl
User=rumbl
UserGroup=rumbl

[Install]
WantedBy=multi-user.target
```

`sudo service nginx restart`

`sudo systemctl daemon-reload`

`sudo systemctl enable rumbl`

`sudo systemctl start rumbl`

`sudo systemctl start rumbl.service`

`sudo systemctl status rumbl -l`

`sudo journalctl -u rumbl`
