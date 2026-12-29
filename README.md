# image-rehost

Example images for [OpenModelDB](https://openmodeldb.info) whose original image hosts are offline.

Files are byte-for-byte copies, stored as `images/<first 2 characters of hash>/<sha256>.<ext>`. `sources.json` maps each original URL to its file.

Link to an image with:

```
https://raw.githubusercontent.com/OpenModelDB/image-rehost/main/images/<first 2 characters of hash>/<sha256>.<ext>
```

Model pages link to these URLs, so don't move or delete files.
