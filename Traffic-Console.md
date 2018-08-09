# Traffic Console 

## Configuration file

The configuration file consists of a json array defining a list of jobs to process. The jobs are processed in order and can be chained together to create bigger tasks.

### Task models
**Import data from blob storage (Be-Mobile/CSV)**
```json
{
    "Type": "Import",
    "Source": "Be-Mobile",
    "Blob": {
      "AccountName": "MyStorageAccountName",
      "Key": "MyStorageAccountKey",
      "Container": "MyStorageAccountContainer",
      "Collection": "mbdvoiot-cdb-blobimports",
      "Path" :
      [ "PathToFolderContainingCSVFiles",
        "PathToFolderContainingCSVFiles",
        ".."
      ]
    },
    "Output": {
      "URL": "MyCosmosDBEndpoint",
      "Key": "MyCosmosDbWriteKey",
      "Database": "MyCosmosDBSQLAPIDatabase",
      "Collection": "MyCosmosDBCollection"
    }
  }
```

**Process raw imported Be-Mobile Data to a generic document**
```json
{
    "Type": "Transform",
    "Source": "Be-Mobile",
    "Input": {
      "URL": "MyCosmosDBEndpoint",
      "Key": "MyCosmosDbWriteKey",
      "Database": "MyCosmosDBSQLAPIDatabase",
      "Collection": "MyCosmosDBCollection",
      "StaticCollection": "MyCosmosDBCollectionContainingStaticData"
    },
    "Output": {
      "URL": "MyCosmosDBEndpoint",
      "Key": "MyCosmosDbWriteKey",
      "Database": "MyCosmosDBSQLAPIDatabase",
      "Collection": "MyCosmosDBCollection"
    },
    "Segments": [
      "B_OW",
      "B_WO"
    ]
  }
```

** Example: Import and process data from segment B_OW and B_WO for Januari 2018**
```json
[{
		"Type": "Import",
		"Source": "Be-Mobile",
		"Blob": {
			"AccountName": "MyStorageAccountName",
			"Key": "MyStorageAccountKey",
			"Container": "MyStorageAccountContainer",
			"Collection": "mbdvoiot-cdb-blobimports",
			"Path": ["BeMobile/2018_01/Reistijden/B_OW",
				"BeMobile/2018_01/Reistijden/B_WO"
			]
		},
		"Output": {
			"URL": "MyCosmosDBEndpoint",
			"Key": "MyCosmosDbWriteKey",
			"Database": "MyCosmosDBSQLAPIDatabase",
			"Collection": "MyCosmosDBCollection"
		}
	},
	{
		"Type": "Transform",
		"Source": "Be-Mobile",
		"Input": {
			"URL": "MyCosmosDBEndpoint",
			"Key": "MyCosmosDbWriteKey",
			"Database": "MyCosmosDBSQLAPIDatabase",
			"Collection": "MyCosmosDBCollection",
			"StaticCollection": "MyCosmosDBCollectionContainingStaticData"
		},
		"Output": {
			"URL": "MyCosmosDBEndpoint",
			"Key": "MyCosmosDbWriteKey",
			"Database": "MyCosmosDBSQLAPIDatabase",
			"Collection": "MyCosmosDBCollection"
		},
		"Segments": [
			"B_OW",
			"B_WO"
		]
	}
]

```
