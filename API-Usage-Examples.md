_(Feel free to add your own.)_

## Basic Use

```php
$userInfo = geoip_detect2_get_info_from_current_ip();
if ($userInfo->country->isoCode == 'de')
    echo 'Hallo! Schön dass Sie hier sind!';
```


## Shortcode Examples

<pre>
[geoip_detect2 property="country"] -> Germany
[geoip_detect2 property="country.isoCode"] -> de

[geoip_detect2 property="country" lang="de"] -> Deutschland
[geoip_detect2 property="country.confidence" default="default value"] -> default value
</pre>

## Complete Solutions

Test if a country is part of the economic [Asia-Pacific (APAC)](https://en.wikipedia.org/wiki/Asia-Pacific).