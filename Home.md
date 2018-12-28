Welcome to the Indigo-HTTPd wiki!

This [Indigo](http://www.indigodomo.com/) plugin provides an http/https server inside Indigo.  This is primarily used for web services like IFTTT to communicate with Indigo.

### Installation Instructions

1. Download latest release [here](https://github.com/FlyingDiver/Indigo-HTTPd/releases) or from the [Indigo Plugin Store](http://www.indigodomo.com/pluginstore/).
2. Follow [standard plugin installation process](http://wiki.indigodomo.com/doku.php?id=indigo_7_documentation:getting_started#installing_plugins_configuring_plugin_settings_permanently_removing_plugins).
3. Configure the plugin
4. Enter a username and password.  These are ONLY used for the plugin.  Do NOT use your Indigo or IFTTT logins.
5. Enter port number(s).  The defaults should work.  Change them if you want.  They must be > 1024 and not used by anything else on your Indigo server or your router.
6. If you're enabling HTTPS, you need a certificate file.  See [[Using HTTPS]].
7. Set up port forwarding on your router to forward the selected ports to your Indigo server.  The internal port(s) must match the port(s) configured in the plugin (step 5).  The external ports can be different - those will be used in the [[IFTTT Webhooks]].

For instructions on setting up IFTTT, see [[IFTTT Webhooks]]

Starting with release 1.3.0, the plugin supports both GET and POST methods.  When a POST call is processed, the payload of the POST request is broadcast: 
````
indigo.server.broadcastToSubscribers(u"httpd_post_payload", payload)
````
This allows other plugins (or background Python scripts) to use the HTTPd plugin to receive HTTP requests.

See the "Broadcast and subscribe interprocess communication" section of https://forums.indigodomo.com/viewtopic.php?f=2&t=17039#p126067 for more info.