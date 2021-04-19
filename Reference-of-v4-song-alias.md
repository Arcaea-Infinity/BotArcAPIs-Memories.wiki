| arguments   | description | optional |
|:------------|:------------|:---------|
| songid      | song id     |  **NO**  |

Return all of the aliases about this song.

## Return data

```jsonc
{
    "status": 0,
    "content": {
        "id": "grievouslady"
    }
}
```

## Error status
| status | description |
|:-------|:------------|
|0       | everything is OK |
|-1      | invalid song id |
|-2      | no result |
|-233    | unknown error occurred |
