| arguments   | description | optional |
|:------------|:------------|:---------|
|token     | access token | **NO** |

Returns the access token back before the time limit exceeded.  
**All the [forward](Reference-of-v1-arc-forward) requests will fail after the access token has recycled.**

## Return data

```json
{
    "status": 0
}
```

## Error status
| status | description |
|:-------|:------------|
|0       | everything is OK |
|-1      | invalid token |
|-2      | invalid token |
|-233    | unknown error occurred |
