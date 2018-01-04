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