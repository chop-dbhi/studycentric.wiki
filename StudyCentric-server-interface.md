The server interface supports 2  types of queries.

1. DICOM Study/Series metadata: The server answers the following type of questions "List all DICOM Series UIDs that are in a given Study UID" and "List all Instance UIDs in this Series UID". The front-end makes restful requests for this information like this:

`/series/1.3.6.1.4.1.5962.1.3.65535.102.1239106253.3780.0`

This asks for all the Instance UIDs with Series UID 1.3.6.1.4.1.5962.1.3.65535.102.1239106253.3780.0. The server will respond with a JSON list of Instance UIDs.

1. Instance/Object Attributes: Given a DICOM Instance UID, the server returns a JSON object with some important DICOM attributes. The REST request looks like this:

`/object/1.3.6.1.4.1.5962.1.1.65535.104.1.1239106253.3786.0`

The server responds with something like this:

```javascript
{
    "pixelMessage":"Measurement has been calibrated, details = Not available.",
    "studyDescr":"Test support of different pixel spacing attributes",
    "pixelAttr":"0028,0030",
    "seriesDescr":"Computed Radiography - Pixel Spacing and Imager Pixel Spacing",
    "nativeRows":512,
    "objectUID":"1.3.6.1.4.1.5962.1.1.65535.104.1.1239106253.3786.0",
    "xSpacing":"0.25",
    "windowCenter":127,
    "nativeCols":512,
    "ySpacing":"0.25",
    "windowWidth":256
}
```