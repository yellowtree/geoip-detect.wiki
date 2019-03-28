## Functions

```php
/**
 * Get Geo-Information for a specific IP
 * @param string 			$ip 		IP-Adress (IPv4 or IPv6). 'me' is the current IP of the server.
 * @param array(string)		$locales 	List of locale codes to use in name property
 * 										from most preferred to least preferred. (Default: Site language, en)
 * @param array				Property names with options.
 * 		@param boolean 		$skipCache		TRUE: Do not use cache for this request. (Default: FALSE)
 * 		@param string       $source         Change the source for this request only. (Valid values: 'auto', 'manual', 'precision', 'header', 'hostinfo')
 * 		@param float 		$timeout		Total transaction timeout in seconds (Precision+HostIP.info API only) 
 * 		@param int			$connectTimeout Initial connection timeout in seconds (Precision API only)
 * @return YellowTree\GeoipDetect\DataSources\City	GeoInformation. (Actually, this is a subclass of \GeoIp2\Model\City)
 * 
 * @see https://github.com/maxmind/GeoIP2-php				API Usage
 * @see http://dev.maxmind.com/geoip/geoip2/web-services/	API Documentation
 *
 * @since 2.0.0
 * @since 2.4.0 New parameter $skipCache
 * @since 2.5.0 Parameter $skipCache has been renamed to $options with 'skipCache' property
 * @since 2.7.0 Parameter $options['source'] has been introduced
 */
function geoip_detect2_get_info_from_ip($ip, $locales = null, $options = array()) { ... }
```

```YellowTree\GeoipDetect\DataSources\City``` is a subclass of ```GeoIp2\Model\City``` and yes, for simplicity this object type is always used even if one of the country data sources is used. See the list of [[Record Properties]] that were added.

```php
/**
 * Get Geo-Information for the current IP
 *
 * @param array(string)		$locales	List of locale codes to use in name property
 * 										from most preferred to least preferred. (Default: Site language, en)
 * @param array				Property names with options.
 * 		@param boolean 		$skipCache		TRUE: Do not use cache for this request. (Default: FALSE)
 * 		@param string       $source         Change the source for this request only. (Valid values: 'auto', 'manual', 'precision', 'header', 'hostinfo')
 * 		@param float 		$timeout		Total transaction timeout in seconds (Precision+HostIP.info API only) 
 * 		@param int			$connectTimeout Initial connection timeout in seconds (Precision API only)
 * @return YellowTree\GeoipDetect\DataSources\City	GeoInformation.
 *
 * @since 2.0.0
 * @since 2.4.0 New parameter $skipCache
 * @since 2.5.0 Parameter $skipCache has been renamed to $options with 'skipCache' property
 * @since 2.7.0 Parameter $options['source'] has been introduced
 */
function geoip_detect2_get_info_from_current_ip($locales = null, $options = array()) { ... }
```

```php
/**
 * Get the Reader class of the currently chosen source.
 * (Use this if you want to use other methods than "city" or otherwise customize behavior.)
 * 
 * @param array(string)				List of locale codes to use in name property
 * 									from most preferred to least preferred. (Default: Site language, en)
 * @param array				Property names with options.
 * 		@param string       $source         Change the source for this request only. (Valid values: 'auto', 'manual', 'precision', 'header', 'hostinfo')
 * 		@param float 		$timeout		Total transaction timeout in seconds (Precision+HostIP.info API only) 
 * 		@param int			$connectTimeout Initial connection timeout in seconds (Precision API only)
 * 
 * @since 2.0.0
 * @since 2.5.0 new parameter $options
 * @since 2.7.0 Parameter $options['source'] has been introduced
 */
function geoip_detect2_get_reader($locales = null, $options = array()) { ... }
```

```php
/**
 * Return a human-readable label of the currently chosen source.
 * @param string|object Id of the source or the returned record
 * @return string The label.
 * 
 * @since 2.3.1
 * @since 2.4.0 new parameter $source
 */
function geoip_detect2_get_current_source_description($source = null) { ... }
```


```php
/**
 * Sometimes we can only see an local IP adress (local development environment.)
 * In this case we need to ask an internet server which IP adress our internet connection has.
 * 
 * @param boolean $unfiltered If true, do not check the options for an external adress. (Default: false)
 * @return string The detected IPv4 Adress. If none is found, '0.0.0.0' is returned instead.
 * 
 * @since 2.0.0
 * @since 2.4.3 Reading option 'external_ip' first.
 * @since 2.5.2 New param $unfiltered that can bypass the option.
 */
function geoip_detect2_get_external_ip_adress($unfiltered = false) { ... }
```

This function is used automatically if the API sees an local IP adress (IPv4 or IPv6).

```php
/**
 * Get client IP (even if it is behind a reverse proxy)
 * For security reasons, the reverse proxy usage has to be enabled on the settings page.
 * 
 * @return string Client Ip (IPv4 or IPv6)
 * 
 * @since 2.0.0
 */
function geoip_detect2_get_client_ip() { ... }
```

## Shortcodes

### GeoIP Information

Examples:

