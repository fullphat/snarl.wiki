> ![Warning](http://fullphat.net/docs/icons/warning.png) _**This is provisional documentation.**_
> _Applications should not attempt to implement any features listed in this document, other than for development or testing purposes.  Not only will it burn your eyebrows off if it goes wrong, the stain will be difficult - if not impossible - to remove, and you might lose your fingerprints (or, indeed, your fingers)..._

That being said...

## Welcome to the Oxide API!

### So, why the Oxide API?

Currently Snarl uses what is known as the "Hydride" or "V42" API (the latter is because this API was introduced in Snarl V42, or R2.4 as it is better known).  The Hydride API accepts requests in a format very similar to a traditional HTTP `GET` request:

```
notify?title=A Notification&text=Hello, world!
```

The Hydride API has served Snarl well since it was introduced, and it continues to do so.  However, there are some limitations which are difficult to overcome:

* **Character escaping:** also the bane of the URL world, certain characters are used to separate individual components from each other within the request (specifically `&` and `=`).  If applications want to include these characters in the request content, they must be somehow encoded or escaped;

* **Limited type handling:** Hydride requests have no way of identifying the type of a particular variable, assuming everything is effectively a `string` type;

* **No object handling:** Similar to the above, Hydride requests cannot include nested objects, hence including elements which require several components (for example, events and actions) make the request overly complicated;

* **Indeterminate `null` handling:** Hydride requests can omit certain elements to indicate these should be ignored, however the interpretation of this by Snarl can be indeterminate at times;

### Proposed Specification

Oxide introduces the following benefits:






