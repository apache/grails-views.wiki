# JSON API Notes

See [http://jsonapi.org](http://jsonapi.org).

## The Very Basics
[[JSONAPI Basics|JSONAPI_Basics]]

## Rendering JSONAPI
[[Rendering JSONAPI formatted items|JSONAPI_Rendering]]

## Handling JSONAPI
[[Handling JSONAPI formatted data|JSONAPI_Incoming]]

# Errors
Error handling implemented via [http://jsonapi.org/format/#errors](http://jsonapi.org/format/#errors)

```{
    "errors":[
        {
            "object":"grails.example.Article",
            "field":"title",
            "rejected-value":"",
            "message":"Property [title] of class [class grails.example.Article] cannot be blank"
        },
        {
            "object":"grails.example.Article",
            "field":"author",
            "rejected-value":null,
            "message":"Property [author] of class [class grails.example.Article] cannot be null"
        }
    ]
}```