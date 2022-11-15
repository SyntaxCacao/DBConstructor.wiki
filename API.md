## Introduction

(TODO)

## API methods

### GET `/api/`

Shows a greeting including the user's first name.

**Permission required:** none

#### Response

* `greeting`: string

#### Example

```json
{
    "greeting": "Hello, Charles!"
}
```

### GET `/api/user/`

Gets information on the user to whom the currently used access token belongs.

**Permission required:** none

#### Response

* `id`: integer
* `firstName`: string
* `lastName`: string
* `isAdmin`: boolean
* `firstLogin`: string (timestamp)
* `lastLogin`: string (timestamp)

#### Example

Response object:

```json
{
    "id": 1,
    "firstName": "Charles",
    "lastName": "Müller",
    "isAdmin": true,
    "firstLogin": "2021-10-30 21:55:27",
    "lastLogin": "2022-08-30 14:41:55"
}
```

### GET `/api/projects/`

Gets list of projects that the user is participating in and that are within the scope of the access token currently in use, ordered by label.

**Permission required:** none

#### Response

List of projects with properties:

* `id`: integer
* `label`: string
* `description`: string or null
* `created`: string (timestamp)

#### Example

Response object:

```json
[
    {
        "id": 1,
        "label": "Bücherschrank",
        "description": "Eine Sammlung von Büchern",
        "created": "2021-10-30 21:55:51"
    },
    {
        "id": 2,
        "label": "Bücherschrank 2",
        "description": "Hallo",
        "created": "2022-03-12 01:52:59"
    }
]
```

### GET `/api/projects/{projectId}/`

Gets details on given project.

**Permission required:** project/read

#### Response

* `id`: integer
* `label`: string
* `description`: string or null
* `notesMarkdown`: string or null
* `notesHTML`: string or null
* `userIsManager`: boolean
* `userJoined`: string (timestamp)
* `created`: string (timestamp)

#### Example

Response object:

```json
{
    "id": 1,
    "label": "Bücherschrank",
    "description": "Eine Sammlung von Büchern",
    "notesMarkdown": "Dies sind wichtige **Hinweise**, die in der rechten Spalte der *Tabellenübersicht* anzeigt werden.",
    "notesHTML": "<p>Dies sind wichtige <strong>Hinweise</strong>, die in der rechten Spalte der <em>Tabellenübersicht</em> anzeigt werden.</p>",
    "userIsManager": true,
    "userJoined": "2021-10-30 21:55:51",
    "created": "2021-10-30 21:55:51"
}
```

### GET `/api/projects/{projectId}/participants/`

Gets list of users participating in given project, ordered by status (managers first), then by last name and then by first name.

**Permission required:** project/read

#### Response

List of users with properties:

* `id`: integer
* `firstName`: string
* `lastName`: string
* `isManager`: boolean
* `joined`: string (timestamp)

#### Example

Response object:

```json
[
    {
        "id": 1,
        "firstName": "Charles",
        "lastName": "Müller",
        "isManager": true,
        "joined": "2021-10-30 21:55:51"
    },
    {
        "id": 2,
        "firstName": "Johannes",
        "lastName": "Jiang",
        "isManager": false,
        "joined": "2022-06-04 13:00:37"
    }
]
```

### GET `/api/projects/{projectId}/tables/`

Gets list of tables in given project.

**Permission required:** project/read

#### Response

List of tables with properties:

* `id`: integer
* `name`: string
* `label`: string
* `records`: integer
* `assignedRecords`: integer – number of records assigned to the current user
* `created`: string (timestamp)

#### Example

Response object:

```json
[
    {
        "id": 1,
        "name": "authors",
        "label": "Autoren",
        "records": 2,
        "assignedRecords": 0,
        "created": "2021-10-30 22:21:27"
    },
    {
        "id": 2,
        "name": "book",
        "label": "Bücher",
        "records": 5,
        "assignedRecords": 0,
        "created": "2021-11-01 17:28:30"
    }
]
```

### GET `/api/projects/{projectId}/tables/{tableId}/`

Gets details on given table.

**Permission required:** project/read

