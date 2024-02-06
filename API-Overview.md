# API Overview

This page will define how to call the REST APIs provided in `syncserver.server`.

## Base URL

The base URL for all API endpoints is:

```
http://localhost:$SYNCSERVER_PORT
```

## Authentication

All API requests require authentication. Include the following headers in your request:

- **syncServer-Username**: YOUR-USERNAME
- **syncServer-Token**: YOUR-PASSWORD

Replace `YOUR-USERNAME` and `YOUR-PASSWORD` with a valid username and password.

## Endpoints

### 1. Upload Endpoint

**Description:**

This endpoint is where you upload new files to the server. This can handle more than one file, and will return depending if only one file or more than one file is passed to the server.

**Endpoint:**

```
POST /upload
```

**Parameters:**

- `files`: List of files passed to upload to the server.
 
**Example Request:**

```python
import requests

url = "http://localhost:$SYNCSERVER_PORT/upload"
headers = {
    "syncServer-Username": "YOUR-USERNAME",
    "syncServer-Token": "YOUR-PASSWORD"
}

files = {
    "/remote-path": ("/remote-path", open("path/to/filename.txt", "rb"))
}

response = requests.post(url, headers=headers, files=files)
```

**Error Codes and Meaning:**

- **MISSING_FILES:** No files were provided in the request for upload.
  - **Meaning:** The server did not receive any files, please check if the file data is being properly passed.

- **NO_REMOTE_PATH:** A remote path was not specified for the file.
  - **Meaning:** The remote path was not passed when uploading. The server gets the parameter name as the remote path of the file: `/remote-path=@local-file.txt`.

- **INVALID_CONTENT:** The parameter name is not a proper data type.
  - **Meaning:** The server does not accept any parameter name type other than binary or string.

- **EMPTY_STREAM:** An empty file stream was passed to the server.
  - **Meaning:** The server attempted to read from an empty file stream, so it rejects the file.

- **NO_DIR_EXISTS:** The directory path does not exist.
  - **Meaning:** Within the parameter name, you can put the directory name in the syntax of a Unix path. If the directory path does not exist, then it will not continue writing: `/no-such-dir/remote-path`.

- **FILE_EXISTS:** The file already exists on the server.
  - **Meaning:** The server has detected a file with the same name exists on the server, so it will not write to prevent data being overwritten. The `/modify` endpoint writes to existing files on the server.

**Example Responses:**

- **Non-Batch Successful Upload:**

```json
{
    "batch": false,
    "success": true
}
```

- **Non-Batch Failed Upload:**
```json
{
    "/remote-path": {
        "ecode": "FILE_EXISTS",
        "error": "Target file path already exists. Use /modify to edit a file or check the filename."
    }
}
```

- **Batch Uploads:**
```json
{
    "batch": true,
    "fail": {
        "/remote-path-1": {
            "ecode": "FILE_EXISTS",
            "error": "Target file path already exists. Use /modify to edit a file or check the filename."
        }
    },
    "ok": [
        "/remote-path-2"
    ]
}
```