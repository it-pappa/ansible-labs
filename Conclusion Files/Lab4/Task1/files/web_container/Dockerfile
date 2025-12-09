#FROM registry.redhat.io/rhel8/httpd-24         # If you have an Red Hat Account
#FROM quay.io/fedora/httpd-24                   # If you dont have an Red Hat Account

CMD mkdir /var/www/html/fonts

# Add application sources
COPY www/index.html /var/www/html/index.html
COPY www/fonts/* /var/www/html/fonts/

# The run script uses standard ways to run the application
CMD run-httpd

