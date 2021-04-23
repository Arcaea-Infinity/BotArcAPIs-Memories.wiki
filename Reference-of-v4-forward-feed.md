| arguments   | description | optional |
|:------------|:------------|:---------|
|token     | access token | **NO** |

## Explain
Extends the valid time of the access token.  
You could configure the feed limit in [BOTARCAPI_FORWARD_FEED_MAX](./Global-Config).

## Return data

Return the new valid time after a feed. 

```json
{
    "status": 0,
    "content": {
        "valid_time": 100000
    }
}
```

## Error status
| status | description |
|:-------|:------------|
|0       | everything is OK |
|-1      | invalid token |
|-2      | feed token failed |
|-233    | unknown error occurred |
