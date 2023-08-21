## Store user follow tags:
This lets you store tags followed by user. 
```curl
curl -i -X POST localhost:8080/tags/:publication \
-H 'Content-Type':'application/json' \
--data-raw '{"username":"", "tags": ["tag1", "tag2"]}'
```

## Get user followed tags:
This lets you fetch tags followed by user. 
```curl
curl -i -X GET localhost:8080/tags/:publication?username=Ankit \
-H 'Content-Type':'application/json'
```

## Delete user followed tags:
This lets you delete/unfollow the tag
```curl
curl -i -X DELETE localhost:8080/tags/:publication \
-H 'Content-Type':'application/json' \
--data-raw '{"username":"Ankit","tags":["tag1"]}'
```

## Get popular tags:
This is used to fetch recent most followed tags:
```curl
curl -i -X GET "localhost:8080/tags/:publication/popular?username=Ankit" \
-H 'Content-Type':'application/json'
```

## Postman collection: