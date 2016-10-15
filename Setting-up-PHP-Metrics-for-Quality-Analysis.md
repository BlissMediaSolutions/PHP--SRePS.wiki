PHP Metrics provides metrics of PHP code based upon quality, maintainability, cohesion, etc.
This can easily be installed on the LAMP stack, from where you can then generate a report of your PHP code.

From the Bash prompt of your LAMP Stack, enter the following commands - this will initially install Composer:      
`cd /usr/src`   
`sudo apt-get install curl php5-cli`   
`curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer`   

Once Composer is installed, setup PHPMetrics by the following commands at Bash:   
`wget https://github.com/phpmetrics/PhpMetrics/raw/master/build/phpmetrics.phar`   
`chmod +x phpmetrics.phar`   
`mv phpmetrics.phar /usr/local/bin/phpmetrics`

then verify this was installed correctly, by checking the version of PHPMetric via the following command:      
`phpmetrics --version`   
   
Once we have confirmed that Composer and phpmetrics has been installed globally, we can then generate a HTML report.  To produce this report, from the Bash command enter:   
`phpmetrics --report-html=/var/www/PHPS/Myreport.html /var/www/PHPS/php`   
where `html=/var/www/PHPS/Myreport.html` is the name and location where the HTML report will be created,   
and `/var/www/PHPS/php` is the location of the PHP files to be analysed for the report.   
   
Further information about PHPMetrics, can be found here;
http://www.phpmetrics.org/