#### Response

* `id`: integer
* `name`: string
* `label`: string
* `instructionsMarkdown`: string or null
* `instructionsHTML`: string or null

#### Example

Response object:

```json
{
    "id": 1,
    "name": "authors",
    "label": "Autoren",
    "instructionsMarkdown": "Eine wichtige **Erläuterung**.",
    "instructionsHTML": "<p>Eine wichtige <strong>Erläuterung</strong>.</p>"
}
```

### GET `/api/projects/{projectId}/tables/{tableId}/columns/`

Gets columns in table.

**Permission required:** project/read

#### Query parameter

* `instructions`: boolean, true if instructions should be included, default false

#### Response object

* `relational`: list of relational column objects with properties:
  * `id`: integer
  * `name`: string
  * `label`: string
  * `targetTable`: object with properties
    * `id`: integer
    * `name`: string
    * `label`: string
  * `hide`: boolean
  * `created`: string (timestamp)
* `textual`: list of textual column objects with properties:
  * `id`: integer
  * `name`: string
  * `label`: string
  * `type`: one of `bool`, `date`, `dec`, `int`, `select`, `text`
  * `rules`: object with validation rules dependent on column type
  * `hide`: boolean
  * `created`: string (timestamp)

#### Example

Response object:

```json
{
    "relational": [
        {
            "id": 16,
            "name": "KEY-Identity_ID",
            "label": "SCHLÜSSEL-Identität_ID",
            "targetTable": {
                "id": 1,
                "name": "KEY-Identity",
                "label": "SCHLÜSSEL-Identität"
            },
            "hide": false,
            "created": "2022-04-06 22:33:57"
        }
    ],
    "textual": [
        {
            "id": 74,
            "name": "type",
            "label": "typ",
            "type": "select",
            "typeLabel": "Auswahl",
            "rules": {
                "options": {
                    "commercial register": "Handelsregister",
                    "legal entity identifier": "legal entity identifier",
                    "permid": "permid",
                    "nsin": "nsin",
                    "isin": "isin",
                    "bvd": "bvd",
                    "crefo": "crefo"
                }
            },
            "hide": false,
            "created": "2022-04-06 22:37:02"
        },
        {
            "id": 75,
            "name": "primary_ID",
            "label": "primär_ID",
            "type": "text",
            "typeLabel": "Text",
            "rules": {
                "maxLength": 30,
                "regEx": "/^([0-9A-Za-z]{1,6}-BW|[0-9A-Za-z]{20}|[0-9A-Za-z]{12}|[0-9]{1,6}[A-Za-z]{0,2})$/",
                "nullable": true
            },
            "hide": false,
            "created": "2022-04-06 22:45:55"
        },

        ...

    ]
}
```

### GET `/api/projects/{projectId}/tables/{tableId}/records/`

Gets list of records in table.

**Permission required:** project/read

#### Query parameters (all optional)

*Filters*

* `assignee`: integer (user ID)
* `createdAfter`: string (`YYYY-MM-DD` format)
* `createdBefore`: string (`YYYY-MM-DD` format)
* `creator`: integer (user ID)
* `deleted`: one of `exclude` (no deleted records, default), `include`, `only` (deleted records only)
* `flagged`: boolean (`true`: only flagged; `false`: records with and without flag, default)
* `updatedBy`: integer (user ID)
* `validity`: `invalid` (only invalid records) or `valid` (only valid records); default is valid and invalid records

*Search*

* `searchColumn`: string: `rel-23` for relational column with ID 23, `txt-24` for textual column with ID 24
* `searchValue`: string (name, not label, for selection fields; for boolean fields `1` as true and `0` as false)

*Pagination*

* `page`: integer (default 1)
* `recordsPerPage`: integer (default 20)

*Order*

* `order`: `lastActivity` (default) or `created`
* `orderDirection`: `asc` (ascending, default) or `desc` (descending)

#### Response

