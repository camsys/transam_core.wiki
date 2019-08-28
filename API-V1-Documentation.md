# Table of Contents
1. [[General API Notes|API-V1-Documentation#general-api-notes]]
1. [[User Authentication|API-V1-Documentation#user-authentication]]
1. [[Users|API-V1-Documentation#users]]
1. [[Organizations|API-V1-Documentation#organizations]]
1. [[Assets|API-V1-Documentation#assets]]
1. [[Images|API-V1-Documentation#images]]
1. [[Documents|API-V1-Documentation#documents]]


# General API Notes
## Response Formatting
TransAM uses the [[JSend Specification|https://labs.omniti.com/labs/jsend]] for for all API JSON responses.

**examples**
```
{
    "status" : "success",
    "data" : {
        "post" : { "id" : 1, "title" : "A blog post", "body" : "Some useful content" }
     }
}
{
    "status" : "fail",
    "data" : { "title" : "A title is required" }
}
```

## Format of URL

    <base_url>/api/v1/<object>/<method>

## Authentication

In all requests, a X-User-Email and X-User-Token must be passed along with the request as a header. 

Example: 

    --header "X-User-Email: test_user@email.com" --header "X-User-Token: vEUuxxx5zH9Z1wgZQ7PU"

If these headers are not provided, then request would be rejected.

# User Authentication

## 1. Sign In

### Description
Sign in an existing user, receiving auth token in response. After 4 failed attempts, account will be locked for 5 minutes.

### Url
    POST api/v1/sign_in

### Request
Request must contain following parameters:

* email _str_ [REQUIRED]
* password _str_ [REQUIRED]

Example:

```
{
 "email": "test_user@email.com", 
 "password": "testpw"
}
```

### Response
If successful, will return a success message and a session hash with authentication token. For example:

```
{
    "status": "success",
    "data": {
        "message": "User Signed In Successfully",
        "session": {
            "name": "test user",
            "email": "test_user@email.com",
            "authentication_token": "_RGWWTV8YipKp15jmUwU",
            "failed_attempts": 0
        }
    }
}
```

## 2. Sign Out

### Description
Sign out a user, reseting user auth token.

### Url
    DELETE api/v1/sign_out

### Request
Request must include X-User-Email and X-User-Token headers to identify user. No request body is needed.

### Response
If successful, will return a success message. For example:

```
{
    "status": "success",
    "data": {
        "message": "User test_user@email.com successfully signed out."
    }
}
```

# Users

## 1. Profile

### Description
Retrieve user profile information

### Url
    GET api/v1/users/profile

### Request
Request must contain following parameters:

* email _str_ [REQUIRED]

Example:

```
{
 "email": "test_user@email.com"
}
```

### Response
If successful, will return a user data hash. For example:

```
{
    "status": "success",
    "data": {
        "user": {
            "id": 1,
            "name": "test user",
            "email": "test_user@email.com",
            "organization": {
                "id": 1,
                "name": "Test Organization",
                "short_name": "TO"
            }
        }
    }
}
```
## 2. List

### Description
List users for a specific organization

### Url
    GET api/v1/users

### Request
Request must contain following parameters:

* organization_id _number_ [REQUIRED]

Example:

```
{
 "organization_id": 1
}
```

### Response
If successful, will return an organization data hash and list of user data. For example:

```
{
    "status": "success",
    "data": {
        "organization": {
            "id": 1,
            "name": "Test Organization",
            "short_name": "TO"
        },
        "users": [
            {
                "id": 1,
                "name": "Test User",
                "email": "test_user@email.com"
            }
        ]
    }
}
```
# Organizations

## 1. Profile

### Description
Retrieve organization basic information

### Url
    GET api/v1/organizations/{id}

### Request
Request must contain following parameters in URL:

* id _number_ [REQUIRED]

### Response
If successful, will return an organization data hash. For example:

```
{
    "status": "success",
    "data": {
        "organization": {
            "id": 1,
            "name": "Test Organization",
            "short_name": "TO"
        }
    }
}
```
# Assets
## 1. Profile

### Description
Retrieve asset basic information

### Url
    GET api/v1/assets/{object_key}

### Request
Request must contain following parameters in URL:

* object_key _string_ [REQUIRED]

### Response
If successful, will return an asset data hash. For example:

```
{
    "status": "success",
    "data": {
        "asset": {
            "object_key": "A37I2NLMBFLG",
            "asset_tag": "TEST_ASSET_TAG",
            "organization_id": 1,
            "transam_assetible_type": "Test Type",
            "asset_subtype": "Test Asset Subtype",
            "description": "This is a test asset",
            "in_service_date": "11/23/2018"
        }
    }
}
```
## 2. List

### Description
Return basic info for a list of paginated assets 

### Url
    GET api/v1/assets

### Request
Request contains following parameters:
* page _number_ [OPTIONAL]
* page_size _number_ [OPTIONAL]

### Response
If successful, will return asset data array. For example:

```
{
    "status": "success",
    "data": {
        "assets": [{
            "object_key": "A37I2NLMBFLG",
            "asset_tag": "TEST_ASSET_TAG",
            "organization_id": 1,
            "transam_assetible_type": "Test Type",
            "asset_subtype_id": "1"
        }]
    }
}
```
### Pagination
Pagination information are embedded in the **Link Header** of the response, for example:
```
Link: <http://localhost:3000/assets?page=1>; rel="first",
  <http://localhost:3000/assets?page=173>; rel="last",
  <http://localhost:3000/assets?page=6>; rel="next",
  <http://localhost:3000/assets?page=4>; rel="prev"
Total: 4321
Per-Page: 10
```
# Images
## 1. Index

### Description
List images

### Url
    GET api/v1/{imageable_type}/{imageable_id}/images
    e.g., api/v1/assets/A3CFFNMLECIAd/images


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
Request must contain following parameters in URL:

* imageable_type _string_ [REQUIRED]
* imageable_id _string_ [REQUIRED]
Then, contain following parameters in POST Body:
* image _base64 string_ [REQUIRED]
* original_filename _string_ [REQUIRED]
* content_type _string_ [REQUIRED]
* description _string_ [REQUIRED] (can be empty string)
* image_classification_id _integer_ [OPTIONAL]
* compass_point
* latitude
* longitude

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
# Documents
## 1. Index

### Description
List documents

### Url
    GET api/v1/{documentable_type}/{documentable_id}/documents
    e.g., api/v1/assets/A3CFFNMLECIAd/documents


### Request
Request must contain following parameters in URL:

* documentable_type _string_ [REQUIRED]
* documentable_id _string_ [REQUIRED]

### Response
If successful, will return document array. For example:

```
{
    "status": "success",
    "data": {
        "documents": [
            {
                "object_key": "A3CN063DDED2",
                "description": "test document 1"
                "url": "http://sample.com/test_doc_1.pdf"
            },
            {
                "object_key": "A4CN0D3DDEF2",
                "description": "test document 2"
                "url": "http://sample.com/test_doc_2.pdf"
            }
        ]
    }
}
```
## 2. Create

### Description
Upload one document

### Url
    POST api/v1/{documentable_type}/{documentable_id}/documents
    e.g., api/v1/assets/A3CFFNMLECIAd/documents


### Request
Request must contain following parameters in URL:

* documentable_type _string_ [REQUIRED]
* documentable_id _string_ [REQUIRED]

Then, contain following parameters in POST Body:
* document _file_ [REQUIRED]
* description _string_ [OPTIONAL]

### Response
If successful, will return uploaded document data. For example:

```
{
    "status": "success",
    "data": {
        "document": {
            "object_key": "A3CN063DDED2",
            "description": "test document 1"
            "url": "http://sample.com/test_doc_1.pdf"
        }
    }
}
```
## 3. Update

### Description
Update one document

### Url
    PATCH/PUT api/v1/{documentable_type}/{documentable_id}/documents/{id}
    e.g., api/v1/assets/A3CFFNMLECIAd/documents/A3CN063DDED2


### Request
Request must contain following parameters in URL:

* documentable_type _string_ [REQUIRED]
* documentable_id _string_ [REQUIRED]
* id _string [required]

### Response
If successful, will return updated document data. For example:

```
{
    "status": "success",
    "data": {
        "document": {
            "object_key": "A3CN063DDED2",
            "description": "updated test document 1"
            "url": "http://sample.com/test_doc_1.pdf"
        }
    }
}
```
## 4. Destroy

### Description
Delete one document

### Url
    DELETE api/v1/{documentable_type}/{documentable_id}/documents/{id}
    e.g., api/v1/assets/A3CFFNMLECIAd/documents/A3CN063DDED2


### Request
Request must contain following parameters in URL:

* documentable_type _string_ [REQUIRED]
* documentable_id _string_ [REQUIRED]
* id _string [required]

### Response
If successful, will return empty data hash. For example:

```
{
    "status": "success",
    "data": {}
}
```