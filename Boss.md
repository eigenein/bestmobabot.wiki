### Request

```json
{
  "calls": [
    {
      "name": "stashClient",
      "args": {
        "data": [
          {
            "type": ".client.button.click",
            "params": {
              "buttonName": "bundle:68",
              "windowName": "global",
              "timestamp": 1515611500
            }
          },
          {
            "type": ".client.button.click",
            "params": {
              "buttonName": "social_quest",
              "windowName": "global",
              "timestamp": 1515611500
            }
          },
          {
            "type": ".client.window.open",
            "params": {
              "prevButtonName": "bundle:68",
              "prevActionName": ".client.button.click",
              "prevWindowName": "global",
              "windowName": "bundle:68",
              "timestamp": 1515611504
            }
          },
          {
            "type": ".client.window.close",
            "params": {
              "prevButtonName": "bundle:68",
              "prevActionName": ".client.button.click",
              "prevWindowName": "global",
              "windowName": "bundle:68",
              "timestamp": 1515611504
            }
          },
          {
            "type": ".client.window.open",
            "params": {
              "prevButtonName": "social_quest",
              "prevActionName": ".client.button.click",
              "prevWindowName": "global",
              "windowName": "social_quest",
              "timestamp": 1515611505
            }
          }
        ]
      },
      "ident": "group_0_body"
    },
    {
      "name": "bossGetAll",
      "args": {},
      "ident": "group_1_body"
    },
    {
      "name": "bossGetCurrent",
      "args": {},
      "ident": "group_1_bossGetCurrent"
    }
  ],
  "session": null
}
```

### Response

```json
{
  "date": 1515611508.4151471,
  "results": [
    {
      "ident": "group_0_body",
      "result": {
        "response": [
          true,
          true,
          true,
          true,
          true
        ]
      }
    },
    {
      "ident": "group_1_body",
      "result": {
        "response": [
          {
            "id": 1,
            "mapId": 41,
            "bossMapId": 42,
            "chestNum": 2,
            "chestid": 2,
            "lastChestReward": {
              "coin": {
                "10": 50
              }
            },
            "chests": [
              {
                "coin": {
                  "4": 102
                }
              },
              {
                "fragmentHero": {
                  "28": 1
                }
              },
              {
                "coin": {
                  "10": 52
                }
              }
            ],
            "cost": {
              "starmoney": "90"
            }
          },
          {
            "id": 2,
            "mapId": 39,
            "bossMapId": 40,
            "chestNum": 2,
            "chestid": 2,
            "lastChestReward": {
              "coin": {
                "9": 50
              }
            },
            "chests": [
              {
                "coin": {
                  "4": 102
                }
              },
              {
                "fragmentHero": {
                  "28": 1
                }
              },
              {
                "coin": {
                  "9": 52
                }
              }
            ],
            "cost": {
              "starmoney": "90"
            }
          },
          {
            "id": 3,
            "mapId": 43,
            "bossMapId": 44,
            "chestNum": 2,
            "chestid": 2,
            "lastChestReward": {
              "coin": {
                "4": 100
              }
            },
            "chests": [
              {
                "coin": {
                  "4": 102
                }
              },
              {
                "fragmentHero": {
                  "28": 1
                }
              },
              {
                "coin": {
                  "8": 52
                }
              }
            ],
            "cost": {
              "starmoney": "90"
            }
          },
          {
            "id": 4,
            "mapId": 29,
            "bossMapId": 30,
            "chestNum": 0,
            "chestid": 0,
            "lastChestReward": [],
            "chests": [],
            "cost": []
          },
          {
            "id": 5,
            "mapId": 29,
            "bossMapId": 30,
            "chestNum": 0,
            "chestid": 0,
            "lastChestReward": [],
            "chests": [],
            "cost": []
          },
          {
            "id": 6,
            "mapId": 29,
            "bossMapId": 30,
            "chestNum": 0,
            "chestid": 0,
            "lastChestReward": [],
            "chests": [],
            "cost": []
          },
          {
            "id": 7,
            "mapId": 29,
            "bossMapId": 30,
            "chestNum": 0,
            "chestid": 0,
            "lastChestReward": [],
            "chests": [],
            "cost": []
          },
          {
            "id": 8,
            "mapId": 29,
            "bossMapId": 30,
            "chestNum": 0,
            "chestid": 0,
            "lastChestReward": [],
            "chests": [],
            "cost": []
          },
          {
            "id": 9,
            "mapId": 29,
            "bossMapId": 30,
            "chestNum": 0,
            "chestid": 0,
            "lastChestReward": [],
            "chests": [],
            "cost": []
          }
        ]
      }
    },
    {
      "ident": "group_1_bossGetCurrent",
      "result": {
        "response": [
          {
            "id": 3,
            "mapId": 43,
            "bossMapId": 44,
            "chestNum": 2,
            "chestid": 2,
            "lastChestReward": {
              "coin": {
                "4": 100
              }
            },
            "chests": [
              {
                "coin": {
                  "4": 102
                }
              },
              {
                "fragmentHero": {
                  "28": 1
                }
              },
              {
                "coin": {
                  "8": 52
                }
              }
            ],
            "cost": {
              "starmoney": "90"
            }
          }
        ]
      }
    }
  ]
}
```