* `count`: integer, total count of records in the table matching the criteria specified with query parameters
* `page`: integer
* `pages`: integer, total number of pages, depending on `recordsPerPage` parameter
* `records`: `list` of record `object`s with properties:
  * `id`: integer
  * `valid`: boolean
  * `flagged`: boolean
  * `deleted`: boolean
  * `lastExportId`: integer or null
  * `assignee`: null or user object with properties:
    * `id`: integer
    * `firstName`: string
    * `lastName`: string
  * `lastEditor`: user object
  * `creator`: user object
  * `relationalValues`: or object with IDs of relational columns as keys and object values with properties (empty list if no relational columns exist in this table):
    * `targetRowId`: integer or null
    * `targetRowExists`: boolean
    * `targetRowValid`: boolean or null
  * `textualValues`: object with IDs of textual columns as keys and object values with properties (empty list if no textual columns exist in this table):
    * `value`: string or null
    * `valid`: boolean
  * `lastActivity`: string (timestamp)
  * `created`: string (timestamp)

#### Example

Response object:

```json
{
    "count": 88,
    "page": 1,
    "pages": 5,
    "records": [
        {
            "id": 6163,
            "valid": true,
            "flagged": false,
            "deleted": false,
            "lastExportId": null,
            "assignee": null,
            "lastEditor": {
                "id": 1,
                "firstName": "Charles",
                "lastName": "Müller"
            },
            "creator": {
                "id": 1,
                "firstName": "Charles",
                "lastName": "Müller"
            },
            "relationalValues": [],
            "textualValues": {
                "1": {
                    "value": "VGZ",
                    "valid": true
                },
                "2": {
                    "value": "Veganz AG",
                    "valid": true
                }
            },
            "lastActivity": "2022-08-15 18:21:04",
            "created": "2022-08-15 18:21:04"
        },

        ...

     ]
}
```

### POST `/api/projects/{projectId}/tables/{tableId}/records/`

Creates one or more records.

An option to abort insertion if values do not comply with validation criteria is yet to be implemented.

**Permission required:** project/write

#### Request payload

* `records` - `list` of record `object`s with properties:
  * `relationalValues` - optional, `list` of `"{relatioanlColumnId}": {referencedRecordId}`
  * `textualValues` - optional, `list` of `"{textualColumnId}": "{value}"`
  * `comment` - optional, `string`
  * `flag` - optional, `boolean`
  * `assignee` - optional, `integer`

#### Response

* `inserted` - `list` of `integer`s representing the IDs of the records created

#### Example

Request payload:

```json
{
  "records": [
    {
      "relationalValues": {
        "13": 25
      },
      "textualValues": {
        "14": "VGZ",
        "15": "Veganz AG"
      },
      "comment": "This record was created through the API.",
      "flag": true,
      "assignee": 4
    },
    {
      "relationalValues": {
        "13": 25
      },
      "textualValues": {
        "14": "DAG",
        "15": "Deutschland AG"
      }
    }
  ]
}
```

Response object:

```json
{
  "inserted": [
    27,
    28
  ]
}
```

### GET `/api/projects/{projectId}/tables/{tableId}/records/{recordId}/`

Gets details on given record.

**Permission required:** project/read

#### Response

Response contains, in addition to all the attributes described for the records list request, the following:

* `attachments` – List of attachment `object`s, as described in the attachments list request
* `history` – List of `object`s reflecting the record's history with properties:
  * `id`: integer – ID of the action
  * `user`: user `object` with properties:
    * `id`: integer
    * `firstName`: string
    * `lastName`: string
  * `action`: string – the type of action, one of `creation`, `change`, `comment`, `flag`, `unflag`, `assignment`, `deletion`, `restoration`, `redirection_origin` (records have been redirected away from this record) and `redirection_dest` (records have been directed to this record)
  * `data`: optional, `object` – further data depending on the type of action, yet awaiting documentation
  * `time`: string (timestamp)

### PATCH `/api/projects/{projectId}/tables/{tableId}/records/{recordId}/`

Changes a given record.

Deletion means in this context, so to say, moving the record to the bin. Records that were deleted this way can be restored. For actual, permanent deletion, have a look at the `DELETE` method.

**Permission required:** project/read for assigning, flagging and commenting, project/write for changing values, deleting and restoring

