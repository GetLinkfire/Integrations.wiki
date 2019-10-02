## File format
Our preferred file formats, in order of priority, are:
1. [Parquet](https://parquet.apache.org)
2. JSON
3. CSV

Files in JSON or CSV format should be encoded as UTF-8 and gzipped. The original file extension should be available as part of the compressed file name. 
Example:
`filename.json.gz`

## Reporting time range
Data should be at least be delivered in daily intervals, preferably as close to midnight in UTC as possible. Delivery multiple times per days, e.g. hourly, is preferred.

## Folder schema and file names
Files should be delivered to folders corresponding to the report date. Dates should be formatted as [YYYY-MM-DD](https://en.wikipedia.org/wiki/ISO_8601)
Files names should include report date and timestamp for the data pull.
Example:
``

## Delivery destination
See our docs regarding S3 bucket replication and how to set it up.()

## Data schema
### Principles
1. Explicit is better than implicit
If something can be stated explicitly in the data schema that is much preferred over us arriving at the same result by means of deduction 

### Event attributes and metrics

### Required fields
Session id

### Proposed data schema