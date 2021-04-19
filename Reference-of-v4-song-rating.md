| arguments   | description | optional |
|:------------|:------------|:---------|
|start        | range start of song rating  | **NO** |
|end          | range end of song rating  | **YES** |

Return all of the songs that match the given range.

## Return data

```jsonc
{
    "status": 0,
    "content": {
        "rating": [
            {
                "sid": "fractureray",
                "rating": 11.2,
                "rating_class": 2,
                "difficulty": 22
            },
            {
                "sid": "grievouslady",
                "rating": 11.3,
                "rating_class": 2,
                "difficulty": 22
            },
            {
                "sid": "tempestissimo",
                "rating": 11.5,
                "rating_class": 3,
                "difficulty": 22
            }
        ]
    }
}
```

## Error status
| status | description |
|:-------|:------------|
|0       | everything is OK |
|-1      | invalid range start of the rating |
|-2      | invalid range start of the rating |
|-3      | invalid range end of the rating |
|-4      | range of rating end smaller than its start |
|-5      | unknown error occurred |
|-233    | unknown error occurred |
