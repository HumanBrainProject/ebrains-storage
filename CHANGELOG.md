# Changelog

All notable changes to this project are documented here.
This file starts at version 0.7.0; for earlier releases, see the git tags and the release history on PyPI, under [ebrains-storage](https://pypi.org/project/ebrains-storage/#history) from 0.9.0 and [ebrains-drive](https://pypi.org/project/ebrains-drive/#history) before it.

## 0.10.0 — 2026-12-16

`DataproxyFile.copy_to()` no longer replaces an existing object without warning: pass `overwrite=True` to keep the old behaviour. This release also requires Python 3.10 or later.

### Added

- `DataproxyFile.copy_to(overwrite=..., send_success_email=...)`, as in `rename()`.

### Changed

- `DataproxyFile.copy_to()` checks the source and the destination before the request, because the data-proxy accepts every copy and reports a failure only by email. It raises `DoesNotExist` if the object is no longer in the bucket, and `FileExistsError` if an object at the destination has the destination name, unless `overwrite=True`. Previously it returned `True` for a copy that could not succeed, and replaced an existing object without warning.

### Removed

- Support for Python 3.9, which reached end of life in October 2025. Python 3.10 or later is now required.

### Fixed

- Bucket objects whose names contain `#` or `?` could not be downloaded, uploaded, copied, renamed or deleted, and in a name containing `%` followed by two hex digits, such as `50%20off.txt`, the data-proxy decoded the escape and acted on a different object. Object names are now percent-encoded in data-proxy API paths.
- `Bucket.multipart_upload()` failed for a file in a directory the user cannot write to, because it keeps its resume manifest next to the file. The manifest now goes in the system temp directory when that happens.

## 0.9.0 — 2026-11-03

This release renames the package. It contains no other changes.

The distribution is now `ebrains-storage` on PyPI and the import package is `ebrains_storage`, because the client has long served both of the Collaboratory's storage services, the Drive (Seafile) and the Bucket (Data-Proxy), so "drive" described only half of it.
Existing code keeps working: see **Deprecated** below.

### Changed

- The PyPI distribution is renamed from `ebrains-drive` to `ebrains-storage`, and the import package from `ebrains_drive` to `ebrains_storage`.
- `EBRAINS_DRIVE_MULTIPART_CHUNK_SIZE` and `EBRAINS_DRIVE_MULTIPART_THRESHOLD` are renamed to `EBRAINS_STORAGE_MULTIPART_CHUNK_SIZE` and `EBRAINS_STORAGE_MULTIPART_THRESHOLD`, as both environment variables and module-level constants.
  The old environment variable names are still read, with the new ones taking precedence when both are set, and the old constants remain as aliases in `ebrains_storage.utils`.

### Deprecated

- `import ebrains_drive` still works and gives the same classes, and now emits a `FutureWarning`.
  `pip install ebrains-drive` installs a stub distribution that requires `ebrains-storage` and re-exports it, so an installation that is never updated still receives new releases.
  The aliases bind the same module objects rather than copies, so there is one class per name and `isinstance` holds whichever name an object was created through.
  The alias will be kept working through at least 2027, and removed no earlier than the first major release after that.

## 0.8.0 — 2026-11-02

### Added

- `DataproxyFile.rename()`, using the data-proxy's native server-side rename endpoint. The data-proxy completes the rename in the background and reports a failure only by email, so `rename()` first checks that the object exists (`DoesNotExist`) and that no object has the new name (`FileExistsError`, unless `overwrite=True`). The data-proxy's email on success is off by default (`send_success_email=False`).
- `patch()` on the API clients, alongside `get()`, `post()`, `put()` and `delete()`.
- `Bucket.multipart_upload(timeout=...)`, passed to every HTTP request of the upload. As `requests` takes it, it limits each connect and each read or write, not the upload as a whole.

### Changed

- `Bucket.multipart_upload()` names any keyword argument it does not apply in a `UserWarning`, rather than ignoring it silently. Only `timeout` reaches its requests, so an argument such as `headers` is no longer dropped without notice.

### Fixed

- `DataproxyFile.copy_to()` raised `ClientHttpError` although the copy had succeeded. The data-proxy answers 201 to accept a copy and complete it in the background, so `copy_to()` now treats 201 as success and returns `True`.

## 0.7.0 — 2026-10-02

This release harmonises the Drive (Seafile) and Bucket (Data-Proxy) interfaces, so that the same code can work against either backend, and adds resumable multipart upload for large files.
It is backwards compatible: existing code continues to work unchanged.

### Added

Harmonised Drive / Bucket interface:

- `ebrains_drive.connect(..., target="bucket")` returns a `BucketApiClient`; `target="drive"` remains the default.
- `get()`, `list()`, `create()` and `delete()` aliases on both `client.repos` and `client.buckets`,
  so container management reads the same way on either backend.
- `client.buckets.list_buckets(search=None)`, `client.buckets.create_bucket()` and `client.buckets.delete_bucket()`.
- `Bucket.get_dir()`, returning a new `BucketDir` — a virtual directory view over the flat object store, mirroring `SeafDir`.
  Supports `ls(recursive=False)` (using the data-proxy `delimiter` parameter),
  `get_file()`, `get_dir()`, `mkdir()`, `upload()`, `upload_local_file()`, `check_exists()` and `delete(recursive=True)`.
- `Bucket.delete()`, `Bucket.is_readonly()` and `Bucket.upload_local_file()`.
- `Repo.upload()` and `Repo.upload_local_file()` shortcuts for the repo root.
- `SeafFile.get_content(progress=True)`, matching `DataproxyFile.get_content()`.
- `DataproxyFile.copy_to()`, using the data-proxy's native server-side copy endpoint.
- `move_to()` and `copy_to()` snake_case aliases for `moveTo()` and `copyTo()`.
- `client.file` on bucket clients (a new `BucketFile` helper), resolving data-proxy bucket and dataset URLs to file objects.
- `ebrains_drive.base`, defining `StorageClient`, `ContainerManager`, `Container` and `StorageObject` structural protocols for code that works against either backend.

Multipart upload for buckets:

- `Bucket.multipart_upload()` uploads large files in chunks via presigned URLs, and is resumable:
  progress and per-part ETags are checkpointed to a local `<filepath>.multipart_manifest.json`, which is removed on success.
- `Bucket.upload()` switches to multipart automatically for files over 1 GB.
- Both thresholds are configurable through the `EBRAINS_DRIVE_MULTIPART_CHUNK_SIZE` (default 10 MB) and `EBRAINS_DRIVE_MULTIPART_THRESHOLD` (default 1 GB) environment variables.

### Changed

- `BucketApiClient(username=..., password=...)` now authenticates with those credentials.
  Previously they were silently ignored and the client stayed in anonymous public-bucket mode, so later writes failed with a confusing 401.
  `BucketApiClient()` with no arguments still gives anonymous read access to public buckets.

### Deprecated

Both of these still work, and now emit a `DeprecationWarning`:

- `BucketApiClient.create_new()` — use `client.buckets.create_bucket()`.
- `BucketApiClient.delete_bucket()` — use `client.buckets.delete_bucket()` or `bucket.delete()`.

### Fixed

- `Repo.is_readonly()` raised `AttributeError` instead of reporting the permission; it checked a non-existent `perm` attribute rather than `permission`.
- Uploads larger than the data-proxy gateway's 5 GB single-upload limit now succeed, by going through multipart upload.
- `Bucket.upload()` determines the size of a file given by path with `os.path.getsize()`, rather than reading it.
