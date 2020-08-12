This guide assumes you that you have walked through the deployment instructions listed on README.md.

Since the server builtin Flask is for test only, which cannot be used as a production server, it is necessary to install another productive server for production usage. This guide will use [uWSGI](https://uwsgi-docs.readthedocs.io/en/latest/index.html) and [NGINX](https://www.nginx.com/) as recommendation setup for production.

1. Follow the descriptions in [uWSGI's installing page](https://uwsgi-docs.readthedocs.io/en/latest/Install.html) to install uWSGI to your system. In our case, you should choose to use pip to install it with python support.

2. Create a file named `uwsgi.ini` under the web system's root directory:
```ini
[uwsgi]
module = app:app # callable app object

master = true # use master process to control others
processes = 4 # the number of processes
threads = 2 # the number of threads under each process
virtualenv = /var/www/nottingtable-flask/venv # the venv directory of the project

socket = nottingtable.sock # unix socket file
chmod-socket = 660 # socket permission
vacuum = true # auto-delete socket file or log file after shutting down the uWSGI server

die-on-term = true
```