`[geoip_detect2 property="country"]` -> Germany<br />
`[geoip_detect2 property="country.isoCode"]` -> de

`[geoip_detect2 property="country" lang="de"]` -> Deutschland<br />
`[geoip_detect2 property="country" lang="fr,de"]` -> Allemagne<br />
`[geoip_detect2 property="country.confidence" default="default value"]` -> default value

`[geoip_detect2 property="country.isoCode" ip="8.8.8.8"]` -> US

```
@param string $property		Property to read. Instead of '->', use '.'
@param string $lang			Language(s) (optional. If not set, current site language is used.)
@param string $default 		Default Value that will be shown if value not set (optional)
@param string $skipCache	if 'true': Do not cache value (optional)
@param string $ip			IPv4 or v6 to look up. (optional. If not set, the current client IP is used.)

@since 2.5.7 New attribute `ip`
```

### Get a human-readable source description
(since 2.5.2)

`[geoip_detect2_get_current_source_description]` -> 

Print a human-readable label of the currently chosen source.

### Get detected client ip
(since 2.5.2)

`[geoip_detect2_get_client_ip]` -> 173.18.0.20

IPv4 or IPv6-Adress of the client. This takes reverse proxies into account, if they are configured on the options page.

### Get the external IP of the server
(since 2.5.2)

`[geoip_detect2_get_external_ip_adress]` -> 173.194.116.196

This will always be the IPv4 address.

### Create a select input with all countries
(since 2.6.0)

Examples:

`[geoip_detect2_countries_select name="mycountry" lang="fr"]`<br>
A list of all country names in French, the visitor's country is preselected.

`[geoip_detect2_countries_select id="id" class="class" name="mycountry" lang="fr"]`<br>
As above, with CSS id "#id" and class ".class"

`[geoip_detect2_countries_select name="mycountry" include_blank="true"]`<br>
Country names are in the current site language. User can also choose '---' for no country at all.

`[geoip_detect2_countries_select name="mycountry" selected="US"]`<br>
"United States" is preselected, there is no visitor IP detection going on here

`[geoip_detect2_countries_select name="mycountry" default="US"]`<br>
Visitor's country is preselected, but in case the country is unknown, use "United States"

```
@param string $name Name of the form element
@param string $id CSS Id of element
@param string $class CSS Class of element
@param string $lang Language(s) (optional. If not set, current site language is used.)
@param string $selected Which country to select by default (2-letter ISO code.) (optional. If not set, the country will be detected by client ip.)
@param string $default 		Default Value that will be used if country cannot be detected (optional)
@param string $include_blank If this value contains 'true', a empty value will be prepended ('---', i.e. no country) (optional)
```


### Create a text input with a geoip value prefilled
(since 2.10.0)

Generating a <input />-field that has a geoip value as default

Property can be: continent, country, city, postal.code or any other property understood by `geoip_detect2_get_info_from_ip`

Examples:

`[geoip_detect2_text_input name="city" property="city" lang="fr" id="id" class="class"]`<br>
A text input that has the detetected city as default (with CSS id "#id" and class ".class")

`[geoip_detect2_text_input name="city" property="city" lang="fr" id="id" class="class" default="Paris"]`<br>
As above, but in case the city is unknown, use "Paris"

```
@param string $property Maxmind property string (e.g. "city" or "postal.code")
@param string $name Name of the form element
@param bool   $required If the field is required or not
@param string $id CSS Id of element
@param string $class CSS Class of element
@param string $lang Language(s) (optional. If not set, current site language is used.)
@param string $default 		Default Value that will be used if country cannot be detected (optional)
@param bool 	 $skip_cache
@param string $ip
@param string $placeholder
```

### Show or hide content depending on the location
(since 2.9.0)

`geoip_detect2_show_if` does exactly the contrary of `geoip_detect2_hide_if` - so use the name that feels more natural to your use case.

- All conditions are combined with AND.
- All conditions can take various possible values (OR) seperated by comma (,)
- All conditions can be given as Iso-Code, full name or GeonamesId
- WARNING: These shortcodes cannot be nested. (You cannot nest shortcodes of the same name in Wordpress.) Instead, split it into several shortcode blocks or combine the conditions in one shortcode.
- WARNING: City names can be ambigous. For example: In the US, there are many cities called "Paris".

Examples:

```
[geoip_detect2_show_if country="US"] TEXT [/geoip_detect2_show_if]
```
TEXT will be shown if the user is in the US.

```
[geoip_detect2_show_if country="US" state="Texas"] TEXT [/geoip_detect2_show_if]
```
TEXT will be shown if the user is in the state of Texas, US. 

```
[geoip_detect2_hide_if lang="en" country="France" not_city="Paris, Lyon"] TEXT [/geoip_detect2_hide_if]
```
TEXT will be hidden if the user is in France, except if he lives in Paris or Lyon. Use the english country/city name for the comparison.

```
[geoip_detect2_show_if property="location.timeZone" property_value="Europe/Berlin"] TEXT [/geoip_detect2_show_if]
```
TEXT will be shown if the user is living in the Timezone Europe/Berlin. `property` can take any property name.

