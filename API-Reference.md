## Store popular tags:
```curl
curl -i -X POST localhost:8080/tags/:publication \
-H 'Content-Type':'application/json' \
--data-raw '{"username":"", "tags": ["tag1", "tag2"]}'
```
