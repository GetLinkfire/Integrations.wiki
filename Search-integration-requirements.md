# General Requirements

For each entity type (Artist, Album, Track, Playlist, etc.) the following data must be provided to make it supported by the search functionality in Linkfire:

* `Internal ID` - Unique identifier for the entity so it's possible to distinguish between different entities.
* `Name` - The name of the entity. It could be an artist name, track title, album title, etc.
* `Countries` - List of available countries where the entity is available. It should be a list of 2-digit ISO codes. It can be a part of API response (feed item) for each entity, or it can be a static list for the whole service.
* `Destination URL` - The URL that the user should be redirected to when clicking on the entity. Instead of the URL it can be a guide how to compose the URL using the available entity metadata (e.g. Internal ID, name slug, and so on).

> [!NOTE]
> It's expected that integrations could provide the list of URLs for each territory where entity is available. In that case, the list of countries is picked from the URL list.

Next fields are not mandatory but highly recommended to provide as they increase the quality of search results and user experience:

* `Aliases` - Entity additional names such as nicknames, translations, transcriptions, most popular typo errors, etc. Aliases help to find the entity by different names.
* `Additional IDs` - List of additional identifiers known for the entity. It includes but not limited to ISRC, UPC, EAN, etc. Additional IDs help to find the entity by different identifiers.
* `Artwork` - URL to the entity's artwork. If possible, the image should be at least 320x320 pixels. Linkfire supports multiple artworks per entity in different dimensions and can use them for different purposes.

In addition to the above fields, Linkfire needs to have information how to map the destination URL to the entity. In most cases, it's possible to parse the destination URL and extract the entity ID from it. But in some cases, it's required to provide a guide on how to treat the URL to find the entity.

## API Capabilities considerations

### Authentication

While Linkfire supports different authentication methods, the preferred way is to use OAuth2 authentication with refresh tokens. It allows Linkfire to authenticate once and reuse token across multiple services without the need to re-authenticate each time and therefore reduce the number of requests to the integration authentication endpoint.

### Rate Limiting

Linkfire respects rate limits and can adjust the number of requests to the integration API based on the rate limit provided by the integration. It's recommended to provide the rate limit information in the API documentation or in the response headers.

### Caching

Linkfire supports caching of the API responses to reduce the number of requests to the integration API. It's recommended to provide caching information in the API documentation or in the response headers.

### Search Capabilities

Linkfire supports following search capabilities:

* Text search - Linkfire tries to find the entity by the text query generated from available entity metadtata. For example, for music releases, Linkfire can use artist names, release title with or without edition, release type, and so on.
* ID search - Linkfire can query entities by IDs if it's supported by integration. Thus it's possible to query multiple entities by a single request. This type of search includes the following:
  * Search by UPC - Linkfire can query the release by UPC.
  * Search by ISRC - Linkfire can query the track by ISRC.
  * Search by entity ID - Linkfire can query the entity by the internal ID provided by the integration.
* URL Lookup - as mentioned above, Linkfire can parse the destination URL and extract the entity ID from it. But in some cases, the integration can provide a way to find the entity by the destination URL.

## Feeds Capabilities considerations

### Data Feed Format

Linkfire supports different data feed formats such as JSON, XML, CSV, and others. The preferred format is any machine-friendly format such as JSON or XML. The feed should include all the required fields for each entity type as described above.

### Data Feed Update Frequency

There are no strict requirements for the data feed update frequency as it's impossible to cover all cases for all catalogues. But it's recommended to update the feed at least once a month to provide the most up-to-date information to Linkfire.

#### Incremental Updates

Linkfire supports incremental updates from the data feed integration. The incremental update should include only changes for the period since the last full or incremental update

> [!IMPORTANT]
> Linkfire supports only additions or edits for existing entities. Deletions can be handled only by the full update.

### Data Feed Organization

While it's up to the integration how to organize the data feed, it's recommended to provide the feed in a structured way to make it easier to parse and process. One way of doing this could be the following:

```text
|-- <YYYY-MM-DD>
|   |-- <entity_type>.<full|incremental>.<json|xml|csv|...>
|-- ...
```

For example:

```text
|-- 2021-01-01
|   |-- artist.full.json
|   |-- release.full.json
|-- 2021-01-02
|   |-- track.incremental.json
|-- 2021-02-01
|   |-- artist.full.json
|   |-- release.full.json
|   |-- track.full.json
|-- ...
```

> [!TIP]
> If there are many files for the same entity type, integration can put them into folder by the entity type and organize internally as needed.

### Data Feed Delivery

