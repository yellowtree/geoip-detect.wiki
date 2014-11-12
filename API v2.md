The v2 version of Maxmind is out with a more detailed, but incompatible return record. How should we make it available?

a) A new major version which breaks backwards compatibility.<br>
**Pro:** 
* Easy, Best for new installations<br />

**Con:**
* All current users have to adapt their code

b) An output format that is 95% compatible to the old version.<br>
Cons:
* Difficult to do, as the property "city" is string in v1 and object in v2. We could implement an proxy object with a __toString()-Method (PHP 5.3 is required anyway)
* New developers don't know which properties are deprecated (Could also be solved via proxy object and _doing_it_wrong())

Pro:
* Current code continues to work (except exotic checks, such as "instanceof" etc)

c) New method names for v2 (api_v2.php -> geoip_detect2_get_info_from_ip) and a wrapper for v1.<br>
Pro: 
* Easy, Current code continues to work, @deprecated-Annotation possible<br>

Con:
* A little more effort than a)
* "Unnatural method names" or use a different plugin prefix

---

I guess I'm favoring c). What are your comments?