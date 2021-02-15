# Background and Introduction
This is the API document for the chickfarm application, this will be update frequently to keep up with the updates and changes <br/>
# ENDPOINTS 
* Forum

# Forum
#### Get all forums in the system
url `api.chickfarm.app/forum` <br />
Method **GET**
Response **Success**:
```
{
    "error": "false",
    "message": [
        {
            "date_posted": "Mon, 11 Jan 2021 06:39:07 GMT",
            "f_id": 1,
            "post_body": "These are the tips to follow when farming is a new money making field",
            "post_category": "farmers-branding",
            "post_image": "/images/forum/post_image",
            "post_title": "New Farmers, How to start out",
            "user_name": 4
        },
        {
            "date_posted": null,
            "f_id": 5,
            "post_body": "q",
            "post_category": "f",
            "post_image": "/images/forum/m.jpg",
            "post_title": "m",
            "username": 1
        }
    ]
}

```

Method **POST**
Parameters <br />
```
 "username": "example",
 "post_title": "example_tails",
 "post_body": "Body here",
 "post_category": "Category",
 "post_image": "name"
```
Response Success:
<br />
```
{
     "error": "false", 
     "message": "Added"
}
```


#### Get single post
url `api.chickfarm.app/forum_single` <br />
Method **GET**
Parameters **f_id: 1**
Response Success:

```
{
    "error": "false",
    "message": [
        {
            "date_posted": "Mon, 11 Jan 2021 06:39:07 GMT",
            "f_id": 1,
            "post_body": "These are the tips to follow when farming is a new money making field",
            "post_category": "farmers-branding",
            "post_image": "/images/forum/post_image",
            "post_title": "New Farmers, How to start out",
            "username": "example"
        }
    ]
}
```
We use an ID we don't have on the server
Response Error

Exceptions TypeError, SQLError,Attribute Error
```
{
    "error": "true",
    "error_type": "NoneType",
    "message": "No id   'NoneType' object has no attribute 'f_id'"
}
```
