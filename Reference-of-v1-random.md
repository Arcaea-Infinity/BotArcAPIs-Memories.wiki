| arguments   | description | optional |
|:------------|:------------|:---------|
|start        | range of start | **YES** when `end` is not passed in  |
|end          | range of end | **YES** |

The default range is 1 to 11. 

## Return data

```json
{
    "status": 0,
    "content": {
        "id": "grievouslady",
        "rating_class": 2
    }
}
```

## Error status
| status | description |
|:-------|:------------|
|0       | everything is OK |
|-1      | invalid range of start |
|-2      | invalid range of end |
|-3      | internal error |
|-233    | unknown error occurred |
