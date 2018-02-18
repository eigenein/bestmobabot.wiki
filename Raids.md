# Request

```json
{
  "calls": [
    {
      "name": "missionRaid",
      "args": {
        "times": 1,
        "id": 57
      },
      "ident": "body"
    }
  ],
  "session": null
}
```

# Response

```json
{
  "date": 1518953648.7417369,
  "results": [
    {
      "ident": "body",
      "result": {
        "response": {
          "0": {
            "fragmentGear": {
              "60": 1
            },
            "gold": 1072,
            "experience": 12
          },
          "raid": {
            "consumable": {
              "10": 1,
              "9": 3
            }
          }
        },
        "quests": [
          {
            "id": 10013,
            "state": 1,
            "progress": 126,
            "reward": {
              "consumable": {
                "1": "10"
              },
              "gold": 1500
            }
          },
          {
            "id": 10014,
            "state": 1,
            "progress": 126,
            "reward": {
              "consumable": {
                "2": "15"
              },
              "gold": 3000
            }
          },
          {
            "id": 18,
            "state": 3,
            "progress": 56,
            "reward": {
              "starmoney": 40
            }
          },
          {
            "id": 50,
            "state": 3,
            "progress": 64,
            "reward": {
              "fragmentHero": {
                "2": "1"
              }
            }
          },
          {
            "id": 10002,
            "state": 2,
            "progress": 20,
            "reward": {
              "experience": 120,
              "gold": 7500
            }
          },
          {
            "id": 10003,
            "state": 1,
            "progress": 1,
            "reward": {
              "experience": 135
            }
          }
        ]
      }
    }
  ]
}
```