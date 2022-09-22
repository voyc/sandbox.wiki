# Python

## Python Scripts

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

## Python Web App

We already have python cgi available, as in <a href=index.cgi>index.cgi</a>.
But cgi is not an efficient way to run python.
So now we will setup a more modern python implementation.<br/>
See a2hosting docs here.</br>
<a href='https://www.a2hosting.com/kb/cpanel/cpanel-software/using-the-python-selector'>How to use the Python Selector in cPanel</a></br>
<a href='https://www.a2hosting.com/kb/developer-corner/python'>Python Articles</a></br>

### Web Server Gateway Interface (WSGI)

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

### Virtual Environment

The cPanel, Setup Python App, program already created a virtual environment for this app.
Its location is /home/username/virtualenv/webprod/sandbox/sandbox/html/pvc/3.7.
This folder contains bin/, lib/, and lib64 folders.
To activate this enviroment offline.
source /home/username/virtualenv/webprod/sandbox/sandbox/html/pvc/3.7

Then I can install packages using Pip, and these packages are available to the web app as well.

### websockets

