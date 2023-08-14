# Feature:
- Given certain tag, a user should be able to follow tags and get the articles for the followed tags

## Modules:
1. Article : Documents or news articles having some content(text/media)
2. Tag :  specific keywords that groups certain articles
3. A single article can have multiple keywords tagged to it
4. First comes article --> then this article is tagged to a keyword

## Non-functional requirement: 
Not required for this assignment

## Functional requirement:
1. Generation, retrieval & storage of articles are beyond the scope
2. The list of tags can be given to a HTTP endpoint, these tags will then get added to the users followed tag list
3. The user should be able to get their followed list of tags using a GET HTTP endpoint
4. Given a list of tags that the user wants to unfollow, they can provide them to a DELETE HTTP endpoint that should remove the tags from their follow
5. Validation of tags --> TBD(put TODO block for future)
6. There should be a HTTP GET endpoint that displays the list of popular tags for the user to follow.
Popular tags --> those tags that are actively followed by other users
7. For now we will consider 4 publications(may increase in the future)
i. BC
ii. RS
iii. AK
iv. ST
Whenever user follows/unfollows/popular tags list, etc endpoints are considered, limit it to the publication
8. For now we will consider the deployment of this service to be done on a containered system