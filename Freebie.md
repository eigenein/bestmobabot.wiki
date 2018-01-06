### Request

```json
    {
      "name": "freebieCheck",
      "args": {
        "giftId": "e4c47eb1565c980b535f8629cb3315af"
      },
      "ident": "freebieCheck"
    }
```

### Successful Response

```json
    {
      "ident": "freebieCheck",
      "result": {
        "response": {
          "id": 363194087,
          "type": "freebie",
          "senderId": -3,
          "message": "",
          "params": {
            "channel": "group"
          },
          "reward": {
            "consumable": {
              "46": 2
            }
          },
          "read": 0,
          "ctime": 1515251759,
          "availableUntil": 0
        }
      }
    }
```

### Unsuccessful Response

```json
    {
      "ident": "freebieCheck",
      "result": {
        "response": null
      }
    }
```