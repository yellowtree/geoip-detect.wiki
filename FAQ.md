## Technically speaking, how could I verify if my visitor comes from Germany?

Put this code somewhere in your template files:

```php
$userInfo = geoip_detect2_get_info_from_current_ip();
if ($userInfo->country->isoCode == 'de')
    echo 'Hallo! Schön dass Sie hier sind!';
```

To see which property names are supported, refer to the [Lookup page](http://wordpress.org/plugins/geoip-detect/screenshots/).

Or, add the plugin shortcode somewhere in the page or post content:

    Wie ist das Wetter in [geoip_detect2 property="country.name" lang="de" default="ihrem Land"] ?

For more information, check the [API Documentation](https://github.com/yellowtree/wp-geoip-detect/wiki/API-Documentation) and [API Usage Examples](https://github.com/yellowtree/wp-geoip-detect/wiki/API-Usage-Examples).  

## Which data source should I choose?

Each source has its advantages and disadvantages:

                                          |    Cost   |  Precision | Lookup Speed
------------------------------------------|:---------:|:----------:|:---------:
HostIP.info                               |   Free    |  Low       | Low (Web-API) 
Maxmind GeoIP2 Lite City/Country database |   Free    | Medium     | High (File)
Maxmind GeoIP2 City/Country database      |   relatively high (depending on the plan)    | High       | High (File)
Maxmind GeoIP2 Precision                  |  not so high (for low traffic/use, paid per lookup query)   | High       | Low (Web-API)

* If you choose "automatic", this plugin will install "Maxmind GeoIP2 Lite City" and update it monthly. This is the easiest option. However, beware that the Lite database is not licensed GPL, but Creative Commons ShareAlike-Attribution (see FAQ below).
* If you choose "manual", you can use any of the file-based Maxmind-Databases. It's recommended that you update the database regularly, for example by using the [shell script provided by Maxmind](http://dev.maxmind.com/geoip/geoipupdate/).
* Column _Precision_: To compare the commercial and the free data of Maxmind, see [accuracy stats per country](https://www.maxmind.com/en/geoip2-city-database-accuracy).


## The Maxmind Lite databases are licensed Creative Commons ShareAlike-Attribution. When do I need to give attribution?

Maxmind is writing:

<pre>
"In most cases, a Wordpress site or other site that auto-detects
a default location/currency/language is not providing the GeoLite data
to others so they do not need to attribute. In contrast, a site that
allows users to look-up their own or other IP addresses would not 
to attribute since the data is being provided to others. ...

Please take a look at the following FAQ:
https://wiki.creativecommons.org/FAQ#Do_I_always_have_to_attribute_the_creator_of_the_licensed_material.3F "
</pre>

Link to the official Licence information:
http://dev.maxmind.com/geoip/geoip2/geolite2/

## Does this plugin work in a MultiSite-Network environment?

Maybe. I haven't tested it.
