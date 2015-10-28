REST API For Wordpress
=======================
###### Here I will describe how to use existing API endpoints

Endpoints
---------
#### 1. How to create article
You have to create **POST** query to following url: `/a/Wp/CreateArticle`

**What parameters**
You have to send. One parameter, its name is `data` . `data` contains `JSON` with some parameters

1. **status** - it can be `publish/draft/pending/private/trash`

2. **type** it can be `post`

3. **title** - Title of post

4. **content** - Content of post

5. **categories** - They have to be separated by commas. Example: `alumni,sap,java...` **In order to add a category, it must exist in Wordpress.**

6. **tags** - They have to be separated by commas. Example: `alumni,sap,java...`

Example Request:

POST `/a/Wp/CreateArticle`

```
data = {
    "status": "publish", 
    "type": "post", 
    "title": "some title",
    "content": "some content", 
    "categiries": "alumni", 
    "tags": "sap"
}
```

If an error occurs you will receive 403, 404. if successful you'll get a 200 with this example body:
```
{
    "status": "ok",
    "post": {
        "id": 38,
        "type": "post",
        "slug": "some-title",
        "url": "http://www.wp-alumni.kn/2015/10/28/some-title/",
        "status": "publish",
        "title": "some title",
        "title_plain": "some title",
        "content": "",
        "excerpt": "",
        "date": "2015-10-27 19:38:27",
        "modified": "2015-10-28 09:33:39",
        "categories": [
            {
                "id": 3,
                "slug": "alumni",
                "title": "alumni",
                "description": "",
                "parent": 0,
                "post_count": 0
            },
            {
                "id": 4,
                "slug": "java",
                "title": "java",
                "description": "",
                "parent": 0,
                "post_count": 0
            }
        ],
        "tags": [
            {
                "id": 2,
                "slug": "sap",
                "title": "sap",
                "description": "",
                "post_count": 0
            }
        ],
        "author": {
            "id": 1,
            "slug": "test",
            "name": "test",
            "first_name": "",
            "last_name": "",
            "nickname": "test",
            "url": "",
            "description": ""
        },
        "comments": [],
        "attachments": [],
        "comment_count": 0,
        "comment_status": "open",
        "custom_fields": {}
    }
}
```

#### 2. How to get articles

You have to create GET query to following url: `/a/Wp/GetArticles`

You don't have to submit any parameters.

If an error occurs you will receive 403, 404. if successful you'll get a 200 with this example body:
```
{  
   "status":"ok",
   "count":1,
   "count_total":1,
   "pages":1,
   "posts":[  
      {  
         "id":119,
         "type":"post",
         "slug":"some-title",
         "url":"http:\/\/www.wp-alumni.kn\/2015\/10\/28\/some-title\/",
         "status":"publish",
         "title":"some title",
         "title_plain":"some title",
         "content":"<p>some content<\/p>\n",
         "excerpt":"<p>some content<\/p>\n",
         "date":"2015-10-28 10:40:35",
         "modified":"2015-10-28 10:40:35",
         "categories":[  
            {  
               "id":3,
               "slug":"alumni",
               "title":"alumni",
               "description":"fdagdasg",
               "parent":0,
               "post_count":1
            },
            {  
               "id":4,
               "slug":"java",
               "title":"java",
               "description":"fdsa",
               "parent":0,
               "post_count":1
            }
         ],
         "tags":[  
            {  
               "id":5,
               "slug":"sap",
               "title":"sap",
               "description":"",
               "post_count":1
            }
         ],
         "author":{  
            "id":1,
            "slug":"test",
            "name":"test",
            "first_name":"",
            "last_name":"",
            "nickname":"test",
            "url":"",
            "description":""
         },
         "comments":[  
            {  
               "id":25,
               "name":"test",
               "url":"",
               "date":"2015-10-28 10:41:36",
               "content":"<p>Test Comment<\/p>\n",
               "parent":0,
               "author":{  
                  "id":1,
                  "slug":"test",
                  "name":"test",
                  "first_name":"",
                  "last_name":"",
                  "nickname":"test",
                  "url":"",
                  "description":""
               }
            }
         ],
         "attachments":[  

         ],
         "comment_count":1,
         "comment_status":"open",
         "custom_fields":{  

         }
      }
   ],
   "query":{  
      "ignore_sticky_posts":true
   }
}
```

#### 3. How to get an article

You have to create GET query to following url: `/a/Wp/GetArticle`. You have to send one parameter. its name is `slug`.

Example request:
`/a/Wp/GetArticle?slug="some-title"`

If an error occurs you will receive 403, 404. if successful you'll get a 200 with this example body:
```
{
   "status":"ok",
   "post":{
      "id":119,
      "type":"post",
      "slug":"some-title",
      "url":"http:\/\/www.wp-alumni.kn\/2015\/10\/28\/some-title\/",
      "status":"publish",
      "title":"some title",
      "title_plain":"some title",
      "content":"<p>some content<\/p>\n",
      "excerpt":"<p>some content<\/p>\n",
      "date":"2015-10-28 10:40:35",
      "modified":"2015-10-28 10:40:35",
      "categories":[
         {
            "id":3,
            "slug":"alumni",
            "title":"alumni",
            "description":"fdagdasg",
            "parent":0,
            "post_count":1
         },
         {
            "id":4,
            "slug":"java",
            "title":"java",
            "description":"fdsa",
            "parent":0,
            "post_count":1
         }
      ],
      "tags":[
         {
            "id":5,
            "slug":"alumni",
            "title":"alumni",
            "description":"",
            "post_count":1
         }
      ],
      "author":{
         "id":1,
         "slug":"test",
         "name":"test",
         "first_name":"",
         "last_name":"",
         "nickname":"test",
         "url":"",
         "description":""
      },
      "comments":[
         {
            "id":25,
            "name":"test",
            "url":"",
            "date":"2015-10-28 10:41:36",
            "content":"<p>Test Comment<\/p>\n",
            "parent":0,
            "author":{
               "id":1,
               "slug":"test",
               "name":"test",
               "first_name":"",
               "last_name":"",
               "nickname":"test",
               "url":"",
               "description":""
            }
         }
      ],
      "attachments":[

      ],
      "comment_count":1,
      "comment_status":"open",
      "custom_fields":{

      }
   }
}
