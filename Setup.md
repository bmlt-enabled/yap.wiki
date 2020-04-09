
Here is an [instructional video](https://www.dropbox.com/s/e59dzal4rkkcl2r/twilio.mp4?dl=0) that might assist you.

**This will require that you have an SSL certificate installed on your webserver to transit a secure connection.  This is required by Twilio.**

1. Create a new virtual application or add the yap code to an existing folder.  You can always find the latest stable version here (be sure download the yap-x-x-x.zip file and not the source code): [https://github.com/bmlt-enabled/yap/releases/latest](https://github.com/bmlt-enabled/yap/releases/latest).  You can also try out or help test the latest bleeding edge features by installing one of the [unreleased versions](https://archives.bmlt.app/index.html#yap/).  The newest version would always be the highest numbered build.  

2. You will need to set up a new blank MySQL database.  Be sure to set up backups on your database as well.  Your hosting provider may cover this more.  Take note of the configuration host, database name, username and password.

3. Once the application is configured visit the url where the application was installed.  This will redirect you to an installer page.  Fill out all the settings and when you are done copy and paste the result into a file called config.php on your server.  If done correctly the database will automatically initialize and redirect you to the admin login page.

      * You will need to enter your twilio_account_sid and twilio_auth_token.  You can find this on your account dashboard.  ![alt text](https://raw.githubusercontent.com/bmlt-enabled/yap/master/resources/twilio-auth-v2.png)  You can also use a different Twilio account using the admin portal under "Service Bodies".  Keep in mind that if a key or keys are set at any parent above, all child service bodies will inherit that key.  In order to use a key, just specify `override_service_body_id` in your webhook with the applicable id.

      * Be sure to get a Google Maps API key (for google_api_key)  Make sure you have "Google Maps Geocoding API" and "Google Maps Time Zone API" enabled on your credentials.  This key must be separate from your BMLT key with no server restrictions, this is safe because yap never passes the key client side.  Your key however, should have an IP-based restriction if possible.  You can get your server IP from your hosting provider.  You can login into your Google API console here: [https://console.cloud.google.com/apis/](https://console.cloud.google.com/apis/).  This article may be useful [https://bmlt.app/google-maps-api-keys-and-geolocation-issues/](https://bmlt.app/google-maps-api-keys-and-geolocation-issues/).

4. You will need to set up a Twilio account, and do the following.  Purchase a phone number (typically you would buy one for your locale, tollfree is pretty much unnecessary these days).  Configure that number to point to a Webhook.  It would be something like https://example.com/index.php.  You can also configure [[SMS Gateway]] and [[Call Detail Records]] from this section well. 
  
5. Make a call to your number and try it out.  If there is a problem the debugger in the Twilio console will let you know why.  Most likely you did not setup your config.php file correctly.

6. There are many ways to customize the config.php and also to set overrides.  See the rest of this documentation and the page on [[Configuration Precedence]]