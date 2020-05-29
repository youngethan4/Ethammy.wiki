# API Response Template
All API calls will respond with a JSON using the format of the following example:

```
{
  endpoint : '/api/foobar',
  timestamp : 2147483647,
  status : 200,
  error : {
    type : 'NA',
    message : 'Request successful'
  },
  data : {
    foo : bar,
    baz : qux,
    ...
    xyzzy : thud
  }
}
```
---

# Endpoint Response Format
The following examples will show the expected response format of the `data` field for each given endpoint, assuming a valid request.

## /api/auth
```
  data : {
    uuid : 1234,
    email : 'foo@bar.baz',
    username : 'grault',
    discriminator : 5678,
    dob : 2147483647,
    status : 'profile status'
  }
```

## /api/register
```
  data : undefined
```

