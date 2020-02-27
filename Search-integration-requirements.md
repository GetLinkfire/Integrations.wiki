## All

**Internal Id:** Internal ID used for de-duplication and generating urls if possible

**Web url:** Required, If we can't compose the url from the Internal ID

**Mobile url:** mobile url only required if different from the Web url. meaning, if they have an app that requires a specific schema.


**Artist page:** 
If the external service has an artist page, the following data is necessary for each artist. The artist name should be searchable:

| --- | --- | --- | --- | 
| Version | Required | 1.0 | Version of the data schema used |
| Timestamp | Required |  | Date and time in UTC where the event happened. Date and time should be in the ISO 8601 standard |

|Mandatory|Optional|highly recommended|
* Artist name
* International Artist name _(if possible)_
* Web Url _(only if not composed by common structure and id)_
* Internal Id **(Optional)**
* Mobile url _(if app available and can’t be composed by id)_
* Artwork url (if possible min. 320x320)
* Genre: Yes, as an array of string values


**Album page:**
If the external service has the option to link to albums, the following data should be provided for each album. Combination of album and artist name should be searchable:

* Internal Id
* Artist name
* Album name
* Upc code (optional but highly preferred). We support a 12 DigitUPC-A code
* Number of tracks (optional)
* Length of album (total number of seconds for all tracks) (optional)
* Samples (optional): Sample Track URl
* Artwork url (if possible min. 320x320)
* Web url
* Mobile url (if possible)
* Release country
* Release date
* Genre
* List of available countries (if geographically limited) 2 digit iso code


**Track page**
If the external service has the option of linking directly to tracks the following data should be provided for each track. Combination of artist name and track name should be searchable:

* Internal Id
* Artist name
* Album name (optional but **highly** preferred)
* Track name
* ISRC code (optional but **highly** preferred)
* UPC code (optional but **highly** preferred)
* Tracklength (optional)
* Sample url (optional)
* Artwork url (if possible min. 320x320)
* Web url
* Mobile url (if possible)
* List of available countries (if geographically limited) 2 digit iso code
* Genre


**Playlist page** 
If the external service has the option of linking directly to playlists the following data should be provided for each playlist. Combination of playlist name, artist name and track name should be searchable:

* Internal Id
* Playlist name
* Playlist Source: Source URL
* Number of tracks
* Tracklist: List of Artist & Track names
* Creator
* Creation Date
* Artwork: Same as artwork for Albums/Tracks

If the data is made available by API, there should be a filtering option to at least filter albums by artist and album name, and tracks by track name and artist name. 

To lookupartists there should be an option to filter by artist name. If possible it would be useful to be able to limit results by isrc or upc codes as well.

Finally,Linkfire needs a way to look up links from an original url. This can be done by either providinga service that can translate a url to a result or if it is possible to resolve the id of the item from the url schema Linkfire can extract the id and lookup based on that.

**Spotify Example**
E.g. https://open.spotify.com/track/7wqSzGeodspE3V6RBD5W8Lfrom Spotify’s url we can resolve that the item is a track and the id of the track is 7wqSzGeodspE3V6RBD5W8L. Linkfire will then through the Spotify api lookup the track based on that id.

If a data dump is used, the file should be regenerated at least every 24 hours. Linkfire will then download the file and search it locally.