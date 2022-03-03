## All

**Internal Id:** Internal ID used for de-duplication and generating urls if possible

**Web url:** Required, If we can't compose the url from the Internal ID

**Mobile url:** mobile url only required if different from the Web url. meaning, if they have an app that requires a specific schema.



**Artist page:** 
If the external service has an artist page, the following data is necessary for each artist. The artist name should be searchable:

|     | Mandatory   | Highly recommended   | Optional   | If possible   |
| :------        | :---------: | :------------------: | :--------: | :-----------: |
| Artist name | x |  |  |  |  |
| Internal Id | x |  |  |  |  |
| Web Url _(only if not composed by common structure and id)_ | x |  |  |  |  |
| Mobile url _(if app available and can’t be composed by id)_ | x |  |  |  |  |
| Genre as an array of string values |  | x |  |  |  |
| Artist Popularity indication |  | x |  |  |  |
| Artist image url |  | x |  |  |  |
| International Artist name |  |  |  | x |


**Album page:**
If the external service has the option to link to albums, the following data should be provided for each album. Combination of album and artist name should be searchable:

|     | Mandatory   | Highly recommended   | Optional   | If possible   |
| :------        | :---------: | :------------------: | :--------: | :-----------: |
| Album name | x |  |  |  |  
| Internal Id | x |  |  |  |  |
| Artist name | x |  |  |  |
| Web url | x |  |  |  |
| Label | x |  |  |  |
| Release date | x |  |  |  |
| List of available countries (if geographically limited) 2 digit iso code | x |  |  |  |
| Search top albums per artist id |  | x |  |  |
| Release country |  | x |  |  |
| Genre as an array of string values |  | x |  |  |
| Upc code. _(We support a 12 Digit UPC-A code)_ |  | x |  |  |
| Album Popularity indication |  |  | x |  |
| Number of tracks |  |  | x |  |
| Length of album (total number of seconds for all tracks) |  |  | x |  |
| Samples (optional): Sample Track URl |  |  | x |  |
| Artwork url (if possible min. 320x320) |  |  | x |  |
| Mobile url |  |  |  | x |



**Track page**
If the external service has the option of linking directly to tracks the following data should be provided for each track. Combination of artist name and track name should be searchable:

|     | Mandatory   | Highly recommended   | Optional   | If possible   |
| :------        | :---------: | :------------------: | :--------: | :-----------: |
| Track name | x |  |  |  |  
| Internal Id | x |  |  |  |
| Artist name | x |  |  |  |
| Label | x |  |  |  |
| Web url | x |  |  |  |
| List of available countries (if geographically limited) 2 digit iso code | x |  |  |  |
| Search top tracks per artist id |  | x |  |  |
| Album name |  | x |  |  |
| ISRC code |  | x |  |  |
| UPC code |  | x |  |  |
| Genre as an array of string values |  | x |  |  |
| Track Popularity indication |  |  | x |  |
| Tracklength |  |  | x |  |
| Sample url |  |  | x |  |
| Artwork url (if possible min. 320x320) |  |  | x |  |
| Mobile url |  |  |  | x |



**Playlist page** 
If the external service has the option of linking directly to playlists the following data should be provided for each playlist. Combination of playlist name, artist name and track name should be searchable:

|     | Mandatory   | Highly recommended   | Optional   | If possible   |
| :------        | :---------: | :------------------: | :--------: | :-----------: |
| Playlist name | x |  |  |  |  
| Internal Id | x |  |  |  |
| Playlist Source: Source URL | x |  |  |  |
| Number of tracks | x |  |  |  |
| Tracklist: List of Artist & Track names | x |  |  |  |
| Creator | x |  |  |  |
| Artwork: Same as artwork for Albums/Tracks | x | |  |  |
| Creation Date |  | x |  |  | 

**Page is getting updated**


**Recommended endpoint structure**
>The following are Linkfire recommendations to g

| Description | Sample  | Mandatory   | Highly recommended   | Optional   | Mandatory Params   | Highly recommended Params    |
| :-----------------     | :----------------------     | :---------: | :------------------: | :--------: |:--------: |:--------: |
| **SearchTrack** |  |  |  |  |  |  |
| By TrackTitle/AlbumTitle/ArtistName | {baseUrl}/search/tracks?track={trackTitle}&album={albumTitle?}&artist={artistName?} | x |  |  |
| By Id | {baseUrl}/search/tracks?isrc={isrc} |  | x |  |  |  |
| By ISRC | {baseUrl}/search/tracks?isrc={isrc} |  | x |  |  |  |
| By Ids | {baseUrl}/search/tracks?ids={ids} |  | x |  |  |  |
| By ISRCs | {baseUrl}/search/tracks?isrc={isrcs} |  |  | x |  |  |
| By AlbumTitle/ArtistName | {baseUrl}/search/tracks?album={albumTitle}&artist={artistName?} |  |  | x |  |  |
| By ArtistName | {baseUrl}/search/tracks?artist={artistName} |  |  | x |  |  |
| By AlbumId | {baseUrl}/search/tracks?albumId={albumId} |  |  | x |  |  |
| By ArtistId | {baseUrl}/search/tracks?artistId={artistId} |  |  | x |  |  |
| |  |  |  |  |  |  |
| |  |  |  |  |  |  |
| **SearchAlbum** |  |  |  |  |  |  |
|* By AlbumTitle/ArtistName | {baseUrl}/search/albums?album={albumTitle}&artist={artistName?} | x |  |  |  |  |  |
|* By TrackTitle/AlbumTitle/ArtistName |  | x |  |  |  |  |

If the data is made available by API, there should be a filtering option to at least filter albums by artist and album name, and tracks by track name and artist name. 

To lookup artists there should be an option to filter by artist name. It's highly recommended to be able to limit results by isrc or upc codes and have the catalog available in english as well.

Finally, Linkfire needs a way to look up links from an original url. This can be done by either providing a service that can translate a url to a result or if it is possible to resolve the id of the item from the url schema Linkfire can extract the id and lookup based on that.

**Spotify Example**
E.g. https://open.spotify.com/track/7wqSzGeodspE3V6RBD5W8Lfrom Spotify’s url we can resolve that the item is a track and the id of the track is 7wqSzGeodspE3V6RBD5W8L. Linkfire will then through the Spotify api lookup the track based on that id.

If a data dump is used, the file should be regenerated at least every 24 hours. Linkfire will then download the file and search it locally.