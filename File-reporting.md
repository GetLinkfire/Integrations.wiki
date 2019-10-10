# Linkfire event attribution through file reporting 

## Attribution identification
When entering an attribution partnership with Linkfire, we'll add an extra URL parameter when referring traffic to you. This parameter contains a session id which enables us to attribute the events back to the link and session where the referral happened.

The session id is cookie based and unique for every link and channel. It has a lifetime of 10 minutes 

Example of a Linkfire session id as a URL parameter: `https://exampledsp.com/rolling-stones-official/blue-lonesome/?lf=4b9ab0c6-a10e-4e79-aeea-bcc44dc7a058`

The default session id parameter can be altered if it conflicts with existing parameters.

## File
### File format
Our preferred file formats, in order of priority, are:
1. Parquet ([external documentation](https://parquet.apache.org))
2. JSON
3. CSV

### Encoding and compression
Files in JSON or CSV format should be encoded as UTF-8 and gzipped. The original file extension should be available as part of the compressed file name. 
Example:
`filename.json.gz`

### Reporting time range
Data should at least be delivered in daily intervals, preferably as close to midnight in UTC as possible. Delivery multiple times per days, e.g. hourly, is preferred.

### Folder schema and file names
Files should be delivered to folders corresponding to the report date. Files names should include report date and timestamp for the data pull. Date and time should use the [ISO 8601 standard](https://en.wikipedia.org/wiki/ISO_8601). Example:

`2020-01-01/2020-01-01_2020-01-02T071107Z.parquet`

### Delivery destination
[See our docs regarding S3 bucket replication and how to set it up](../wiki/S3-cross-account-bucket-replication)

## Data
### Principles
1. Explicit is better than implicit – If something can be stated explicitly in the data that is much preferred over us arriving at the same result by means of deduction_ 
2. Use dedicated fields rather than multi-purpose
3. One row of data should represent one event and not one session with several events

### Events and parameters of interest
These are some of the events and parameters that Linkfire and its clients would like to track as result of Linkfire directing traffic. We’re only interested in the data that Linkfire refers.

| Content types | Attributes | Events |
| --- |--- | --- | 
| Track | ProductId | Play, QualifiedPlay (30s), PlayDuration (percentage), Favorite, Share, Add to playlist, Save to library, Purchase |
| Album | ProductId | Favorite, Share, Save to library, Purchase |
| Playlist | ProductId | Favorite, Share |
| Artist page | ArtistId | Follow, Share |
| Movie _or_ video  | ProductId  | Play, QualifiedPlay (30s), PlayDuration (percentage), Favorite, Share, Add to playlist, Save to library, Purchase  | 
| Ticket | ProductId  | Purchase, RSVP |
| Merchandise  | ProductId  | Purchase  |

### Data schema
| Field | Required? | Expected values | Description |
| --- | --- | --- | --- | 
| Version | Required |  | Version of the data schema used |
| Timestamp | Required |  | Date and time in UTC where the event happened. Date and time should be in the ISO 8601 standard |
| VisitorToken | Required |  | [Linkfire session identifier](#attribution-identification) |
| Event | Required | Play, QualifiedPlay, PlayDuration, Purchase, Favorite, Share, AddToPlaylist, SaveToLibrary, Subscribe |  |
| ProductId |  |  |  |
| ArtistId |  |  |  |
| UserId |  |  |  |
| ContentCategory | Required  | Music, Movie, Ticket, Merchandise |  |
| ContentType | Required | Track, Album, Playlist, Artist page, Video, Movie, Ticket, Type of merchandise, Membership |  |
| ContentTotalDuration |  |  | Total duration of the played content in seconds |
| PlayDurationPercentage |  |  | Percentage of the track played before being stopped or skipped |
| PlayDurationTime |  |  |  |
| PlayDurationUnit |  | Seconds |  |
| PurchaseValue |  |  |  |
| PurchaseValueCurrency |  |  |  |
| CommissionValue |  |  |  |
| CommissionValueCurrency |  |  |  |
| UserSubscription |  |  | Whether the user was a trial, free, premium user |
| UDID |  |  | Device Id |

**Data schemas in code**
* Parquet
* JSON
* CSV row

## Metadata lookup
In order to process the id's in a data file, we need access to do look-ups of the id's and retrieve the relevant metadata. Please see the page regarding search automation for documentation about exchanging product metadata with Linkfire.