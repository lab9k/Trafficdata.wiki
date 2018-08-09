# Web Download - download data as a .CSV file
[Project](https://github.com/lab9k/Trafficdata/tree/master/WebDownload)

A simple Asp.net core 2.0 application to download as CSV directly from cosmos db.

## Configuration File
Add the following configuration information to the **appsettings.json** file.
The connection object should point to the collection containing the generic traveltime segments.
```json
Connection": {
    "Url": "MyCosmosDbEndpoint",
    "Key": "MyCosmosDbKey",
    "Database": "MyCosmosDbDatabase",
    "Collection": "MyCosmosDbCollection"
  }
```