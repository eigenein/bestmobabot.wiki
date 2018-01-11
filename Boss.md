### Get Boss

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

#### Response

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

### Attack Boss

```json
{
  "calls": [
    {
      "name": "stashClient",
      "args": {
        "data": [
          {
            "type": ".client.window.open",
            "params": {
              "windowName": "team_gather:boss",
              "timestamp": 1515611705
            }
          }
        ]
      },
      "ident": "group_0_body"
    },
    {
      "name": "bossAttack",
      "args": {
        "heroes": [
          40,
          16,
          38,
          2,
          39
        ],
        "bossId": 3
      },
      "ident": "group_1_body"
    }
  ],
  "session": null
}
```

#### Response

```json
{
  "date": 1515611708.956866,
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
          "userId": "833061",
          "typeId": 44,
          "attackers": {
            "40": {
              "id": 40,
              "xp": 64594,
              "level": 50,
              "color": 6,
              "slots": {
                "2": 0,
                "4": 0,
                "1": 0,
                "3": 0
              },
              "skills": {
                "200": 11,
                "201": 10,
                "202": 21
              },
              "power": 4612,
              "star": 2,
              "runes": [
                0,
                0,
                0,
                0,
                0
              ],
              "skins": [],
              "currentSkin": 0,
              "titanGiftLevel": 0,
              "titanCoinsSpent": null,
              "artifacts": [
                {
                  "level": 1,
                  "star": 0
                },
                {
                  "level": 1,
                  "star": 0
                },
                {
                  "level": 1,
                  "star": 0
                }
              ],
              "physicalAttack": 606,
              "agility": 508,
              "strength": 287,
              "intelligence": 192,
              "hp": 3270,
              "dodge": 129,
              "magicResist": 167,
              "armor": 250,
              "skin": 0
            },
            "16": {
              "id": 16,
              "xp": 63802,
              "level": 50,
              "color": 4,
              "slots": {
                "0": 0,
                "4": 0,
                "5": 0,
                "1": 0,
                "2": 0
              },
              "skills": {
                "77": 21,
                "78": 21,
                "79": 21
              },
              "power": 4265,
              "star": 2,
              "runes": [
                0,
                0,
                0,
                0,
                0
              ],
              "skins": [],
              "currentSkin": 0,
              "titanGiftLevel": 0,
              "titanCoinsSpent": null,
              "artifacts": [
                {
                  "level": 4,
                  "star": 1
                },
                {
                  "level": 1,
                  "star": 0
                },
                {
                  "level": 1,
                  "star": 0
                }
              ],
              "physicalAttack": 201,
              "agility": 399,
              "strength": 278,
              "intelligence": 233,
              "hp": 2770,
              "dodge": 30,
              "magicResist": 175,
              "armor": 125,
              "skin": 0
            },
            "38": {
              "id": 38,
              "xp": 62844,
              "level": 50,
              "color": 3,
              "slots": [
                0,
                0,
                0
              ],
              "skills": {
                "190": 27,
                "191": 27
              },
              "power": 4625,
              "star": 3,
              "runes": [
                0,
                0,
                0,
                0,
                0
              ],
              "skins": [],
              "currentSkin": 0,
              "titanGiftLevel": 0,
              "titanCoinsSpent": null,
              "artifacts": [
                {
                  "level": 1,
                  "star": 0
                },
                {
                  "level": 4,
                  "star": 1
                },
                {
                  "level": 1,
                  "star": 0
                }
              ],
              "physicalAttack": 170,
              "agility": 563,
              "strength": 371,
              "intelligence": 266,
              "hp": 1470,
              "magicResist": 25,
              "armorPenetration": 13,
              "armor": 50,
              "skin": 0
            },
            "2": {
              "id": 2,
              "xp": 64441,
              "level": 50,
              "color": 7,
              "slots": {
                "0": 0,
                "2": 0,
                "3": 0
              },
              "skills": {
                "7": 48,
                "8": 48,
                "9": 48,
                "10": 44
              },
              "power": 7987,
              "star": 2,
              "runes": [
                210,
                210,
                0,
                0,
                0
              ],
              "skins": {
                "2": 3
              },
              "currentSkin": 2,
              "titanGiftLevel": 1,
              "titanCoinsSpent": {
                "consumable": {
                  "24": 250
                }
              },
              "artifacts": [
                {
                  "level": 6,
                  "star": 2
                },
                {
                  "level": 1,
                  "star": 0
                },
                {
                  "level": 1,
                  "star": 0
                }
              ],
              "physicalAttack": 678,
              "agility": 291,
              "strength": 494,
              "intelligence": 246,
              "hp": 3505,
              "lifesteal": 15,
              "physicalCritChance": 54,
              "armor": 745,
              "skin": 2
            },
            "39": {
              "id": 39,
              "xp": 64957,
              "level": 50,
              "color": 4,
              "slots": {
                "5": 0,
                "4": 0,
                "3": 0
              },
              "skills": {
                "195": 48,
                "196": 48,
                "197": 48
              },
              "power": 5816,
              "star": 2,
              "runes": [
                0,
                0,
                0,
                0,
                0
              ],
              "skins": {
                "52": 3
              },
              "currentSkin": 0,
              "titanGiftLevel": 1,
              "titanCoinsSpent": {
                "consumable": {
                  "24": 250
                }
              },
              "artifacts": [
                {
                  "level": 1,
                  "star": 0
                },
                {
                  "level": 1,
                  "star": 0
                },
                {
                  "level": 1,
                  "star": 0
                }
              ],
              "physicalAttack": 302,
              "agility": 170,
              "strength": 539,
              "intelligence": 170,
              "hp": 1855,
              "magicResist": 75,
              "armor": 325,
              "skin": 0
            }
          },
          "defenders": [
            {
              "1": {
                "id": 2000,
                "xp": 35295,
                "level": "45",
                "color": 6,
                "slots": [],
                "skills": {
                  "3001": "45",
                  "3002": "45"
                },
                "power": 270,
                "star": "3",
                "runes": [
                  0,
                  0,
                  0,
                  0,
                  0
                ],
                "skins": [],
                "currentSkin": 0,
                "titanGiftLevel": 0,
                "titanCoinsSpent": null,
                "artifacts": null,
                "physicalAttack": "802",
                "skin": 0,
                "magicResist": "0",
                "agility": "0",
                "magicPower": "721",
                "antidodge": "500",
                "anticrit": "500",
                "intelligence": "0",
                "magicPenetration": "240",
                "hp": "38474",
                "lifesteal": "0",
                "physicalCritChance": "0",
                "dodge": "0",
                "strength": "0",
                "armorPenetration": "240",
                "armor": "240"
              }
            }
          ],
          "effects": [],
          "reward": [],
          "startTime": 1515611708,
          "seed": 3327636648,
          "type": "boss_3"
        }
      }
    }
  ]
}
```

