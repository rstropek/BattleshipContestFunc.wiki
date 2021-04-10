- [Introduction](#introduction)
- [Create Project](#create-project)
- [Configure Debugging](#configure-debugging)
- [Add NuGet Package](#add-nuget-package)
- [Create Player API](#create-player-api)
- [Test Our Player](#test-our-player)
  - [Start Debugging](#start-debugging)
  - [Test *getReady* API Endpoint](#test-getready-api-endpoint)
  - [Test *getShots* API Endpoint](#test-getshots-api-endpoint)
- [Enhance The Player](#enhance-the-player)
- [Next Steps](#next-steps)

## Introduction

Computer players for the *Battleship Coding Contest* are technically web APIs that adhere to the *Battleship Coding Contest Player API* (for details see [*Open API Specification* for the API](https://app.swaggerhub.com/apis/rstropek/BattleshipCodingContestPlayer/0.1). This document describes how to build such a computer player using ASP.NET Core 5.

**Note:** This tutorial is based on the latest version of *Visual Studio 2019*. If you use an older version of Visual Studio, the *Create Project* wizard might look slightly different.

## Create Project

Our first step is creating a new ASP.NET Core 5 project. For that, start *Visual Studio 2019* and choose *File/New Project...*.

The first step in the *New Project* wizard is selecting the project type. Choose *ASP.NET Core Web API*.

![Create ASP.NET Core 5 Web API project in Visual Studio 2019](images/vs2019-create-web-api.png)

Next, choose a project name and location.

![Choose project name and location](images/vs2019-configure-web-api.png)

When asked for additional information, please specify the following project configuration option values:

![Project configuration option values](images/vs2019-web-api-additional-settings.png)

Visual Studio generates a demo API that we do not need. Therefore, delete two of the auto-generated files: *WeatherForecast.cs* and *Controllers/WeatherForecastController.cs*.

![Delete auto-generated demo code](images/vs2019-delete-demo-code.png)

## Configure Debugging

Of course, we want to be able to debug our player. For that, switch from debugging in *Internet Information Server Express* (*IIS Express*) to debugging in the console.

![Switch to debugging in the console](images/vs2019-run-in-console.png)

Our player does not have its own user interface. Therefore, uncheck the *Launch browser* option in the debugging properties.

![Open debug settings](images/vs2019-debug-properties.png)

![Disable opening of web browser when debugging](images/vs2019-no-launch-in-browser.png)

## Add NuGet Package

We have created a NuGet package (=helper library) for building computer players in C#. Start the *NuGet Package Manager* to add it.

![Start *NuGet Package Manager*](images/vs2019-manage-nuget.png)

Look for the NuGet package [*NBattleshipCodingContest.Logic*](https://www.nuget.org/packages/NBattleshipCodingContest.Logic/) and install the latest available version.

![Install NuGet package](images/vs2019-add-logic-nuget.png)

## Create Player API

Now we are ready to build our player's API. Create a new API controller in the *Controllers* folder.

![Create API controller for player](images/vs2019-create-player-controller.png)

Create an empty API controller.

![Create empty API controller](images/vs2019-empty-api.png)

Next, you have to choose's your player's controller name.

![Choose your player's controller name](images/vs2019-player-name.png)

Here is the code for a simple player shooting sequentially on one square after the other. Make yourself familiar with the code. It contains lots of comments to make sure you understand what's going on.

```cs
using Microsoft.AspNetCore.Mvc;
using NBattleshipCodingContest.Logic;

namespace BsccDemoPlayer.Controllers
{
    /// <summary>
    /// Represents a request to your player to calculate the next shot on a board
    /// </summary>
    /// <remarks>
    /// <code>LastShot</code> contains the last shot your player did. It will be <code>null</code>
    /// for the first shot request of a game. <code>Board</code> contains the content of the board.
    /// </remarks>
    public record ShotRequest(BoardIndex? LastShot, BoardContent Board);

    [Route("api/[controller]")]
    [ApiController]
    public class JackSparrowController : ControllerBase
    {
        /// <summary>
        /// Get player ready
        /// </summary>
        /// <returns>OK</returns>
        [HttpGet("getReady")]
        public ActionResult GetReady() => Ok();

        /// <summary>
        /// Calculates the next shots for the given boards.
        /// </summary>
        /// <param name="shotRequests">Shot requests</param>
        /// <returns>Shots</returns>
        /// <remarks>
        /// Your player has to play multiple simultaneous games. So you player receives
        /// multiple shot requests for multiple games running in parallel. Therefore, your
        /// player must calculate a shot for each shot request in <paramref name="shotRequests"/>.
        /// </remarks>
        [HttpPost("getShots")]
        public ActionResult<BoardIndex[]> GetShots([FromBody] ShotRequest[] shotRequests)
        {
            // Create a helper variable that will receive our calculated
            // shots for each shot request.
            var shots = new BoardIndex[shotRequests.Length];

            // Loop over all shot requests
            for(var i = 0; i < shotRequests.Length; i++)
            {
                // Get the current shot request
                var shotRequest = shotRequests[i];

                // If there has not been a previous shot, shoot on A1.
                // Otherwise, shoot on the next square. To calculate the next square,
                // we can use a helper function of `BoardIndex`.
                if (shotRequest.LastShot == null) shots[i] = "A1";
                else shots[i] = shotRequest.LastShot.Value.Next();
            }

            return shots;
        }
    }
}
```

## Test Our Player

### Start Debugging

Run the player in your debugger by pressing *F5* or hitting the green *Play* button.

![Start debugging](images/vs2019-start-debugging.png)

### Test *getReady* API Endpoint

It is a good idea to test your player locally before registering it on the *Battleship Coding Contest* website. You can use any web API client of your choice. Good, free options are e.g.:

* [*Postman*](https://www.postman.com/)
* [*REST Client* extension for *Visual Studio Code*](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)
* [*Insomnia*](https://insomnia.rest/)

First, let us test the `getReady` API endpoint of our player. It is used to inform a player that a tournament with game requests is coming up.

```txt
GET https://localhost:5001/api/jacksparrow/getReady
```

Let's take *Postman* as an example. The request would like this:

![*getReady* in *Postman*](images/postman-getReady.png)

### Test *getShots* API Endpoint

Next, let us test the `getShots` API endpoint.

```txt
POST https://localhost:5001/api/jacksparrow/getShots
Content-Type: application/json

[
    {
        "lastShot": "A1",
        "board": "        W                     H                                       H         WWWW                "
    }
]
```

In *Postman*, the request would look like this:

![*getShots* ins *Postman*](images/postman-getShots.png)

## Enhance The Player

Now it is up to you! Work on your player's algorithm. Test your player with your API client of choice. Use the [debugger of *Visual Studio 2019*](https://docs.microsoft.com/en-us/visualstudio/get-started/csharp/tutorial-debugger) to find bugs.

Here is a very useful tips for debugging your player: You will frequently need to look at game board data. The helper library can help you in such situations. You have to use Visual Studio's *Immediate Window* like this:

![Display game board in *Immediate Window*](images/vs2019-debugger-immediate-window.png)

## Next Steps

Now that you have created a player, your have to make it available for the *Battleship Coding Contest*. You have multiple options to do that:

* Deploy your player's web API to a server or a cloud environment that is accessible over the public internet.
* [[Running Players Locally]]
