## Deploying a flask app

Flask profject structure:

    myapp/
        app.py

### Installing nginx

    sudo apt-get install nginx

### Create nginx configuration `/etc/nginx/sites-available/myapp`

    server {
        location / { try_files $uri @yourapplication; }

        location @yourapplication {
            include uwsgi_params;
            uwsgi_pass unix:/tmp/uwsgi.sock;
        }
    }

### Activate the app, from `/etc/nginx/sites-enabled`

    sudo ln -s /etc/nginx/sites-available/myapp myapp

### Start nginx

    sudo service nginx start

### Installing uwsgi

    pip install uwsgi

### Running uwsgi from `myapp/`

    /home/gdev/.virtualenvs/myapp/bin/uwsgi --socket 0.0.0.0:8080 --protocol=http -w app:app --logto /tmp/myapp_debug.log &

Access the web page at `http://your.ip.number:8080`

### proxy_pass references

- https://distinctplace.com/2017/04/19/nginx-resolver-explained/
- https://github.com/DmitryFillo/nginx-proxy-pitfalls
- https://tenzer.dk/nginx-with-dynamic-upstreams/
- https://dev.to/danielkun/nginx-everything-about-proxypass-2ona