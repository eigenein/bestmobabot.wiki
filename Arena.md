### Request

```json
{
  "session": null,
  "calls": [
    {
      "name": "stashClient",
      "args": {
        "data": [
          {
            "params": {
              "windowName": "arena",
              "prevActionName": ".client.button.click",
              "prevWindowName": "global",
              "timestamp": 1515104626,
              "prevButtonName": "arena"
            },
            "type": ".client.window.close"
          }
        ]
      },
      "ident": "group_0_body"
    },
    {
      "name": "arenaFindEnemies",
      "args": {},
      "ident": "group_1_body"
    }
  ]
}
```

### Response

```json
{
  "date": 1515104629.6813481,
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
        "response": [
          {
            "userId": "973100",
            "place": "7670",
            "heroes": [
              {
                "id": 7,
                "level": 42,
                "color": 4,
                "star": 2
              },
              {
                "id": 20,
                "level": 40,
                "color": 5,
                "star": 1
              },
              {
                "id": 12,
                "level": 40,
                "color": 4,
                "star": 2
              },
              {
                "id": 2,
                "level": 42,
                "color": 5,
                "star": 1
              },
              {
                "id": 4,
                "level": 40,
                "color": 6,
                "star": 2
              }
            ],
            "power": "20904",
            "user": {
              "id": "973100",
              "accountId": "387253524",
              "name": "\u0421\u0430\u0448\u0430",
              "lastLoginTime": "1503683338",
              "serverId": "10",
              "level": "44",
              "clanId": null,
              "clanRole": null,
              "avatarId": "25",
              "isChatModerator": false,
              "frameId": 0,
              "isWarrior": false
            }
          },
          {
            "userId": "1124546",
            "place": "8976",
            "heroes": [
              {
                "id": 7,
                "level": 40,
                "color": 5,
                "star": 2
              },
              {
                "id": 20,
                "level": 40,
                "color": 5,
                "star": 2
              },
              {
                "id": 15,
                "level": 40,
                "color": 5,
                "star": 2
              },
              {
                "id": 2,
                "level": 40,
                "color": 3,
                "star": 1
              },
              {
                "id": 4,
                "level": 40,
                "color": 4,
                "star": 2
              }
            ],
            "power": "21909",
            "user": {
              "id": "1124546",
              "accountId": "342917681",
              "name": "\u043a\u043e\u0441\u0442\u0435\u0434\u0440\u043e\u0431\u0438\u043b\u043a\u0430",
              "lastLoginTime": "1514739371",
              "serverId": "10",
              "level": "40",
              "clanId": "20634",
              "clanRole": "2",
              "avatarId": "26",
              "isChatModerator": false,
              "frameId": null,
              "isWarrior": {
                "1124546": false
              },
              "clanTitle": "\u041b\u0435\u043f\u0440\u0438\u043a\u043e\u043d",
              "clanIcon": {
                "flagColor1": 0,
                "flagColor2": 3,
                "flagShape": 14,
                "iconColor": 2,
                "iconShape": 24
              }
            }
          },
          {
            "userId": "865731",
            "place": "9546",
            "heroes": [
              {
                "id": 20,
                "level": 40,
                "color": 4,
                "star": 2
              },
              {
                "id": 14,
                "level": 40,
                "color": 4,
                "star": 2
              },
              {
                "id": 2,
                "level": 40,
                "color": 4,
                "star": 1
              },
              {
                "id": 4,
                "level": 40,
                "color": 4,
                "star": 2
              },
              {
                "id": 1,
                "level": 40,
                "color": 4,
                "star": 2
              }
            ],
            "power": "18921",
            "user": {
              "id": "865731",
              "accountId": "49741646",
              "name": "\u0412\u043b\u0430\u0434",
              "lastLoginTime": "1486907945",
              "serverId": "10",
              "level": "42",
              "clanId": null,
              "clanRole": null,
              "avatarId": "25",
              "isChatModerator": false,
              "frameId": 0,
              "isWarrior": false
            }
          }
        ]
      }
    }
  ]
}
```

### Request

```json
{
  "session": null,
  "calls": [
    {
      "name": "arenaAttack",
      "args": {
        "userId": 1117254,
        "heroes": [
          4,
          2,
          12,
          15,
          7
        ]
      },
      "ident": "body"
    }
  ]
}
```

