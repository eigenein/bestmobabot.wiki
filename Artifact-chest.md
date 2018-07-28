## Request

```json
{
  "calls": [
    {
      "ident": "group_0_body",
      "name": "stashClient",
      "args": {
        "data": [
          {
            "params": {
              "windowName": "game.mechanics.titan_arena.popup::TitanValleyPopup",
              "timestamp": 1532777979,
              "buttonName": "titan_altar"
            },
            "type": ".client.button.click"
          },
          {
            "params": {
              "windowName": "game.mechanics.titan_arena.popup::TitanValleyPopup",
              "timestamp": 1532777979,
              "buttonName": "titan_artifact_chest"
            },
            "type": ".client.button.click"
          },
          {
            "params": {
              "windowName": "titan_artifact_chest",
              "prevButtonName": "titan_artifact_chest",
              "prevWindowName": "game.mechanics.titan_arena.popup::TitanValleyPopup",
              "timestamp": 1532777979,
              "prevActionName": ".client.button.click"
            },
            "type": ".client.window.open"
          }
        ]
      }
    },
    {
      "ident": "group_1_body",
      "name": "titanArtifactChestOpen",
      "args": {
        "amount": 10,
        "free": true
      }
    }
  ],
  "session": null
}
```

### Response

```json
{
  "date": 1532777985.6692841,
  "results": [
    {
      "ident": "group_0_body",
      "result": {
        "response": [
          true,
          true,
          true
        ]
      }
    },
    {
      "ident": "group_1_body",
      "result": {
        "response": {
          "reward": [
            {
              "fragmentTitanArtifact": {
                "2001": 50
              }
            },
            {
              "fragmentTitanArtifact": {
                "3002": 5
              }
            },
            {
              "fragmentTitanArtifact": {
                "1002": 2
              }
            },
            {
              "fragmentTitanArtifact": {
                "2001": 2
              }
            },
            {
              "fragmentTitanArtifact": {
                "3001": 10
              }
            },
            {
              "fragmentTitanArtifact": {
                "1008": 5
              }
            },
            {
              "fragmentTitanArtifact": {
                "1007": 5
              }
            },
            {
              "fragmentTitanArtifact": {
                "1005": 5
              }
            },
            {
              "fragmentTitanArtifact": {
                "2003": 2
              }
            },
            {
              "fragmentTitanArtifact": {
                "2001": 2
              }
            }
          ],
          "starmoneySpent": 0
        },
        "quests": [
          {
            "id": 10029,
            "state": 2,
            "progress": 1,
            "reward": {
              "coin": {
                "18": "300"
              }
            }
          }
        ]
      }
    }
  ]
}
```