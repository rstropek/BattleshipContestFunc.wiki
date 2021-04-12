- [Introduction](#introduction)
- [Player Web API Specification (aka Swagger)](#player-web-api-specification-aka-swagger)
- [The *getReady* Operation](#the-getready-operation)
- [The *getShots* Operation](#the-getshots-operation)

## Introduction

Technically, players for the *Battleship Coding Contest* are JSON-over-HTTP web APIs. The contest's runtime environment will call the players over the public Internet. Therefore, players need to be reachable from the public Internet. If you do not have a public server or cloud environment, don't worry, we got you covered (see [[Publishing Local Players]]).

The *Battleship Coding Contest* does **not** require a particular programming language, platform, or cloud environment. You can participate with any programming and runtime environment with which you can implement and run a web API as described below.

## Player Web API Specification (aka Swagger)

Computer players for the *Battleship Coding Contest* must adhere to the *Battleship Coding Contest Player API* (for details see [*Open API Specification* for the API](https://app.swaggerhub.com/apis/rstropek/BattleshipCodingContestPlayer/).

## The *getReady* Operation

The first API operation that players have to implement is the *getReady* operation. It is used to inform a player that a tournament (=series of games) is about to start. The player has to respond within max. 15 seconds with a success status code (200), otherwise the tournament will not start.

If you host your player in a serverless platform like [*Azure Functions*](https://docs.microsoft.com/en-us/azure/azure-functions/), this API operation with its relatively long timeout should protect you from performance problems because of [cold starts](https://docs.microsoft.com/en-us/azure/azure-functions/functions-scale#cold-start-behavior).

## The *getShots* Operation

During a tournament in the *Battleship Coding Contest*, multiple simultaneous games are played. A tournament consists of dozens or even hundreds of games. If each shot of each game would result in a separate HTTP request, a tournament would simply take too long.

Therefore, the *getShots* operation of your player has to calculate and return next shots for multiple, simultaneous games. The player has to respond within max. 3 seconds with a success status code (200). In case of an error, the current game is stopped and repeated. If a player causes too many errors in a tournament, the tournament is stopped.

Here is an example for a *getShot* request body. It contains requests for shots in two simultaneous games:

```txt
POST https://<your-player-url>/getShots
Content-Type: application/json

[
    {
        "gameId": "78e66143-c931-477d-a84f-84e8fb402de2",
        "lastShot": "I1",
        "board": "        W                     H                                       H         WWWW                "
    },
    {
        "gameId": "584145cd-9be8-4955-810c-3b9ed01a5643",
        "lastShot": "D1",
        "board": "   W        HH                             W              WWW                   WXXXW               "
    }
]
```

`lastShot` contains your previous shot in this game. `board` represents the board content as a 100 character (10 lines with 10 characters each) long string. Each character represents a square on the 10x10 battleship board. *W* stands for *Water*, *H* stands for *Hit Ship*, *X* stands for *Sunken Ship*, blank stands for *Unknown Content*.

The result of *getShots* has to be an array of the player's shots. Each shot's first letter represents the column (*A* for first column, *B* for second, etc.). The second letter represents the row (*1* for first row, *2* for second, etc.). The computer player has to return a shot location for each shot request in the request body. Therefore, the size of the array in the response body has to be identical to the size of the array in the request body. Here is a possible result for the request shown above:

```txt
["J1", "D2"]
```