#### Request payload

Send an object with those properties you want to change, omit the others:

* `relationalValues` - `object` with properties: `"{relatioanlColumnId}": {referencedRecordId}`
* `textualValues` - `object` with properties: `"{textualColumnId}": "{value}"`
* `flag` - `boolean`, `true` to flag, `false` to unflag
* `assignee` - `integer`, ID of user to whom the record is to be assigned, or `null` to remove assignment
* `comment` - `string`
* `deleted` – `boolean`, `true` to delete, `false` to restore

#### Example

Request payload:

```json
{
  "textualValues": {
    "25": "This is a changed value"
  },
  "flag": true,
  "comment": "Someone should check this!"
}
```

### DELETE `/api/projects/{projectId}/tables/{tableId}/records/{recordId}/`

Permanently deletes a given record.

**Permission required:** project/delete

### GET `/api/projects/{projectId}/tables/{tableId}/records/{recordId}/attachments/`

Gets list of files attached to a given record.

Note that when overwriting an existing attachment, the new attachment will inherit the attachment ID of the overwritten attachment.

The attachment file itself is stored on the file system at `{DBC base directory}/tmp/attachments/{projectId}/tables/{tableId}/{recordId}/{attachmentId}`.

**Permission required:** project/read

#### Response

Object with file names as keys and objects as values with properties:
* `id` – `integer`
* `uploader` – user object
* `size` – `integer`, file size in bytes
* `created` – `string` (timestamp), time of upload

#### Example

Response:

```json
{
  "Bibliographie.pdf": {
    "id": 6,
    "uploader": {
      "id": 1,
      "firstName": "Charles",
      "lastName": "Müller"
    },
    "size": 101711,
    "created": "2022-11-13 09:16:58"
  }
}
```

### GET `/api/projects/{projectId}/tables/{tableId}/records/{recordId}/attachments/{fileName}`

Sends a given file for download.

**Permission required:** project/read

### POST `/api/projects/{projectId}/tables/{tableId}/records/{recordId}/attachments/{fileName}`

Uploads a file as file attachment.

**Permission required:** project/upload

#### Request

Send a `multipart` form object with the file as value for a field named `file`. Note that the file name is determined by the URL. Only one file may be sent at a time. For an example in R, see below.

By default, an upload will fail if an attachment with the provided name already exists for this record. To overwrite a possibly existing file, append `?overwrite=true` as a query to the URL. Project managers are permitted to overwrite files uploaded by anyone, mere participants may only overwrite files they uploaded themselves.

### DELETE `/api/projects/{projectId}/tables/{tableId}/records/{recordId}/attachments/{fileName}`

Deletes a given attachment.

Project managers are permitted to delete files uploaded by anyone, mere participants may only delete files they uploaded themselves.

**Permission required:** project/upload

### GET `/api/projects/{projectId}/tables/{tableId}/records/{recordId}/references/`

Gets list of relational cells referencing a given record, ordered by table.

**Permission required:** project/read

#### Response

* `count`: integer – number of referencing cells
* `tables`: object with string IDs of tables as keys and objects as values with properties:
  * `id`: integer
  * `name`: string
  * `label`: string
  * `references`: list of reference objects with properties:
    * `recordId`: integer – ID of the record holding the referencing relational value
    * `recordValid`: boolean
    * `columnId`: integer – ID of the column to which the referencing relational value belongs
    * `columnName`: string
    * `columnLabel`: string

#### Example

Response object:

```json
{
  "count": 5,
  "tables": {
    "13": {
      "id": 13,
      "name": "book",
      "label": "Buch",
      "references": [
        {
          "recordId": 60,
          "recordValid": true,
          "columnId": 12,
          "columnName": "author_id",
          "columnLabel": "Autor"
        },
        {
          "recordId": 56,
          "recordValid": false,
          "columnId": 12,
          "columnName": "author_id",
          "columnLabel": "Autor"
        }
      ]
    }
  }
}
```

## R example

