Request method: `GET`

Path: `/normal/:id`

Parameters: replace `:id` in URI with the database UUID of the compare archive that you want to convert.

Returning data: 

```json
{
    "input": "Same as intersection database structure",
    "output": {
        "result": [
            {
                "allow": [
                    {
                        "position": "bottom",
                        "direction": "straight"
                    }
                ],
                "delay": 25
            }
        ]
    }
}
```

**WARNING: This protocol doesn't support `current` as `:id` parameter as other protocols does!**