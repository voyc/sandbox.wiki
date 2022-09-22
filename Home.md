# Sandbox Wiki

Useful commands

    tail -f sandbox.log | sed '/ruby/d;/   import/d'
    
    source /home/voyccom/virtualenv/webprod/sandbox/sandbox/html/pvc/3.7/bin/activate

[[Default a2hosting subdomain]]

[[Python]]

[[Database]]

[[Logs]]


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
