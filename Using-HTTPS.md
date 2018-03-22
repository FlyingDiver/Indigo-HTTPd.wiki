To use the HTTPS protocol, the plugin has to have a certificate file.  To create a self-signed certificate file, run this command in a Terminal session:

    openssl req -new -x509 -keyout httpd_server.pem -out httpd_server.pem -days 365 -nodes

Then move the httpd_server.pem file that's been created to the main Indigo directory, usually '/Library/Application Support/Perceptive Automation/Indigo 7'.