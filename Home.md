# Sandbox Wiki

Useful commands

    tail -f sandbox.log | sed '/ruby/d;/   import/d'
    
    source /home/voyccom/virtualenv/webprod/sandbox/sandbox/html/pvc/3.7/bin/activate

[[Default a2hosting subdomain]]

[[Python]]

[[Database]]

[[Logs]]

### database

The A2 Hosting installation of phpPgAdmin is bogus.  Do everything from psql.

    psql -U voyccom_jhagstrand -d voyccom_mai
    password is in .pgpass
    \h list SQL commands
    \? list psql commands
    \dt list tables in public schema
    SELECT * FROM information_schema.tables WHERE table_schema = 'mai';

### directory architecture

    /webprod                                    - root for all apps
    /webprod/sandbox                            - git clone location
    /webprod/sandbox/sandbox/                   - repository
    /webprod/sandbox/sandbox/.git
    /webprod/sandbox/sandbox/html               - document root
    /webprod/sandbox/sandbox/html/svc.php       - php service entry point
    /webprod/sandbox/sandbox/html/pvc/wsgi.py   - python service entry point
    /webprod/sandbox/sandbox/python             - python services
    /webprod/sandbox/sandbox/php                - php services

### url architecture
    http://sandbox.voyc.com/index.php           - main page
    http://sandbox.voyc.com/svc/getalpha        - php service
    http://sandbox.voyc.com/pvc/getsmart        - python service

### Service architecture

Comm is the javascript object used to call services, both php and python.
It has one public method: request().

PHP entry point
./htaccess url rewrite changes /svc/ to svc.php, the entry point for php services

Python entry point
a2hosting, cPanel, setup Python app, sets entry point to passenger_wsgi.py, function application()

test Comm
  * python pvc
  * pack and unpack complex javascript objects
  * equally effectively in php and python
  * set of stock test services, svc and pvc
  * to test various aspects
  * guru echo
  * mai database read
  * push complex object for database update
  * plot graphic and display in webpage

### Mod 1

<li>make html the docroot, in cPanel subdomains</li>
<li>delete cgi-bin folder (cgi scripts can run in any folder)</li>
<li>add <a href=phpinfo.php>phpinfo.php</a></li>
<li>add php.ini, to turn on logging to sandbox.log. (Did not take effect until I viewed cPanel, Select PHP Version.)</li>
<li>add .htaccess with a lsapi_phpini directive to apply php.ini to all folders.</li>
</ul>

### Python Scripts

I can test my python script from the command line.</br>
python index.cgi</br>
</br>
In the default a2hosting account, I can run any version of python.</br/>
python --version</br/>
python3 --version</br/>
python3.7 --version</br/>
</br>
I can also create a virtual environment, in which I can use pip to install packages.</br>
Then I can use this environment to run cgi scripts.</br>

### Python Web App

We already have python cgi available, as in <a href=index.cgi>index.cgi</a>.
But cgi is not an efficient way to run python.
So now we will setup a more modern python implementation.<br/>
See a2hosting docs here.</br>
<a href='https://www.a2hosting.com/kb/cpanel/cpanel-software/using-the-python-selector'>How to use the Python Selector in cPanel</a></br>
<a href='https://www.a2hosting.com/kb/developer-corner/python'>Python Articles</a></br>

#### Web Server Gateway Interface (WSGI)

In cPanel, Setup Python App, Create Application.
</br>
Fill in the form thusly:
<ul>
<li>Python version:  3.7.12</li>
<li>Application root:  /home/username/webprod/sandbox/sandbox/html/pvc</li>
<li>Application URL: sandbox.voyc.com/pvc</li>
<li>Application startup file: passenger_wsgi.py   (default, created automatically)</li>
<li>Application Entry point: application    (default, the name of a function in the startup file) </li>
<li>Passenger log file: /home/username/logs/user/sandbox.py.log</li>
</ul>

Evidently this is Phusion Passenger.</br>
From the URL we can call only one python function: the Entry Point in the Startup File. <a href=pvc>/pvc</a></br>
Page navigation must be handled by the entry point function.</br>
Presumably one could create multiple applications on one subdomain?</br>
</br>
The Application Root is similar to DocRoot.</br>
The setup creates this folder and installs the startup file and three folders.</br>
passenger_wsgi.py  public/  __pycache__/  tmp/</br>
</br>
This application can be stopped, restarted, and destroyed from the cPanel page.</br>
I sometimes need to do a restart to make my program changes take effect. </br>

#### Virtual Environment

The cPanel, Setup Python App, program already created a virtual environment for this app.
Its location is /home/username/virtualenv/webprod/sandbox/sandbox/html/pvc/3.7.
This folder contains bin/, lib/, and lib64 folders.
To activate this enviroment offline.
source /home/username/virtualenv/webprod/sandbox/sandbox/html/pvc/3.7

Then I can install packages using Pip, and these packages are available to the web app as well.

#### websockets

### Summary of logs

javascript logs to the console.</br>

The apache logs can be read at cPanel, Errors.</br>

User log file locations are defined here:
<ul>
<li>php: defined in ../config.php</li>
<li>php compile errors: defined in php.ini</li>
<li>python: defined in cPanel, Setup Python Apps</li>
</ul>

We are routing all user logging to one file: /home/username/logs/user/sandbox.log</br>
