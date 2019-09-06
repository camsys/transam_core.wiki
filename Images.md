## Table of Contents
1. [Index](Images#1-index)
1. [Create](Images#2-create)
1. [Update](Images#3-update)
1. [Destroy](Images#4-destroy)

## 1. Index

### Description
List images

### Url
    GET api/v1/{imageable_type}/{imageable_id}/images
    e.g., api/v1/assets/A3CFFNMLECIAD/images


### Request
Request must contain following parameters in URL:

* imageable_type _string_ [REQUIRED]
* imageable_id _string_ [REQUIRED]

### Response
If successful, will return image array. For example:

```
{
    "status": "success",
    "data": {
        "images": [
            {
                "object_key": "A3CN063DDED2",
                "description": "test image 1"
                "url": "http://sample.com/test_image_1.png"
            },
            {
                "object_key": "A4CN0D3DDEF2",
                "description": "test image 2"
                "url": "http://sample.com/test_image_2.png"
            }
        ]
    }
}
```
## 2. Create

### Description
Upload one image. This version of the API uses base64 to encode and transfer the image data.

### Url
    POST api/v1/{imageable_type}/{imageable_id}/images
    e.g., api/v1/assets/A3CFFNMLECIAd/images


### Request
Request must contain the following parameters in the URL:

* imageable_type _string_ [REQUIRED]
* imageable_id _string_ [REQUIRED]

And the following parameters in the POST Body:
* image _base64 string_ [REQUIRED]
* original_filename _string_ [REQUIRED]
* content_type _string_ [REQUIRED] (e.g "image/jpeg")
* description _string_ [REQUIRED] (can be empty string)
* image_classification_id _integer_ [OPTIONAL]
* compass_point _string_ [OPTIONAL] (N NE E SE S SW W NW)
* latitude _float_ [OPTIONAL]
* longitude _float_ [OPTIONAL]

### Response
If successful, will return uploaded image data. For example:

```
{
    "status": "success",
    "data": {
        "image": {
            "object_key": "A3CN063DDED2",
            "description": "test image 1"
            "url": "http://sample.com/test_image_1.png"
        }
    }
}
```
## 3. Update

### Description
Update one image

### Url
    PATCH/PUT api/v1/{imageable_type}/{imageable_id}/images/{id}
    e.g., api/v1/assets/A3CFFNMLECIAd/images/A3CN063DDED2


### Request
Request must contain following parameters in URL:

* imageable_type _string_ [REQUIRED]
* imageable_id _string_ [REQUIRED]
* id _string [required]

### Response
If successful, will return updated image data. For example:

```
{
    "status": "success",
    "data": {
        "image": {
            "object_key": "A3CN063DDED2",
            "description": "updated test image 1"
            "url": "http://sample.com/test_image_1.png"
        }
    }
}
```
## 4. Destroy

### Description
Delete one image

### Url
    DELETE api/v1/{imageable_type}/{imageable_id}/images/{id}
    e.g., api/v1/assets/A3CFFNMLECIAd/images/A3CN063DDED2


### Request
Request must contain following parameters in URL:

* imageable_type _string_ [REQUIRED]
* imageable_id _string_ [REQUIRED]
* id _string [required]

### Response
If successful, will return empty data hash. For example:

```
{
    "status": "success",
    "data": {}
}
```