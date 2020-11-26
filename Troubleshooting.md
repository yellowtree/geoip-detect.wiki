Here is a list of common problems and how to debug them.

## Country X is detected for my IP, but I know country Y is correct?

This can be because of one of these 3 common problems:
- Check if the detected IP of the client is the correct (see "He says my IP is X, but I know it is Y?")
- Do you use a page caching plugin? (see "Sometimes the IP detection shows the correct results, but sometimes not?")
- Is the data of the database provider wrong? (see "How can I check if the database provider has the correct information?")

## He says my IP is X, but I know it is Y?

How to diagnose:
Go to the backend to `Tools > Geolocation Lookup`. The IP shown at `Your current IP:` is the detected IP. Click on `(Not correct?)`  should be the same as the one listed at `Real client IP`



Reverse proxy?

## Sometimes the IP detection shows the correct results, but sometimes not?

How to diagnose:
----------------

Do you use a site cache, or a HTML optimizing plugin? (Does it work when you are logged in in the Wordpress backend, and only sometimes/not at all when you are logged out. Then most certainly it is a caching mechanism.)

Is there a CDN/reverse proxy in front of your server? The plugin tries to disable the site caching mechanism of such proxies, but it's up to them if they honor these requests or not. 

If you can, disable the caching globally to check if that's the problem.

Possible solutions:
-------------------

- Enable the option "Disable caching a page that contains a shortcode or API call to geo-dependent functions.". This option should be enabled if you use any kind of site cache, or you make sure that those sites are not cached differently.
- Or: Use the AJAX mode instead (might need some JS programming). It is made for the use-case of site plugins.


## How can I check if the database provider has the correct information?

Check the IP under `Tools > Geolocation Lookup`. It will show all properties that the plugin provides.
The plugin takes the data of the data sources and tries to add data (such as the timezone, flag, etc.).

Try looking up the IP directly at the vendor:
- Hostinfo: https://hostip.info/
- Maxmind: https://www.maxmind.com/en/geoip-demo
 * This is the data available in Maxmind Precision, a paid plan of Maxmind. The Lite database is less accurate.
- Ipstack: https://ipstack.com/

If they have the wrong information, contact them about it, they might correct the information in their database. 
If it is correct at their site, but not correct/missing in the plugin, then write me a bug report (see next question).

## Which informations do you need for a bug report?

Most important:
- Which feature of the plugin is not working / should be improved?
- If you see PHP Errors/Notices, please copy them

Important context information:
- Which data source are you using?
- Which site cache plugin are you using (if any)?
- Did you try the suggested solutions above?
- Plugin Version, PHP Version?
- Any special server setup (Cloud? Docker? etc.)