# Send Challenge

```json
{
  "calls": [
    {
      "args": {
        "chatType": "clan",
        "heroes": [
          13
        ],
        "text": "",
        "type": "hero"
      },
      "ident": "body",
      "name": "chatSendChallenge"
    }
  ],
  "session": null
}
```

# Read Chat

```json
{
  "calls": [
    {
      "args": {
        "chatType": "clan"
      },
      "ident": "body",
      "name": "chatGetAll"
    }
  ],
  "session": null
}
```

## Response

```json
{
  "date": 1518041864.6650901,
  "results": [
    {
      "ident": "body",
      "result": {
        "response": {
          "chat": [
            {
              "ctime": "1518041336",
              "data": {
                "challengeId": 9561065,
                "enemyId": "833061",
                "ids": [
                  "833061"
                ],
                "replayId": "1518041336193108069",
                "text": " "
              },
              "id": "9561077",
              "messageType": "replay",
              "userId": "833061"
            },
            {
              "ctime": "1518041270",
              "data": {
                "heroes": [
                  {
                    "color": 7,
                    "id": 13,
                    "level": 58,
                    "star": 4
                  }
                ],
                "ids": [],
                "manual": false,
                "power": 11764,
                "text": " ",
                "type": "hero"
              },
              "id": "9561065",
              "messageType": "challenge",
              "userId": "833061"
            },
            {
              "ctime": "1517939590",
              "data": {
                "ids": [],
                "text": "Добейте уже что ли. )"
              },
              "id": "9518631",
              "messageType": "text",
              "userId": "833061"
            }
          ],
          "users": {
            "833061": {
              "accountId": "209336881",
              "avatarId": "26",
              "clanIcon": {
                "flagColor1": 0,
                "flagColor2": 7,
                "flagShape": 1,
                "iconColor": 19,
                "iconShape": 2
              },
              "clanId": "7147",
              "clanRole": "2",
              "clanTitle": "Космос",
              "frameId": null,
              "id": "833061",
              "isChatModerator": false,
              "lastLoginTime": "1518038806",
              "level": "58",
              "name": "Лузер",
              "serverId": "10"
            }
          }
        }
      }
    }
  ]
}
```

# Accept Challenge

```json
{
  "calls": [
    {
      "args": {
        "heroes": [
          13
        ],
        "messageId": 9561065
      },
      "ident": "body",
      "name": "chatAcceptChallenge"
    }
  ],
  "session": null
}
```

## Response

```json
{
  "date": 1518041336.200655,
  "results": [
    {
      "ident": "body",
      "result": {
        "response": {
          "battle": {
            "attackers": {
              "13": {
                "agility": 551,
                "armor": 400,
                "artifacts": [
                  {
                    "level": 9,
                    "star": 2
                  },
                  {
                    "level": 6,
                    "star": 1
                  },
                  {
                    "level": 7,
                    "star": 1
                  }
                ],
                "color": 7,
                "currentSkin": 0,
                "hp": 6300,
                "id": 13,
                "intelligence": 844,
                "level": 58,
                "magicPenetration": 365,
                "magicPower": 1527,
                "magicResist": 447,
                "physicalAttack": 50,
                "power": 11764,
                "runes": [
                  0,
                  0,
                  0,
                  0,
                  0
                ],
                "skills": {
                  "62": 58,
                  "63": 58,
                  "64": 58,
                  "65": 58
                },
                "skin": 0,
                "skins": {
                  "13": 5
                },
                "slots": {
                  "1": 0,
                  "2": 0,
                  "3": 0,
                  "4": 0
                },
                "star": 4,
                "strength": 556,
                "titanCoinsSpent": null,
                "titanGiftLevel": 0,
                "xp": 135232
              }
            },
            "defenders": [
              {
                "13": {
                  "agility": 551,
                  "armor": 400,
                  "artifacts": [
                    {
                      "level": 9,
                      "star": 2
                    },
                    {
                      "level": 6,
                      "star": 1
                    },
                    {
                      "level": 7,
                      "star": 1
                    }
                  ],
                  "color": 7,
                  "currentSkin": 0,
                  "hp": 6300,
                  "id": 13,
                  "intelligence": 844,
                  "level": 58,
                  "magicPenetration": 365,
                  "magicPower": 1527,
                  "magicResist": 447,
                  "physicalAttack": 50,
                  "power": 11764,
                  "runes": [
                    0,
                    0,
                    0,
                    0,
                    0
                  ],
                  "skills": {
                    "62": 58,
                    "63": 58,
                    "64": 58,
                    "65": 58
                  },
                  "skin": 0,
                  "skins": {
                    "13": 5
                  },
                  "slots": {
                    "1": 0,
                    "2": 0,
                    "3": 0,
                    "4": 0
                  },
                  "star": 4,
                  "strength": 556,
                  "titanCoinsSpent": null,
                  "titanGiftLevel": 0,
                  "xp": 135232
                }
              }
            ],
            "effects": [],
            "endTime": 1518041336,
            "id": "1518041336193108069",
            "progress": [],
            "result": {
              "serverVersion": 124
            },
            "reward": [],
            "seed": 1935744339,
            "startTime": 1518041336,
            "type": "challenge",
            "typeId": "833061",
            "userId": "833061"
          }
        }
      }
    }
  ]
}
```