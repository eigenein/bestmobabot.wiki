```json
{
  "session": null,
  "calls": [
    {
      "name": "expeditionSendHeroes",
      "args": {
        "expeditionId": 14,
        "heroes": [
          7,
          6,
          18,
          12,
          4
        ]
      },
      "ident": "body"
    }
  ]
}
```

#### Response

```json
{
  "date": 1515932672.792093,
  "results": [
    {
      "ident": "body",
      "result": {
        "response": {
          "endTime": 1515933272
        },
        "quests": [
          {
            "id": 10025,
            "state": 2,
            "progress": 1,
            "reward": {
              "consumable": {
                "45": "1"
              }
            }
          },
          {
            "id": 10026,
            "state": 1,
            "progress": 1,
            "reward": {
              "consumable": {
                "45": "1"
              }
            }
          }
        ]
      }
    }
  ]
}
```