```R
library(assertthat)
library(httr)
library(jsonlite)
library(RCurl)

.dbc_lastRequestTime <- NULL

.dbc_status <- function(response) {
  # To fix reason displayed with status 422
  if (response$status_code == 422) {
    return("422 Unprocessable Entity")
  } else {
    return(paste(response$status_code, http_status(response$status_code)$reason))
  }
}

dbc_init <- function(baseURL, accessToken, cooldown = 0, logging = TRUE) {
  structure(
    list(
      accessToken = accessToken,
      baseURL = trimws(baseURL, "right", "/"),
      cooldown = cooldown,
      logging = logging
    ),
    class = "DBC"
  )
}

# body = FALSE = no body ; body = NULL = empty body
dbc_request <- function(dbc, path = "", method = "GET", query = NULL, body = FALSE, encode = "raw", autoEncode = TRUE, returnRaw = FALSE) {
  # cooldown
  if (dbc$cooldown > 0 && ! is.null(.dbc_lastRequestTime)) {
    elapsed <- difftime(Sys.time(), .dbc_lastRequestTime, units = "secs")

    if (elapsed < dbc$cooldown) {
      Sys.sleep(dbc$cooldown - elapsed)
    }
  }

  # prepare request
  method <- toupper(method)
  path <- trimws(path, "both", "/")

  if (path != "") {
    path = paste(path, "/", sep = "")
  }

  url <- paste(dbc$baseURL, "api", path, sep = "/")
  config <- add_headers("X-Authorization"=dbc$accessToken)

  if (dbc$logging) {
    cat(method, url, fill = TRUE)
  }

  if (autoEncode && ! is.null(body) && ! identical(body, FALSE) && ! is.string(body)) {
    # auto_unbox is supposed to prevent toJSON from putting e.g. strings in an array
    # https://cran.r-project.org/web/packages/jsonlite/jsonlite.pdf
    # alternative would be to drop auto_unbox and use unbox() to surround all values
    # that are no supposed to become arrays
    body <- toJSON(body, auto_unbox = TRUE)
  }

  # REQUEST
  response <- VERB(method, url, config, query = query, body = body, encode = encode)

  # store time of request completion
  .dbc_lastRequestTime <<- Sys.time()

  # check response
  if (dbc$logging) {
    cat(.dbc_status(response), "after", trunc(response$times["total"]*1000), "ms", fill = TRUE)
  }

  if (response$status_code != 200) {
    if (http_type(response) == "application/json") {
      data <- fromJSON(content(response, as = "text", encoding = "UTF-8"))

      if ("message" %in% names(data)) {
        stop(paste("Server responded with ", .dbc_status(response), ": ", data$message, sep = ""))
      }
    }

    stop(paste("Server responded with", .dbc_status(response)))
  }

  # prepare return object
  if (returnRaw) {
    return(response)
  }

  if (http_type(response) == "application/json") {
    data <- fromJSON(content(response, as = "text", encoding = "UTF-8"))
  } else {
    data <- NULL
  }

  return(structure(
    list(
      data = data,
      duration = response$times["total"],
      httr = response,
      userId = response$headers$`x-user-id`,
      version = response$headers$`x-dbc-version`
    ),
    class = "DBCResponse"
  ))
}

dbc_attachments_upload <- function(dbc, projectId, tableId, recordId, path, fileName = NULL, overwrite = FALSE) {
  if (is.null(fileName)) {
    fileName <- basename(path)
  }
  
  fileName <- curlEscape(fileName)
  
  return(dbc_request(dbc,
                     paste("projects", projectId, "tables", tableId, "records", recordId, "attachments", fileName, sep = "/"),
                     "POST",
                     query = switch(overwrite, list("overwrite" = "true"), NULL),
                     body = list("file" = upload_file(path)),
                     encode = "multipart",
                     autoEncode = FALSE))
}
```

Example for file upload, attachment to record #61 in table #12 in project #5:

```R
dbc <- dbc_init("https://...", "...")
dbc_attachments_upload(dbc, "5", "12", "61", "C:/Users/Charles/Desktop/Bibliographie.pdf", overwrite = TRUE)
```

The file will be uploaded as `Bibliographie.pdf`, a different name could be specified using the `fileName` parameter.