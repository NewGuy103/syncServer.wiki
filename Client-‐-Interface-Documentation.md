# Interface Documentation

## Overview

This interface uses `requests` to send a POST request to the `syncserver.server` at the designated URL.

---
class FileInterface(server_url, username, password) [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/client/interface.py#L8)
---

Provides an interface for interacting with the files in the server with the REST API.

```python
from syncserver.client import FileInterface
file_client = FileInterface(server_url="http://localhost:5000", username="user", password="pass")
```

**Parameters:**

- **server_url** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The URL to the server.
- **username** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The name of the user.
- **password** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The password of the user.

> `upload(paths, modify_remote)`

**Parameters:**

- **paths** ([_list_](https://docs.python.org/3/library/stdtypes.html#list) | [_tuple_](https://docs.python.org/3/library/stdtypes.html#tuple)) - List of file paths to be uploaded or modified. The format is `[['~/local-file', '/remote-path']]`.
- **modify_remote** ([_bool_](https://docs.python.org/3/library/functions.html#bool)) - If True, the files will be modified on the server if they already exist.

**Returns:**

- `0` - If a single file is uploaded successfully, returns 0.
- `dict` - If a single file fails to upload on the server, return the JSON response as a dictionary.
- `tuple[list, dict]` - If more than one file is uploaded, then it returns a list of the successful and failed uploads. See [API Overview](https://github.com/NewGuy103/syncServer/wiki/API-Overview) for more information.

**Raises:**

- [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) - If one item in the `paths` list does not have two items, or if the remote path (list item 2) is empty.

This sends a POST request to the server to upload a file. If `modify_remote` is True, then it will instead send a POST request to `/modify` instead of `/upload`. The format for the `paths` list is `[ ["~/local-file", "/remote-path"], ... ]`.

This will silently filter out local files that do not exist.

> `remove(remote_paths, endpoint)`

**Parameters:**

- **remote_paths** ([_list_](https://docs.python.org/3/library/stdtypes.html#list) | [_tuple_](https://docs.python.org/3/library/stdtypes.html#tuple)) - List of remote paths to be removed. Format is `['/remote-path']`.
- **endpoint** ([_str_](https://docs.python.org/3/library/functions.html#str)) -  API endpoint for removal. Default is `/delete`.

**Raises:**

- [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError): If remote paths are not in a list or tuple or if a remote path is not bytes or str.

**Returns:**

- `0` - If a single file is removed successfully, returns 0.
- `dict` - If a single file fails to be deleted on the server, return the JSON response as a dictionary.
- `tuple[list, dict]` - If more than one file is uploaded, then it returns a list of the successful and failed uploads. See [API Overview](https://github.com/NewGuy103/syncServer/wiki/API-Overview) for more information.

This sends a POST request to the server with the specified endpoint. If the server has a different endpoint, you can specify it with the `endpoint` parameter.

> `read(remote_path, endpoint)`

**Parameters:**

- **remote_path** ([bytes](https://docs.python.org/3/library/functions.html#bytes) | [str](https://docs.python.org/3/library/functions.html#str)) - Remote path of the file to be read.
- **endpoint** ([_str_](https://docs.python.org/3/library/functions.html#str)) - API endpoint for reading. Default is `/read`.

**Returns:**

- `Any` - If file reading is successful, then return the content of the response.
- `dict` - If file reading fails, then return the JSON response.

**Raises:**

- [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError): If remote paths are not in a list or tuple or if a remote path is not bytes or str.

This will read a file from the server and return the content directly. If the server has a different endpoint, you can specify it with the `endpoint` parameter.

---
class DirInterface(server_url, username, password) [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/client/interface.py#L187)
---

Provides an interface for interacting with the directories in the server with the REST API.

```python
from syncserver.client import DirInterface
file_client = FileInterface(server_url="http://localhost:5000", username="user", password="pass")
```

**Parameters:**

- **server_url** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The URL to the server.
- **username** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The name of the user.
- **password** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The password of the user.

> `create(dir_path, endpoint)`

**Parameters:**

- **dir_path** ([bytes](https://docs.python.org/3/library/functions.html#bytes) | [str](https://docs.python.org/3/library/functions.html#str)) - Directory path to create.
- **endpoint** ([_str_](https://docs.python.org/3/library/functions.html#str)) - API endpoint for directory creation. Default is `/read`.

**Returns:**

- `0` - If the directory is created successfully, returns 0.
- `dict` - If the directory fails to be created on the server, return the JSON response as a dictionary.

**Raises:**

- [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError): If directory path is not bytes or str.

This will make a directory on the server. If the server has a different endpoint, you can specify it with the `endpoint` parameter.

> `delete(dir_path, endpoint)`

**Parameters:**

- **dir_path** ([bytes](https://docs.python.org/3/library/functions.html#bytes) | [str](https://docs.python.org/3/library/functions.html#str)) - Directory path to delete.
- **endpoint** ([_str_](https://docs.python.org/3/library/functions.html#str)) - API endpoint for directory deletion. Default is `/read`.

**Returns:**

- `0` - If the directory is deleted successfully, returns 0.
- `dict` - If the directory fails to be deleted on the server, return the JSON response as a dictionary.

**Raises:**

- [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError): If directory path is not bytes or str.

This will remove a directory and the files in it. If the server has a different endpoint, you can specify it with the `endpoint` parameter.

> `list_dir(dir_path, endpoint)`

**Parameters:**

- **dir_path** ([bytes](https://docs.python.org/3/library/functions.html#bytes) | [str](https://docs.python.org/3/library/functions.html#str)) - Directory path to list.
- **endpoint** ([_str_](https://docs.python.org/3/library/functions.html#str)) - API endpoint for directory listing. Default is `/read`.

**Returns:**

- `list` - if the directory is listed successfully, return the list containing the file names inside the directory. See [API Overview](https://github.com/NewGuy103/syncServer/wiki/API-Overview) for more information.
- `dict` - If the directory fails to be deleted on the server, return the JSON response as a dictionary.

**Raises:**

- [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError): If directory path is not bytes or str.

This will remove a directory and the files in it. If the server has a different endpoint, you can specify it with the `endpoint` parameter.