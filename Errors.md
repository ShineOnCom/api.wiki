All errors will return a status code greather than or equal to 400.

The body of the response will have an key "error" with a string as a value.

Examples:
```
// 422 Status Code
{
    "error": "created_at_min: Invalid ISO 8601 date."
}
```

```
// 401 Status Code
{
    "error": "Unauthenticated."
}
```