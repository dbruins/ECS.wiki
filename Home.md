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
* edit  /etc/apache2/sites-available/000-default.conf and add:
```
WSGIScriptAlias / /var/www/ECS/Django/ECS_GUI/ECS_GUI/wsgi.py
WSGIDaemonProcess ecs python-home=<path-to-virtual-python-env>  python-path=/var/www/ECS/Django/ECS_GUI/ home=/var/www/ECS/ user=<user-name>
WSGIProcessGroup ecs

<Directory /var/www/ECS/Django/ECS_GUI/ECS_GUI/>
  <Files wsgi.py>
    Require all granted
  </Files>
</Directory>

Alias /static/ /var/www/ECS/Django/ECS_GUI/GUI/static/

<Directory /var/www/ECS/Django/ECS_GUI/GUI/static/>
  Require all granted
</Directory>
```
* in ECS/Django/ECS_GUI/ECS_GUI/settings.py set ``PATH_TO_PROJECT = "/var/www/ECS"`` and PATH and ``LOG_PATH_ECS = "/var/www/ECS/logECS"``