Possible attribute names:  `continent`, `country`, `most_specific_subdivision`/`region`/`state` (those are aliased, choose any), `city`

Exclusive attributes: `not_continent`, `not_country`, `not_most_specific_subdivision`/`not_region`/`not_state` (those are aliased, choose any), `not_city`

Custom attribute name: `property` and `property_value` (or exclusive: `not_property_value`)

The attributes `lang` and `skip_cache` work as in `[geoip_detect2 ...]`

### Where can I use these shortcodes?

It works in a post or page content, but not in a title. If you use it in your theme, use [do_shortcode()](https://codex.wordpress.org/Function_Reference/do_shortcode).

### It doesn't work. Why?

Check the HTML to see error messages that are commented out (`<!-- ... -->`).

## WP ContactForm7 Shortcodes

These shortcodes you can use in forms created with [WP ContactForm7](http://wordpress.org/plugins/contact-form-7/):

### Create a select input with all countries
(since 2.6.0)

Examples:

`[geoip_detect2_countries mycountry id:id class:class lang:fr]`<br>
A list of all country names in French (with CSS id "#id" and class ".class"), the visitor's country is preselected.

`[geoip_detect2_countries mycountry include_blank]`<br>
Country names are in the current site language. User can also choose '---' for no country at all.

`[geoip_detect2_countries mycountry "US"]`<br>
"United States" is preselected, there is no visitor IP detection going on here

`[geoip_detect2_countries mycountry default:US]`<br>
Visitor's country is preselected, but in case the country is unknown, use "United States"


```
@param string $id CSS Id of element
@param string $class CSS Class of element
@param string $lang Language(s) (optional. If not set, current site language is used.)
@param string $default 		Default Value that will be used if country cannot be detected (optional)
@param string $include_blank If this value exists, a empty value will be prepended ('---', i.e. no country) (optional)
```

### Create a text input that is prefilled with a geodetected property
(since 2.10.0)

Property can be: continent, country, city, postal.code or any other property understood by `geoip_detect2_get_info_from_ip`

Examples:

`[geoip_detect2_text_input property:city lang:fr id:id class:class]`<br>
A text input that has the detetected city as default (with CSS id "#id" and class ".class")

`[geoip_detect2_text_input property:city lang:fr id:id class:class default:Paris]`<br>
As above, but in case the city is unknown, use "Paris"




### Insert the geoinfos of the user into the email text
(since 2.6.0)

Just use `[geoip_detect2_user_info]` in the email body. The result will me like this:

```
IP of the user: 88.64.140.3
Country: Germany
State or region: Hesse
City: Eschborn

Data from: GeoLite2 City database
```

If you want to customize the labels or formatting ... use this text in the email body as starting point (since 2.9.1):

```
IP of the user: [geoip_detect2_get_client_ip]
Country: [geoip_detect2_property_country]
State or region: [geoip_detect2_property_region]
City: [geoip_detect2_property_city]

Data from: [geoip_detect2_get_current_source_description]
```

Result: same as above.


## JS API
(in [development](https://github.com/yellowtree/wp-geoip-detect/pull/59), not working yet)
(**BETA**: In order to enable this feature, go to /wp-admin/options.php and update geoip-detect-ajax_beta to `1`. Read on to understand the caveats.)

`/wp-admin/admin-ajax.php?action=geoip_detect2_get_info_from_current_ip&locales=de,en`

The function `geoip_detect2_get_info_from_current_ip($locales = null, $options = array())` can be called via JS and returns the JSON data. This only works if the option "Enable JS API" is checked. 

The locales parameter is optional (default: current site language or english, as above).
The options cannot be changed via AJAX parameters for security reasons, however you can use the wordpress filter `geoip_detect2_ajax_options` for this.

If the cached HTML is geo-independent, yet it should be customized depending on the geo-data, then now you can use this AJAX call to figure out the user's location. You can then use this information to show/hide content, inject the country name into a field, redirect to a different page, etc.

**Caveats:**

* It is not possible to prevent securely that no other website is using this JSON Endpoint. That's why it is discouraged to use it for paid APIs like Maxmind Precision.
* In order to improve this situation a little bit, the AJAX call tests the referer. If the referer domain is not the same domain as the wordpress `site_url()`, then the AJAX call will be rejected. (However, Referers may be forged easily.) If you are using other domains as source, add them to the filter `geoip_detect2_ajax_allowed_domains`.
* Also, this API only works with the detected client ip, not an IP given by param. (But still, client IPs can be forged - it's hard to do but possible.)
* If you need to change the options such as `skipCache`, set them in the filter `geoip_detect2_ajax_options`.

This is how you'd write it in jQuery:
(**BETA WARNING:** This API might change. Watch the changelog.) 

```js
// Example usage

jQuery(document).ready(function($) {
	geoip_detect_ajax_promise('de, en')
	.done(function(data) {
		// Ok case
		$('.site-description').text(geoip_get_property_value(data, 'country.name'));
	}).fail(function(data) {
		// Error case
		console.log('Error: ' + data.error);
	});
});
```

Result:
```

```
