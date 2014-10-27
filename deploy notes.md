App path: /var/www/mc-aws-cp

##Software
 * git - `sudo apt-get install git`
 * nginx - `sudo apt-get install nginx`
 * python-uwsgi - `pip install uwsgi`
 * redis - `sudo apt-get install redis-server`
 * celery
 * mysql?
 * sudo apt-get install python-dev
 * sudo apt-get install python-mysqldb
 * sudo apt-get install libmysqlclient-dev

## nginx configuration
```
prentice@s1:~$ cat /etc/nginx/sites-enabled/minecontrol 

upstream minecontrol {
	server unix://tmp/minecontrol.sock;
}

server {
	listen 443 ssl;
#	server_name .minecontrol.us;

	ssl on;
	ssl_certificate /srv/ssl/server.crt;
	ssl_certificate_key /srv/ssl/server.key;

	ssl_session_timeout 5m;

	access_log /var/log/nginx/minecontrol_access.log;
	error_log /var/log/nginx/minecontrol_error.log;

	ssl_protocols               TLSv1 TLSv1.1 TLSv1.2;
	ssl_ciphers                 EECDH+AES128:RSA+AES128:EECDH+AES256:RSA+AES256:EECDH+3DES:RSA+3DES:EECDH+RC4:RSA+RC4:!MD5;
	ssl_prefer_server_ciphers   on;

#	ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
#	ssl_ciphers "HIGH:!aNULL:!MD5 or HIGH:!aNULL:!MD5:!3DES";
#	ssl_prefer_server_ciphers on;

	location / {
		uwsgi_pass minecontrol;
		include /srv/mc-aws-cp/uwsgi_params;
	}
}
```
```
prentice@s1:/srv/mc-aws-cp$ cat uwsgi_params 
uwsgi_param	QUERY_STRING		$query_string;
uwsgi_param	REQUEST_METHOD		$request_method;
uwsgi_param	CONTENT_TYPE		$content_type;
uwsgi_param	CONTENT_LENGTH		$content_length;

uwsgi_param	REQUEST_URI		$request_uri;
uwsgi_param	PATH_INFO		$document_uri;
uwsgi_param	DOCUMENT_ROOT		$document_root;
uwsgi_param	SERVER_PROTOCOL		$server_protocol;
uwsgi_param	UWSGI_SCHEME		$scheme;

uwsgi_param	REMOTE_ADDR		$remote_addr;
uwsgi_param	REMOTE_PORT		$remote_port;
uwsgi_param	SERVER_PORT		$server_port;
uwsgi_param	SERVER_NAME		$server_name;
```

## upstart scripts
```
prentice@s1:~$ cat /etc/init/minecontrol.conf 
start on runlevel [2345]
stop on runlevel [^2345]
 
setuid minecontrol 
setgid minecontrol 

respawn
respawn limit 20 5
 
exec /usr/local/bin/uwsgi --master -s /tmp/minecontrol.sock --pythonpath "/srv/mc-aws-cp" --file "/srv/mc-aws-cp/minecontrol" --callable app --module minecontrol --processes 4 -H "/srv/mc-aws-cp/.env" --enable-threads --uid minecontrol --gid minecontrol --chmod-socket=664 
```

```
prentice@s1:~$ cat /etc/init/minecontrol-celery-worker.conf 
# celery workers for minecontrol
start on runlevel [2345]
stop on runlevel [^2345]

chdir /srv/mc-aws-cp
setuid minecontrol 
setgid minecontrol 

respawn
respawn limit 20 5

script
	. .env/bin/activate
	exec celery -A minecontrol.mycelery.celery worker -l info --logfile="/srv/log/celery-%n.log"
end script
```

## Launching Celery (from venv)
```
celery -A minecontrol.mycelery.celery worker -l info
```

## Firewall
```
prentice@pw10n:~$ sudo ufw status
Status: active

To                         Action      From
--                         ------      ----
22                         ALLOW       Anywhere
80                         ALLOW       Anywhere
443                        ALLOW       Anywhere
22 (v6)                    ALLOW       Anywhere (v6)
80 (v6)                    ALLOW       Anywhere (v6)
443 (v6)                   ALLOW       Anywhere (v6)
```

## uwsgi build
```
    ################# uWSGI configuration #################
    
    pcre = False
    kernel = Linux
    malloc = libc
    execinfo = False
    ifaddrs = True
    ssl = False
    zlib = False
    locking = pthread_mutex
    plugin_dir = .
    timer = timerfd
    yaml = embedded
    json = False
    filemonitor = inotify
    routing = False
    debug = False
    capabilities = False
    xml = expat
    event = epoll
    
    ############## end of uWSGI configuration #############
    total build time: 46 seconds
    *** uWSGI is ready, launch it with /usr/local/bin/uwsgi ***
    
Successfully installed uwsgi
```

## Self-signed Certificate
```
openssl genrsa -des3 -out server.key 2048

openssl req -new -key server.key -out server.csr

cp server.key server.key.org
openssl rsa -in server.key.org -out server.key

openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt
```

## Migrating data
```
ATTACH 'old.db' AS OLD;
ATTACH 'new.db' AS NEW;
INSERT INTO NEW.User SELECT * FROM OLD.User;
```
http://stackoverflow.com/questions/2359205/copying-data-from-one-sqlite-db-to-another

## Configure boto
```
prentice@s1:/srv$ cat /etc/boto.cfg
[Credentials]
aws_access_key_id = 
aws_secret_access_key = 
```