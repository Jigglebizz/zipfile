# Version of zipfile that can open Adobe zip archives.
It seems that Adobe's Zip archiving code includes the end record's size in the metadata that describes the size of the central directory records. This will cause the original zipfile to throw a BadZipFile exception that reads "Bad magic number for central directory"
This file is a drop-in replacement for zipfile.py that addresses this issue. If you intend to open an Adobe file, replace your local zipfile.py with this one, and provide `is_adobe=True` to the constructor, e.g.

```
def ReadFla( fla_path : Path ):
  with zipfile.ZipFile( fla_path.absolute(), 'r', is_adobe=True ) as fla_archive:
    dom_doc = fla_archive.read( 'DOMDocument.xml' )
    print( dom_doc )
```

# Description of issue and changes

First zipfile calculates an incorrect offset (for the Adobe zip format) to start reading the central directory - this is the issue where it reports `BadZipFile("Bad magic number for central directory")` - it's pointing to the wrong place so it reads the wrong data as the magic number

Then, because zipfile keys off of the total size to read instead of the number of records to read, it will try to read more files than the end record describes. This is because the "total size" includes the end record. The end record is not long enough to be a central directory record and so it will throw a "Truncated record" error here.

The fix here is to hardcode the special "concat" offset used for concatenated zip files to 0 when adobe is in use. It also changes the TOC iteration to key off of the number of expected files, as well as the total bytes read, whichever limit it hits first.

# Future work

I think this could all be automated without providing a special parameter, by checking the size of each element of the TOC against the reported size of the end record, and adding this offset to the `concat` value