Linkfire supports different data feed delivery methods. The preferred way is to use the following:

* Cross Account S3 bucket replication to Linkfire S3 Ingress
  * HOWTO: [Cross Account S3 bucket replication to Linkfire S3 Ingress](https://github.com/GetLinkfire/Linkfire_Cross-Account-Replication/blob/master/ingress.md)
* 3rd party PUSH through script/AWS API to Linkfire S3 Ingress
* 3rd Party SFTP to Linkfire
* Linkfire PULLs from 3rd Party to S3

## Music Metadata Requirements

The following sections specifies the additional fields supported by Linkfire for each entity type in the music industry. It's possible that integration supports only some entity types and not everything.

### Artist

> [!IMPORTANT]
> By default, the artist countries defined by the service countries availability, or direct artist country availability. Artist countries not calculated by the combination of countries from all their albums and tracks.

* `Discography` - List of artist albums and tracks names. Preferably for releases it should include UPCs, and for tracks ISRCs. Discography helps to provide more consistent search results across integrations for artists with the same name.
* `Genres` - List of genres that the artist is associated with. Preferably as an array of string values. But it can be a single comma-separated string, or a list of genre IDs from DSP database. In general, genres help better attribute created links.
* `Labels` - List of music labels that the artist is associated with. Labels help to provide more consistent search results across integrations for artists with the same name.
* `Popularity` - Popularity indication for the artist. It can be represented as a number of followers, monthly listeners, or any other popularity metric. Popularity helps to sort search results by relevance and can be a tiebreaker for artists with the same name.

### Release

In the context of the music industry, a release can be an album, single, EP, or any other music release. The following fields are recommended for each release:

* `Artists` - List of artists that are associated with the release. Preferably should include artist name and its id for the DSP, it makes possible to find more relevant results using text search.
* `Duration` - The total length of the release in seconds or any other well-known format.
* `Genres` - List of genres that the release is associated with. Preferably as an array of string values. But it can be a single comma-separated string, or a list of genre IDs from DSP database. In general, genres help better attribute created links.
* Release Date - for music releases the Release Date can be one of the following or both:
  * `Original Release Date` - The date when the release was published first, not necessarily the date when it was added to the service.
  * `Street Date` - The date when the release is available for purchase or streaming. It can be the same as the original release date.
* `Labels` - List of music labels that the release is associated with.
* Name - For music releases the Name can include not only release title, but also edition, version, or any other additional information which is not useful for search but can be used for display purposes. Thus release name can be separated into the following fields:
  * `Name` - The release title with all suffixes as-is.
  * `CleanName` - The release title without any additional information. Which is much more useful in search.
  * `EditionName` - The edition, version, or any other additional information which is not useful for search but can be used for display purposes.
* `Sample` - Sample URL for the release. It can be a preview of the release, a snippet of the track, or any other sample that helps to promote the release.
* `Type` - The type of the release. It can be an album, single, EP, or any other type of release. Type helps to provide more consistent search results across integrations for releases with the same name.
* `UPC` - One of the most popular and globally available identifiers for music releases. UPC helps to find the release by its identifier even if it has different names across integrations.

> [!IMPORTANT]
> In general `UPC` doesn't guarantee that it's the same across integrations as it can be different for the same release in different territories. Therefore Linkfire can use it as a hint to find the release but not as a unique identifier.

### Track

The fields for the track are similar to the release fields but are more focused on the track itself. If the field is not available for tracks, it can be taken from the release data.

* `Artists` - List of artists that are associated with the track. Preferably should include artist name and its id for the DSP, it makes possible to find more relevant results using text search. It's expected that the list of artists can be different from the list of artists for the release.
* `Duration` - The length of the track in seconds or any other well-known format.
* Name - For music tracks the Name can include not only track title, but also edition, version, or any other additional information which is not useful for search but can be used for display purposes. Thus track name can be separated into the following fields:
  * `Name` - The track title with all suffixes as-is.
  * `CleanName` - The track title without any additional information. Which is much more useful in search.
  * `EditionName` - The edition, version, or any other additional information which is not useful for search but can be used for display purposes.
* `Release` - The release that the track is associated with. Preferably should include release title and its id for the DSP, it makes possible to find more relevant results using text search.
* `Sample` - Sample URL for the track. Usually it's a 30-second preview of the track.
* `ISRC` - One of the most popular and globally available identifiers for music tracks. ISRC helps to find the track by its identifier even if it has different names across integrations.

> [!IMPORTANT]
> Unlike `UPC` for releases, `ISRC` is unique for the track and treated as a unique identifier for the track.

## Podcast Metadata Requirements

TBD