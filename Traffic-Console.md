# Traffic Console 
[Project](https://github.com/lab9k/Trafficdata/tree/master/TrafficConsole)

Import and transformation tasks can be executed using task definitions in a configuration file.

## Execution when build
_dotnet TrafficConsole.dll [configFile]_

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

**Example: Import and process data from segment B_OW and B_WO for Januari 2018**
```json
[{
		"Type": "Import",
		"Source": "Be-Mobile",
		"Blob": {
			"AccountName": "MyStorageAccountName",
			"Key": "MyStorageAccountKey",
			"Container": "MyStorageAccountContainer",
			"Path": ["BeMobile/2018_01/Reistijden/B_OW",
				"BeMobile/2018_01/Reistijden/B_WO"
			]
		},
		"Output": {
			"URL": "MyCosmosDBEndpoint",
			"Key": "MyCosmosDbWriteKey",
			"Database": "Database1",
			"Collection": "Collection1"
		}
	},
	{
		"Type": "Transform",
		"Source": "Be-Mobile",
		"Input": {
			"URL": "MyCosmosDBEndpoint",
			"Key": "MyCosmosDbWriteKey",
			"Database": "MyCosmosDBSQLAPIDatabase",
			"Collection": "Database1",
			"StaticCollection": "Collection1"
		},
		"Output": {
			"URL": "MyCosmosDBEndpoint",
			"Key": "MyCosmosDbWriteKey",
			"Database": "MyCosmosDBSQLAPIDatabase",
			"Collection": "MyCosmosDBOutputCollection"
		},
		"Segments": [
			"B_OW",
			"B_WO"
		]
	}
]

```

Note: Processing static Be-Mobile data broke when Google changed its API model. The processed static data for Be-Mobile can be found [here](https://raw.githubusercontent.com/lab9k/Trafficdata/master/BEM_STAT_Processed.json) and should be imported in a CosmosDb collection.