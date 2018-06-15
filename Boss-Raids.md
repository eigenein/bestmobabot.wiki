### Get Bosses

```json
{
  "session": null,
  "calls": [
    {
      "name": "bossGetAll",
      "ident": "body",
      "args": {}
    }
  ]
}
```

#### Response

```json
{
  "date": 1529050038.7192869,
  "results": [
    {
      "ident": "body",
      "result": {
        "response": [
          {
            "id": 10,
            "bossLevel": 16,
            "chestNum": 2,
            "chestId": 2,
            "lastChestReward": {
              "coin": {
                "4": 100
              }
            },
            "chests": [
              {
                "coin": {
                  "10": 50
                }
              },
              {
                "coin": {
                  "4": 100
                }
              }
            ],
            "cost": {
              "starmoney": "90"
            },
            "mayRaid": true
          },
          {
            "id": 11,
            "bossLevel": 12,
            "chestNum": 2,
            "chestId": 2,
            "lastChestReward": {
              "coin": {
                "9": 50
              }
            },
            "chests": [
              {
                "coin": {
                  "9": 50
                }
              },
              {
                "coin": {
                  "4": 100
                }
              }
            ],
            "cost": {
              "starmoney": "90"
            },
            "mayRaid": true
          },
          {
            "id": 12,
            "bossLevel": 14,
            "chestNum": 2,
            "chestId": 2,
            "lastChestReward": {
              "coin": {
                "8": 50
              }
            },
            "chests": [
              {
                "coin": {
                  "8": 50
                }
              },
              {
                "coin": {
                  "4": 100
                }
              }
            ],
            "cost": {
              "starmoney": "90"
            },
            "mayRaid": true
          }
        ]
      }
    }
  ]
}
```

### Raid Boss

```json
{
  "session": null,
  "calls": [
    {
      "name": "stashClient",
      "ident": "group_0_body",
      "args": {
        "data": [
          {
            "type": ".client.window.open",
            "params": {
              "windowName": "game.mechanics.boss.popup::BossBrowsePopup",
              "prevWindowName": "bossMap",
              "prevActionName": "open",
              "timestamp": 1529050087
            }
          }
        ]
      }
    },
    {
      "name": "bossRaid",
      "ident": "group_1_body",
      "args": {
        "bossId": 12
      }
    },
    {
      "name": "bossGetAll",
      "ident": "group_1_bossGetAll",
      "args": {}
    }
  ]
}
```

#### Response

```json
{
  "date": 1529050093.489409,
  "results": [
    {
      "ident": "group_0_body",
      "result": {
        "response": [
          true
        ]
      }
    },
    {
      "ident": "group_1_body",
      "result": {
        "response": {
          "everyWinReward": {
            "coin": {
              "4": "90"
            }
          }
        }
      }
    },
    {
      "ident": "group_1_bossGetAll",
      "result": {
        "response": [
          {
            "id": 10,
            "bossLevel": 16,
            "chestNum": 2,
            "chestId": 2,
            "lastChestReward": {
              "coin": {
                "4": 100
              }
            },
            "chests": [
              {
                "coin": {
                  "10": 50
                }
              },
              {
                "coin": {
                  "4": 100
                }
              }
            ],
            "cost": {
              "starmoney": "90"
            },
            "mayRaid": true
          },
          {
            "id": 11,
            "bossLevel": 12,
            "chestNum": 2,
            "chestId": 2,
            "lastChestReward": {
              "coin": {
                "9": 50
              }
            },
            "chests": [
              {
                "coin": {
                  "9": 50
                }
              },
              {
                "coin": {
                  "4": 100
                }
              }
            ],
            "cost": {
              "starmoney": "90"
            },
            "mayRaid": true
          },
          {
            "id": 12,
            "bossLevel": 14,
            "chestNum": 1,
            "chestId": 1,
            "lastChestReward": [],
            "chests": [
              {
                "coin": {
                  "8": 50
                }
              },
              {
                "coin": {
                  "4": 100
                }
              }
            ],
            "cost": [],
            "mayRaid": false
          }
        ]
      }
    }
  ]
}
```

### Open Boss Chest

```json
{
  "session": null,
  "calls": [
    {
      "name": "stashClient",
      "ident": "group_0_body",
      "args": {
        "data": [
          {
            "type": ".client.window.open",
            "params": {
              "windowName": "game.mechanics.boss.popup::BossChestPopup",
              "prevWindowName": "bossMap",
              "prevActionName": "open",
              "timestamp": 1529050168
            }
          }
        ]
      }
    },
    {
      "name": "bossOpenChest",
      "ident": "group_1_body",
      "args": {
        "starmoney": 0,
        "bossId": 12,
        "amount": 1
      }
    }
  ]
}
```

#### Response

```json
{
  "date": 1529050170.7232821,
  "results": [
    {
      "ident": "group_0_body",
      "result": {
        "response": [
          true
        ]
      }
    },
    {
      "ident": "group_1_body",
      "result": {
        "response": {
          "rewards": {
            "free": [
              {
                "coin": {
                  "4": 100
                }
              }
            ],
            "payed": []
          },
          "boss": {
            "id": 12,
            "bossLevel": 14,
            "chestNum": 2,
            "chestId": 2,
            "lastChestReward": {
              "coin": {
                "4": 100
              }
            },
            "chests": [
              {
                "coin": {
                  "8": 50
                }
              },
              {
                "coin": {
                  "4": 100
                }
              }
            ],
            "cost": {
              "starmoney": "90"
            },
            "mayRaid": false
          }
        },
        "quests": [
          {
            "id": 10020,
            "state": 1,
            "progress": 1,
            "reward": {
              "gold": 5000,
              "experience": 50
            }
          }
        ]
      }
    }
  ]
}
```