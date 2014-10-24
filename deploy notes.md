App path: /var/www/mc-aws-cp

##Software
 * apache2
 * wsgi
 * redis- `sudo apt-get install redis-server`
 * celery
 * mysql?
 * sudo apt-get install python-dev
 * sudo apt-get install python-mysqldb
 * sudo apt-get install libmysqlclient-dev

## wsgi configuration
```
ubuntu@ip-172-31-38-135:/var/www/mc-aws-cp$ cat /etc/apache2/sites-available/wsgi.conf
<VirtualHost *:443>
	SSLEngine on
	SSLProtocol all -SSLv2 -SSLv3
	SSLCipherSuite ALL:!ADH:!EXPORT:!SSLv2:RC4+RSA:+HIGH:+MEDIUM:!LOW
	ServerName xxx.yyy.co
	#ServerAdmin admin@mywebsite.com
	WSGIScriptAlias / /var/www/mc-aws-cp/minecontrol.wsgi
	<Directory /var/www/mc-aws-cp/minecontrol/>
		Order allow,deny
		Allow from all
	</Directory>
	Alias /static /var/www/mc-aws-cp/minecontrol/static
	<Directory /var/www/mc-aws-cp/minecontrol/static/>
		Order allow,deny
		Allow from all
	</Directory>
	SSLCertificateFile /data/ssl/server.crt
	SSLCertificateKeyFile /data/ssl/server.key
	SSLCertificateChainFile /data/ssl/sub.class1.server.ca.pem
	ErrorLog ${APACHE_LOG_DIR}/wsgi_error.log
	LogLevel warn
	CustomLog ${APACHE_LOG_DIR}/wsgi_access.log combined
</VirtualHost>
```

** TODO: Run as different user

See http://flask.pocoo.org/docs/0.10/deploying/mod_wsgi/


## Redis
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-redis


## Launching Celery (from venv)
```
celery -A minecontrol.mycelery.celery worker -l info
```