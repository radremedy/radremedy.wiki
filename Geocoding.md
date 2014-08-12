# Geocoding Framework

This provides a summary of how geocoding functionality is used within the application to provide a more location-sensitive (and more robust) searching model for resources. As resources are created in the system, we need to ensure that their addresses are as "normalized" as possible so that they can be easily found using location-based searches. The geocoding functionality described here is intended to perform that normalization.

## External Dependencies

Right now, we're moving forward with [Google Maps API](https://developers.google.com/maps/) integration, with an eye on being able to easily swap this out in the event we later decide to switch to something like [Bing Maps](http://msdn.microsoft.com/en-us/library/ff428643.aspx) or [MapQuest](http://developer.mapquest.com/).

The [JavaScript API provided by Google Maps](https://developers.google.com/maps/documentation/javascript/tutorial) will handle any necessary client-side geolocation functionality.

To handle server-side geocoding, we will be depending on the [geopy](https://github.com/geopy/geopy) library, which abstracts away a lot of the details of actually connecting against the API. A secondary positive is that it supports connecting against multiple different types of geocoders (including the aforementioned geocoding APIs).

## Relevant Configuration Items

As we roll this out to production, we will need to define certain API key information. The Flask configuration will be extended with an additional `MAPS_API_KEY` configuration item, which will define the secret key used to authenticate against the API.

## Client-side Geocoding

Whenever possible, we will rely on the client-side JavaScript API to perform geocoding, as the API restrictions for doing so are somewhat looser. For example, we will use the JavaScript API for:

* Geocoding searching locations (to perform proximity-based searches such "within 50 miles of *x*") to find their latitude and longitude (which is what is actually used by the server)
* Normalizing location information for resources (formatted address, latitude, longitude) as individual resources are created and edited through the website
* Displaying resources on a map

## Server-side Geocoding

### Geocoding Utility

There will be instances in which we will not be able to rely on the client-side JavaScript API. More specifically, this is the case when we are doing a bulk import of data (such as through the scrapers) without any client-side interaction.

The server-side geocoding functionality is encapsulated within a single `Geocoder` class, which is located in the `rad` folder. It is initialized with the appropriate Google Maps API key to use. This class provides a `geocode` method which accepts a resource and does the following:

1. Uses the resource's various fields such as street, city, and postal code to construct an address
2. Queries the external API to geocode that address
3. Updates the full formatted address, latitude, and longitude on the resource based on the geocoding result

Note that it does not commit these changes to the database, as this is intended to be used as part of the normalization process as a precursor to actually saving the resource.

### Resource Changes

To accommodate this system, the main resource record was extended with the following fields:

- *fulladdress* - The full formatted address of the resource ("123 Main Street, Anywhere, State, 10000"). This will be a `UnicodeText` column.
- *latitude* - The latitude of the resource. This is a `Float` column.
- *longitude* - The longitude of the resource. This is a `Float` column.

When we perform other imports into the system from data scrapers, user input, and the like, these three properties will need to be updated through an invocation of the geocoding utility. We can also be a little smarter about this and only invoke the utility when a relevant piece of information (street, city, state, country, or zipcode) changes.

## Future Areas of Development

### Normalizing Address Information

It is likely that a good deal of the resource information we accept will be incomplete in one way or another. With that in mind, we can use the geocoding library to update fields that may be missing initially (such as the zip code). We could also perform normalization to ensure that the state and country names are standardized, for example. Updating pre-existing information might be a little more tricky because we'd have to be smart about knowing when to update a field from the geocoded record when there's already a value there.

### Tracking User Locations

As we flesh out the user profile system, we will most likely want to store some sort of information about the user's address, so that we can provide the most relevant resources that are near their location. Failing that, we can try to use the [HTML5 Location API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/Using_geolocation) to try and get the appropriate location when someone is logged in or does not have an address provided.