### End Battle

```json
{
  "calls": [
    {
      "name": "bossEndBattle",
      "args": {
        "progress": [
          {
            "seed": 3327636648,
            "v": 123,
            "defenders": {
              "heroes": {},
              "input": []
            },
            "b": 0,
            "attackers": {
              "heroes": {
                "40": {
                  "isDead": false,
                  "energy": 669,
                  "hp": 13712
                },
                "16": {
                  "isDead": false,
                  "energy": 1000,
                  "hp": 12276
                },
                "2": {
                  "isDead": false,
                  "energy": 674,
                  "hp": 22861
                },
                "38": {
                  "isDead": false,
                  "energy": 730,
                  "hp": 15774
                },
                "39": {
                  "isDead": false,
                  "energy": 732,
                  "hp": 17905
                }
              },
              "input": [
                "auto",
                0,
                0,
                "auto",
                28,
                2.8170000000000073
              ]
            }
          }
        ],
        "result": {
          "stars": 3,
          "win": true
        }
      },
      "ident": "body"
    },
    {
      "name": "bossGetCurrent",
      "args": {},
      "ident": "bossGetCurrent"
    }
  ],
  "session": null
}
```

#### Loose

```json
{"session":null,"calls":[{"name":"bossEndBattle","args":{"progress":[{"defenders":{"input":[],"heroes":{"1":{"isDead":false,"energy":800,"hp":25103}}},"attackers":{"input":["auto",0,0],"heroes":{}},"b":0,"seed":2963506312,"v":123}],"result":{"stars":0,"win":false}},"ident":"body"}]}
```

#### Response

```json
{
  "date": 1515611740.436105,
  "results": [
    {
      "ident": "body",
      "result": {
        "response": null,
        "quests": [
          {
            "id": 229,
            "state": 3,
            "progress": 45,
            "reward": {
              "coin": {
                "8": "25"
              },
              "gold": 7500
            }
          },
          {
            "id": 230,
            "state": 3,
            "progress": 45,
            "reward": {
              "coin": {
                "8": "30"
              },
              "gold": 9000
            }
          },
          {
            "id": 231,
            "state": 3,
            "progress": 45,
            "reward": {
              "coin": {
                "8": "35"
              },
              "gold": 10500
            }
          },
          {
            "id": 232,
            "state": 3,
            "progress": 45,
            "reward": {
              "coin": {
                "8": "40"
              },
              "gold": 12000
            }
          },
          {
            "id": 233,
            "state": 2,
            "progress": 45,
            "reward": {
              "coin": {
                "8": "45"
              },
              "gold": 13500
            }
          }
        ]
      }
    },
    {
      "ident": "bossGetCurrent",
      "result": {
        "response": [
          {
            "id": 3,
            "mapId": 44,
            "bossMapId": 45,
            "chestNum": 1,
            "chestid": 1,
            "lastChestReward": [],
            "chests": [
              {
                "coin": {
                  "4": 100
                }
              },
              {
                "fragmentHero": {
                  "28": 1
                }
              },
              {
                "coin": {
                  "8": 50
                }
              }
            ],
            "cost": []
          }
        ]
      }
    }
  ]
}
```

### Open Boss Chest

```json
{"calls":[{"name":"bossOpenChest","args":{"bossId":3},"ident":"body"}],"session":null}
```

#### Response

```json
{
  "date": 1515611852.6251309,
  "results": [
    {
      "ident": "body",
      "result": {
        "response": {
          "reward": {
            "coin": {
              "4": 100
            }
          },
          "boss": {
            "id": 3,
            "mapId": 44,
            "bossMapId": 45,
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
        },
        "quests": [
          {
            "id": 10020,
            "state": 2,
            "progress": 1,
            "reward": {
              "experience": 50,
              "gold": 5000
            }
          }
        ]
      }
    }
  ]
}
```