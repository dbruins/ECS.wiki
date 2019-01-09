Welcome to the ECS wiki!

Dependencies:
*  python3.7
*  django
*  zmq 
*  paramiko 
*  django-guardian
*  django-widget-tweaks 
*  zc.lockfile
*  sqlite3

Deploy on apache2:
* copy Project to /var/www/ECS
* create file /etc/apache2/sites-available/ECS.conf and add:
```
<VirtualHost *:80>
	ServerName localhost

	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/ECS

	ErrorLog ${APACHE_LOG_DIR}/errorECS.log
	CustomLog ${APACHE_LOG_DIR}/accessECS.log combined

	# For most configuration files from conf-available/, which are
	# enabled or disabled at a global level, it is possible to
	# include a line for only one particular virtual host. For example the
	# following line enables the CGI configuration for this host only
	# after it has been globally disabled with "a2disconf".
	#Include conf-available/serve-cgi-bin.conf
	WSGIScriptAlias / /var/www/ECS/Django/ECS_GUI/ECS_GUI/wsgi.py
	WSGIDaemonProcess test python-home=/home/daniel/Dokumente/Masterarbeit/virtenv/ECSenv  python-path=/var/www/ECS/Django/ECS_GUI/ home=/var/www/ECS/ user=daniel
	WSGIProcessGroup test

	<Directory /var/www/ECS/Django/ECS_GUI/ECS_GUI/>
		<Files wsgi.py>
			Require all granted
		</Files>
	</Directory>

	Alias /static/ /var/www/ECS/Django/ECS_GUI/GUI/static/

	<Directory /var/www/ECS/Django/ECS_GUI/GUI/static/>
		Require all granted
	</Directory>

</VirtualHost>
```
* run ``sudo a2ensite ECS`` and ``sudo systemctl reload apache2``
* in ECS/Django/ECS_GUI/ECS_GUI/settings.py set ``PATH_TO_PROJECT = "/var/www/ECS"`` and PATH and ``LOG_PATH_ECS = "/var/www/ECS/logECS"``


