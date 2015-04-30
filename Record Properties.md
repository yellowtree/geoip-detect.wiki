Additional to the  [Maxmind properties](http://dev.maxmind.com/geoip/geoip2/web-services/), this wordpress plugin adds some properties:


<br />
```php
$record->isEmpty
```

(since 2.0.0)
TRUE if the record does not contain any data. This can happen because not every IP has related information.


<br />
```php
$record->extra->cached
```
(since 2.4.0)
0 if not cached.
A unix timestamp if cached (contains the time when it was cached)


<br />
```php
$record->extra->source
```
(since 2.4.0)
Source that this record is coming from.


<br />
```php
$record->extra->error
```
(since 2.4.0)

Error message of this lookup, if any. In error case $record->isEmpty is TRUE.

