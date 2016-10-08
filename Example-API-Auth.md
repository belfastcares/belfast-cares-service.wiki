### Install httpie
brew install httpie

### GET request using valid credentials
http POST 127.0.0.1:8000/api-token-auth/ username='user' password='blarg'

response : 
```
{
    "token": "8a88798fa1188eb1dad0068c72d4f92ff1bdfd67"
}
````

### GET request for API using token
http GET 127.0.0.1:8000/api/contacts/ 'Authorization: Token token-goes-here'

```
{
    "count": 4,
    "next": null,
    "previous": null,
    "results": [
        {
            "address": "http://127.0.0.1:8000/api/address/1/",
            "description": "The outreach team is a component of the Welcome Organisation",
            "email": "welcome@organisation.com",
            "first_name": "Outreach",
            "mobile": "07894 931 047",
            "surname": "Team",
            "telephone": "02890 000 000"
        },
        {
            "address": "http://127.0.0.1:8000/api/address/2/",
            "description": "Director of St. Vincent de Paul",
            "email": "info@svpni.co.uk",
            "first_name": "Aileen",
            "mobile": "028 9000 0000",
            "surname": "Coney",
            "telephone": "028 9035 1561"
        },
        {
            "address": "http://127.0.0.1:8000/api/address/3/",
            "description": "Leader of Council for the Homeless NI",
            "email": "contact@chni.com",
            "first_name": "Council for the Homeless",
            "mobile": "028 9000 0000",
            "surname": "NI",
            "telephone": "028 9024 6440"
        },
        {
            "address": "http://127.0.0.1:8000/api/address/4/",
            "description": "The main office for the Simon Community",
            "email": "info@simoncommunity.org",
            "first_name": "Central",
            "mobile": "028 9000 0000",
            "surname": "Office",
            "telephone": "028 90 232 882"
        }
    ]
}
```

