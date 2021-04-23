| arguments   | description | optional |
|:------------|:------------|:---------|
|token     | access token | **NO** |

## Explain
Returns the access token before the time limit is exceeded.  
**All the [forward](Reference-of-v4-forward-forward) requests will fail after the access token is recycled.**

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
