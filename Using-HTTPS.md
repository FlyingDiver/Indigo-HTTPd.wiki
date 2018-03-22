To use the HTTPS protocol, the plugin has to have a certificate file.  To create a self-signed certificate file, run this command:

    openssl req -new -x509 -keyout server.pem -out server.pem -days 365 -nodes
