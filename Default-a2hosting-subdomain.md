# Default A2 Hosting Subdomain



## Mod 1

<li>make html the docroot, in cPanel subdomains</li>
<li>delete cgi-bin folder (cgi scripts can run in any folder)</li>
<li>add <a href=phpinfo.php>phpinfo.php</a></li>
<li>add php.ini, to turn on logging to sandbox.log. (Did not take effect until I viewed cPanel, Select PHP Version.)</li>
<li>add .htaccess with a lsapi_phpini directive to apply php.ini to all folders.</li>
</ul>