### Response

```json
{
  "date": 1515105217.8579731,
  "results": [
    {
      "ident": "body",
      "result": {
        "response": {
          "battles": [
            {
              "userId": "829373",
              "typeId": "1117254",
              "attackers": {
                "4": {
                  "id": 4,
                  "xp": 10252,
                  "level": 35,
                  "color": 3,
                  "slots": [
                    0,
                    0,
                    0,
                    0,
                    0
                  ],
                  "skills": {
                    "17": 33,
                    "18": 11
                  },
                  "power": 2960,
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
                  "physicalAttack": 105,
                  "agility": 160,
                  "strength": 268,
                  "intelligence": 200,
                  "hp": 2740,
                  "magicResist": 125,
                  "magicPower": 25,
                  "armor": 125,
                  "skin": 0
                },
                "2": {
                  "id": 2,
                  "xp": 10137,
                  "level": 35,
                  "color": 5,
                  "slots": {
                    "1": 0,
                    "4": 0,
                    "2": 0
                  },
                  "skills": {
                    "7": 32,
                    "8": 22,
                    "9": 21
                  },
                  "power": 3653,
                  "star": 1,
                  "runes": [
                    80,
                    0,
                    0,
                    0,
                    0
                  ],
                  "skins": [],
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
                      "star": 1
                    },
                    {
                      "level": 1,
                      "star": 1
                    },
                    {
                      "level": 1,
                      "star": 0
                    }
                  ],
                  "physicalAttack": 355,
                  "agility": 127,
                  "strength": 256,
                  "intelligence": 132,
                  "hp": 2505,
                  "physicalCritChance": 30,
                  "magicResist": 4,
                  "armor": 571,
                  "skin": 0
                },
                "12": {
                  "id": 12,
                  "xp": 10252,
                  "level": 35,
                  "color": 4,
                  "slots": {
                    "3": 0,
                    "1": 0,
                    "0": 0
                  },
                  "skills": {
                    "57": 35,
                    "58": 32,
                    "59": 23
                  },
                  "power": 4127,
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
                      "star": 1
                    },
                    {
                      "level": 1,
                      "star": 0
                    },
                    {
                      "level": 1,
                      "star": 1
                    }
                  ],
                  "physicalAttack": 236,
                  "agility": 311,
                  "strength": 168,
                  "intelligence": 215,
                  "hp": 1585,
                  "magicResist": 92,
                  "magicPower": 175,
                  "armor": 50,
                  "skin": 0
                },
                "15": {
                  "id": 15,
                  "xp": 10252,
                  "level": 35,
                  "color": 5,
                  "slots": {
                    "0": 0,
                    "2": 0
                  },
                  "skills": {
                    "72": 33,
                    "73": 33,
                    "74": 33
                  },
                  "power": 4718,
                  "star": 2,
                  "runes": [
                    100,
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
                      "star": 1
                    },
                    {
                      "level": 10,
                      "star": 1
                    },
                    {
                      "level": 3,
                      "star": 1
                    }
                  ],
                  "physicalAttack": 421,
                  "agility": 365,
                  "strength": 207,
                  "intelligence": 212,
                  "hp": 1700,
                  "physicalCritChance": 59,
                  "magicResist": 142,
                  "skin": 0
                },
                "7": {
                  "id": 7,
                  "xp": 10252,
                  "level": 35,
                  "color": 4,
                  "slots": {
                    "0": 0,
                    "5": 0,
                    "2": 0,
                    "1": 0
                  },
                  "skills": {
                    "32": 33,
                    "33": 33,
                    "34": 23
                  },
                  "power": 4048,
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
                  "physicalAttack": 50,
                  "agility": 158,
                  "strength": 163,
                  "intelligence": 325,
                  "hp": 2085,
                  "magicResist": 125,
                  "magicPower": 425,
                  "armor": 150,
                  "skin": 0
                }
              },
              "defenders": [
                {
                  "7": {
                    "id": 7,
                    "xp": 10094,
                    "level": 34,
                    "color": 4,
                    "slots": {
                      "4": 0
                    },
                    "skills": {
                      "32": 11,
                      "33": 12,
                      "34": 28
                    },
                    "power": 3144,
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
                    "physicalAttack": 50,
                    "agility": 154,
                    "strength": 159,
                    "intelligence": 308,
                    "hp": 2585,
                    "magicResist": 125,
                    "magicPower": 275,
                    "armor": 100,
                    "skin": 0
                  },
                  "20": {
                    "id": 20,
                    "xp": 10094,
                    "level": 34,
                    "color": 4,
                    "slots": [
                      0,
                      0
                    ],
                    "skills": {
                      "97": 21,
                      "98": 20,
                      "99": 23
                    },
                    "power": 3499,
                    "star": 2,
                    "runes": [
                      0,
                      0,
                      0,
                      0,
                      0
                    ],
                    "skins": {
                      "20": 5
                    },
                    "currentSkin": 20,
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
                    "physicalAttack": 304,
                    "agility": 301,
                    "strength": 158,
                    "intelligence": 197,
                    "hp": 700,
                    "physicalCritChance": 15,
                    "magicResist": 100,
                    "armorPenetration": 50,
                    "armor": 100,
                    "skin": 20
                  },
                  "6": {
                    "id": 6,
                    "xp": 10094,
                    "level": 34,
                    "color": 4,
                    "slots": {
                      "3": 0,
                      "1": 0,
                      "2": 0
                    },
                    "skills": {
                      "27": 21,
                      "28": 18,
                      "29": 29
                    },
                    "power": 3220,
                    "star": 1,
                    "runes": [
                      100,
                      100,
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
                    "physicalAttack": 78,
                    "agility": 130,
                    "strength": 140,
                    "intelligence": 240,
                    "hp": 1585,
                    "magicResist": 125,
                    "magicPower": 349,
                    "armor": 166,
                    "skin": 0
                  },
                  "15": {
                    "id": 15,
                    "xp": 10094,
                    "level": 34,
                    "color": 4,
                    "slots": {
                      "1": 0,
                      "3": 0,
                      "0": 0
                    },
                    "skills": {
                      "72": 20,
                      "73": 16,
                      "74": 32
                    },
                    "power": 3903,
                    "star": 2,
                    "runes": [
                      1690,
                      310,
                      0,
                      0,
                      0
                    ],
                    "skins": {
                      "15": 2
                    },
                    "currentSkin": 15,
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
                    "physicalAttack": 469,
                    "agility": 323,
                    "strength": 200,
                    "intelligence": 205,
                    "hp": 2250,
                    "physicalCritChance": 15,
                    "magicResist": 100,
                    "skin": 15
                  },
                  "4": {
                    "id": 4,
                    "xp": 10094,
                    "level": 34,
                    "color": 4,
                    "slots": {
                      "0": 0,
                      "4": 0,
                      "1": 0
                    },
                    "skills": {
                      "17": 18,
                      "18": 19,
                      "19": 30
                    },
                    "power": 3608,
                    "star": 2,
                    "runes": [
                      150,
                      100,
                      0,
                      0,
                      0
                    ],
                    "skins": {
                      "4": 1
                    },
                    "currentSkin": 4,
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
                    "physicalAttack": 105,
                    "agility": 158,
                    "strength": 276,
                    "intelligence": 197,
                    "hp": 3740,
                    "magicResist": 175,
                    "magicPower": 61,
                    "armor": 299,
                    "skin": 4
                  }
                }
              ],
              "effects": [],
              "reward": [],
              "startTime": 1515105217,
              "seed": 2959563554,
              "type": "arena",
              "id": "1515105217826250703",
              "progress": [],
              "result": {
                "win": true,
                "stars": 2,
                "serverVersion": 123,
                "oldPlace": "9812",
                "newPlace": "9700"
              },
              "endTime": 1515105217
            }
          ],
          "win": true,
          "state": {
            "userId": "829373",
            "arenaPlace": "9700",
            "arenaHeroes": [
              {
                "id": 7,
                "level": 35,
                "color": 4,
                "star": 2
              },
              {
                "id": 18,
                "level": 34,
                "color": 3,
                "star": 1
              },
              {
                "id": 12,
                "level": 35,
                "color": 4,
                "star": 2
              },
              {
                "id": 2,
                "level": 35,
                "color": 5,
                "star": 1
              },
              {
                "id": 4,
                "level": 35,
                "color": 3,
                "star": 2
              }
            ],
            "grandPlace": null,
            "grandHeroes": [],
            "grandCoin": "0",
            "grandCoinTime": null,
            "arenaPower": "17331",
            "grandPower": "0",
            "battles": 30,
            "wins": 21
          },
          "enemies": [
            {
              "userId": "945188",
              "place": "7531",
              "heroes": [
                {
                  "id": 20,
                  "level": 43,
                  "color": 4,
                  "star": 2
                },
                {
                  "id": 8,
                  "level": 43,
                  "color": 4,
                  "star": 2
                },
                {
                  "id": 15,
                  "level": 44,
                  "color": 5,
                  "star": 2
                },
                {
                  "id": 38,
                  "level": 40,
                  "color": 5,
                  "star": 2
                },
                {
                  "id": 2,
                  "level": 50,
                  "color": 7,
                  "star": 2
                }
              ],
              "power": "26237",
              "user": {
                "id": "945188",
                "accountId": "295733973",
                "name": "\u041c\u0438\u0448\u0430",
                "lastLoginTime": "1511615892",
                "serverId": "10",
                "level": "50",
                "clanId": "8435",
                "clanRole": "2",
                "avatarId": "27",
                "isChatModerator": false,
                "frameId": 1,
                "isWarrior": {
                  "945188": false
                },
                "clanTitle": "ArKoNa",
                "clanIcon": {
                  "flagColor1": 1,
                  "flagColor2": 0,
                  "flagShape": 3,
                  "iconColor": 18,
                  "iconShape": 23
                }
              }
            },
            {
              "userId": "971511",
              "place": "8828",
              "heroes": [
                {
                  "id": 7,
                  "level": 40,
                  "color": 5,
                  "star": 2
                },
                {
                  "id": 8,
                  "level": 38,
                  "color": 3,
                  "star": 2
                },
                {
                  "id": 15,
                  "level": 39,
                  "color": 4,
                  "star": 2
                },
                {
                  "id": 2,
                  "level": 39,
                  "color": 4,
                  "star": 1
                },
                {
                  "id": 4,
                  "level": 39,
                  "color": 4,
                  "star": 2
                }
              ],
              "power": "19436",
              "user": {
                "id": "971511",
                "accountId": "27948901",
                "name": "GOblin",
                "lastLoginTime": "1479497536",
                "serverId": "10",
                "level": "40",
                "clanId": null,
                "clanRole": null,
                "avatarId": "6",
                "isChatModerator": false,
                "frameId": 0,
                "isWarrior": false
              }
            },
            {
              "userId": "941474",
              "place": "9591",
              "heroes": [
                {
                  "id": 7,
                  "level": 35,
                  "color": 4,
                  "star": 2
                },
                {
                  "id": 8,
                  "level": 35,
                  "color": 4,
                  "star": 2
                },
                {
                  "id": 12,
                  "level": 35,
                  "color": 4,
                  "star": 3
                },
                {
                  "id": 2,
                  "level": 35,
                  "color": 5,
                  "star": 1
                },
                {
                  "id": 1,
                  "level": 35,
                  "color": 3,
                  "star": 1
                }
              ],
              "power": "18944",
              "user": {
                "id": "941474",
                "accountId": "212778872",
                "name": "SeKs MoPeD",
                "lastLoginTime": "1479390282",
                "serverId": "10",
                "level": "36",
                "clanId": null,
                "clanRole": null,
                "avatarId": "26",
                "isChatModerator": false,
                "frameId": 0,
                "isWarrior": false
              }
            }
          ]
        },
        "quests": [
          {
            "id": 10004,
            "state": 1,
            "progress": 1,
            "reward": {
              "experience": 90,
              "gold": 6400
            }
          },
          {
            "id": 21909,
            "state": 2,
            "progress": 1,
            "reward": {
              "coin": {
                "17": "10"
              }
            }
          },
          {
            "id": 21910,
            "state": 1,
            "progress": 1,
            "reward": {
              "coin": {
                "17": "50"
              }
            }
          },
          {
            "id": 21911,
            "state": 1,
            "progress": 1,
            "reward": {
              "coin": {
                "17": "100"
              }
            }
          }
        ]
      }
    }
  ]
}
```