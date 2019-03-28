(in [development](https://github.com/yellowtree/wp-geoip-detect/pull/59), not working yet)

(**BETA**: In order to enable this feature, go to /wp-admin/options.php and update `geoip-detect-ajax_beta` to `1`. Read on to understand the caveats.)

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
