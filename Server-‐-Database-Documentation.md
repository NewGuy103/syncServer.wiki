# Database Documentation

## FileDatabase

The `syncserver.server` database uses `sqlite3` by default.

---
class FileDatabase(db_path, db_password) [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/server/_db.py#L44)
---

A class representing a file database with user authentication, file storage, and encryption capabilities.

```python
from syncserver.server import FileDatabase
file_db = FileDatabase(db_path="./syncServer.db", db_password=None)
```

**Parameters:**

- **db_path** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The path to the `sqlite3` database.
- **db_password** ([_bytes_](https://docs.python.org/3/library/functions.html#bytes) | [_str_](https://docs.python.org/3/library/functions.html#str)) - The encryption password used to protect the database.

**Raises:**

- [**RuntimeError**](https://docs.python.org/3/library/exceptions.html#RuntimeError) - This exception is raised if the config variable `syncServer-protected` is not in the configuration variables, or `db_password` is provided but the database is protected, or decryption fails.

> `set_protection(set_protection, cipher_key, hash_pepper, password_pepper)` [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/server/_db.py#L210)

**Parameters:**

- **set_protection** ([_bool_](https://docs.python.org/3/library/functions.html#bool)) - Whether to enable/disable database protection.
- **cipher_key** ([_bytes_](https://docs.python.org/3/library/functions.html#bytes) | [_str_](https://docs.python.org/3/library/functions.html#str)) - The password to use for data encryption/decryption.
- **hash_pepper** ([_bytes_](https://docs.python.org/3/library/functions.html#bytes)) - Hash pepper to use for [**PBKDF2HMAC**](https://cryptography.io/en/latest/hazmat/primitives/key-derivation-functions/#cryptography.hazmat.primitives.kdf.pbkdf2.PBKDF2HMAC).
- **password_pepper** ([_bytes_](https://docs.python.org/3/library/functions.html#bytes)) - Bytes to attach to the password before running KDF2.

This writes to the database's config table, and modifies `config_vars` to reflect the state of the database. When database protection is set to `True`, then `config_secrets` is encrypted and the application will encrypt all data being stored at rest, and decrypt data when required.

A recovery key is then wrote to `syncServer-recoveryKey.key` in the form of a hex token, which can be used to decrypt the config variable `syncServer-recoveryKey`, which houses the original encryption key, encrypted by the recovery key.

> `verify_user(username, token)` [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/server/_db.py#L289)

**Parameters:**

- **username** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The name of the user.
- **token** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The password to verify.

**Returns:**

- ([**bool**](https://docs.python.org/3/library/functions.html#bool)) - If the password is verified or not.
- `NO_USER` - If the user does not exist in the database.
- ([**Exception**](https://docs.python.org/3/library/exceptions.html#Exception)) - If any error happens during hash verification.

This verifies the hash of the user with their password.

> `add_user(username, token)` [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/server/_db.py#L333)

**Parameters:**

- **username** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The name of the user.
- **token** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The password to verify.

**Returns:**

- `0` - If user creation is successful.
- `USER_EXISTS` - If the user exists in the database.

This function will create a new user account with the provided username and token, and create the root directory for the user.

> `remove_user(username, token)` [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/server/_db.py#L378)

- **username** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The name of the user.
- **token** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The password to verify.


**Returns:**

- `0` - If user deletion is successful.
- `NO_USER` - If the user does not exist in the database.
- `INVALID_TOKEN` - If the user's token is incorrect.
- ([**Exception**](https://docs.python.org/3/library/exceptions.html#Exception)) - If any error happens during hash verification.

This deletes the user's account, files and directory structure.

> `dir_checker(file_path, user_id)` [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/server/_db.py#L427)

**Parameters:**

- **file_path** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The name of the user.
- **user_id** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The password to verify.

**Returns:**

- `tuple[str]` - If the directory exists, returns a tuple containing the directory ID.
- `NO_USER` - If the specified user ID is not found in the database.


**Raises:**

- [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError) -  If 'file_path' is not of type bytes or str.
- [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) - If 'file_path' is empty.

This checks the provided file path and sees if the underlying directory exists. (A Unix path-like)

> `add_file(username, token, file_path, file_stream, chunk_size)` [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/server/_db.py#L482)

**Parameters:**

- **username** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The name of the user.
- **token** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The password to verify.
- **file_path** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The full path of the file to save to.
- **file_stream** (file stream) - The file stream containing file data.
- **chunk_size** ([_int_](https://docs.python.org/3/library/functions.html#int)) - How much memory to allocate for each chunk.

**Returns:**

- `0` - If the file is successfully added to the database.
- `NO_USER` - If the user does not exist in the database.
- `INVALID_TOKEN` - If the user's token is incorrect.
- `NO_DIR_EXISTS` - If the directory for the file does not exist for the user.
- `FILE_EXISTS` - If a file with the same path exists for the user.

**Raises:**

- [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError) -  If 'file_path' is not of type bytes or str.
- [**IOError**](https://docs.python.org/3/library/exceptions.html#IOError) - If the file stream is empty.

This adds a file into the database by reading the file stream in chunks. If encryption is enabled, then the data will be encrypted first before being stored in the database. This uses `sqlite3`'s `||` operator for chunk writing.

> `modify_file(username, token, file_path, file_stream, chunk_size)` [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/server/_db.py#L608)

**Parameters:**

- **username** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The name of the user.
- **token** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The password to verify.
- **file_path** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The full path of the file to modify.
- **file_stream** (file stream) - The file stream containing file data.
- **chunk_size** ([_int_](https://docs.python.org/3/library/functions.html#int)) - How much memory to allocate for each chunk.

**Returns:**

- `0` - If the file is successfully modified.
- `NO_USER` - If the user does not exist in the database.
- `INVALID_TOKEN` - If the user's token is incorrect.
- `NO_DIR_EXISTS` - If the directory for the file does not exist for the user.
- `NO_FILE_EXISTS` - If a file with the same path does not exist for the user.

**Raises:**

- [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError) -  If 'file_path' is not of type bytes or str.
- [**IOError**](https://docs.python.org/3/library/exceptions.html#IOError) - If the file stream is empty.

This modifies an existing file in the database by reading the file stream in chunks. If encryption is enabled, then the data will be encrypted first before being stored in the database. This uses `sqlite3`'s `||` operator for chunk writing.

> `remove_file(username, token, file_path)` [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/server/_db.py#L735)

**Parameters:**

- **username** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The name of the user.
- **token** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The password to verify.
- **file_path** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The full path of the file to delete.

**Returns:**

- `0` - If the file is successfully removed from the database.
- `NO_USER` - If the user does not exist in the database.
- `INVALID_TOKEN` - If the user's token is incorrect.
- `NO_DIR_EXISTS` - If the directory for the file does not exist for the user.
- `NO_FILE_EXISTS` - If a file with the same path does not exist for the user.

**Raises:**

- [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError) -  If 'file_path' is not of type bytes or str.

This removes a file and the associated metadata from the user and from the database.

> `read_file(username, token, file_path)` [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/server/_db.py#L806)

**Parameters:**

- **username** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The name of the user.
- **token** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The password to verify.
- **file_path** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The full path of the file to read.
- **chunk_size** ([_int_](https://docs.python.org/3/library/functions.html#int)) - How much memory to allocate for each chunk.

**Returns:**

- `Generator` - A generator containing the file content.
- `NO_USER` - If the user does not exist in the database.
- `INVALID_TOKEN` - If the user's token is incorrect.
- `NO_DIR_EXISTS` - If the directory for the file does not exist for the user.
- `NO_FILE_EXISTS` - If a file with the same path does not exist for the user.

**Raises:**

- [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError) -  If 'file_path' is not of type bytes or str.

This reads a file from the database in chunks and returns a generator. If the file is encrypted, then it will set the chunk size to be the same chunk size used when it was last created/modified.


> `make_dir(username, token, dir_path)` [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/server/_db.py#L918)

**Parameters:**

- **username** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The name of the user.
- **token** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The password to verify.
- **dir_path** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The full path of the directory to create.

**Returns:**

- `0` - If the directory is created successfully.
- `NO_USER` - If the user does not exist in the database.
- `INVALID_TOKEN` - If the user's token is incorrect.
- `DIR_EXISTS`: If the specified directory already exists for the specified user.
- `MISSING_PATH`: If 'dir_path' is empty.
- `INVALID_DIR_PATH`: If the 'dir_path' is not a valid directory path.

**Raises:**

- [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError) -  If 'dir_path' is not of type bytes or str.

This creates a directory with the specified name and path for the user.

> `remove_dir(username, token, dir_path)` [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/server/_db.py#L1005)

**Parameters:**

- **username** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The name of the user.
- **token** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The password to verify.
- **dir_path** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The full path of the directory to remove.

**Returns:**

- `0` - If the directory is successfully removed from the database.
- `NO_USER` - If the user does not exist in the database.
- `INVALID_TOKEN` - If the user's token is incorrect.
- `NO_DIR_EXISTS`: If the specified directory does not exist for the specified user.
- `ROOT_DIR`: If attempting to remove the root directory.
- `INVALID_DIR_PATH`: If the 'dir_path' is not a valid directory path.

**Raises:**

- [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError) -  If 'dir_path' is not of type bytes or str.

This will remove a directory and all the files within it. Attempting to remove the root directory will be stopped.

> `list_dir(username, token, dir_path)` [[source]](https://github.com/NewGuy103/syncServer/blob/dbbe2ec93468baefaaa6d7dcabdb1f09df4fb340/server/_db.py#L1088)

**Parameters:**

- **username** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The name of the user.
- **token** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The password to verify.
- **dir_path** ([_str_](https://docs.python.org/3/library/functions.html#str)) - The full path of the directory to list.

**Returns:**

- `list[str]` - A list containing the files inside the directory.
- `NO_USER` - If the user does not exist in the database.
- `INVALID_TOKEN` - If the user's token is incorrect.
- `NO_DIR_EXISTS`: If the specified directory does not exist for the specified user.
- `INVALID_DIR_PATH`: If the 'dir_path' is not a valid directory path.

**Raises:**

- [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError) -  If 'dir_path' is not of type bytes or str.

This will list a directory and show all the files within it.
