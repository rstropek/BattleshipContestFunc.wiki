- [Introduction](#introduction)
- [Create Project](#create-project)
- [Add NuGet Package](#add-nuget-package)
- [Create Player API](#create-player-api)
- [Test Our Player](#test-our-player)
  - [Run Without Debugging](#run-without-debugging)
  - [Start Debugging](#start-debugging)
  - [Test *getReady* API Endpoint](#test-getready-api-endpoint)
  - [Test *getShots* API Endpoint](#test-getshots-api-endpoint)
- [Enhance The Player](#enhance-the-player)
- [Next Steps](#next-steps)

## Introduction

Computer players for the *Battleship Coding Contest* are technically web APIs. For a general description of the player web API see chapter [[Player Web API]]. This document describes how to build a computer player using [*Azure Functions*](https://docs.microsoft.com/en-us/azure/azure-functions/) and .NET 5.

**Note:** This tutorial is based on the latest version of *Visual Studio 2019* and the latest version of the [*Azure Functions Core Tools*](https://github.com/Azure/azure-functions-core-tools). Make sure to install or update both prerequisites before starting this tutorial.

Also note that .NET 5 support in Azure Functions has recently been added (read more [in the documentation](https://docs.microsoft.com/en-us/azure/azure-functions/dotnet-isolated-process-guide)). At the time of writing, there is one important limitation that you have to be aware of when using .NET 5 and Azure Functions to develop BSCC players: You **cannot debug using F5** directly in Visual Studio. You have to attach the debugger manually instead (for details see [documentation](https://github.com/Azure/azure-functions-dotnet-worker#attaching-the-debugger)).

## Create Project

Use the command `func new` in a new, empty folder to create a new Azure Function. When asked for *worker runtime*, select *dotnet (Isolated Process)*. When asked for *trigger type*, select *Http trigger*.

In just a few seconds you should have a basic Azure Function in the current folder. Open the *.csproj* file in Visual Studio 2019.

## Add NuGet Package

We have created a NuGet package (=helper library) for building computer players in C# (see also [[.NET Helper Library]]). Start the *NuGet Package Manager* to add it.

![Start *NuGet Package Manager*](images/vs2019-manage-nuget.png)

Look for the NuGet package [*NBattleshipCodingContest.Logic*](https://www.nuget.org/packages/NBattleshipCodingContest.Logic/) and install the latest available version.

![Install NuGet package](images/vs2019-add-logic-nuget.png)

## Create Player API

Now we are ready to build our player's API. Open the C# file for your Azure Functions player (in our case called *ServerlessJack.cs*). Here is the code for a simple player shooting sequentially on one square after the other. Make yourself familiar with the code. It contains lots of comments to make sure you understand what's going on.

```cs
using System.IO;
using System.Net;
using System.Text.Json;
using System.Threading.Tasks;
using Microsoft.Azure.Functions.Worker;
using Microsoft.Azure.Functions.Worker.Http;
using NBattleshipCodingContest.Logic;

namespace BsccDemoPlayerFunc
{
    public static class ServerlessJack
    {
        /// <summary>
        /// Get player ready
        /// </summary>
        [Function("GetReady")]
        public static HttpResponseData GetReady(
            [HttpTrigger(AuthorizationLevel.Function, "get", Route = "getReady")] HttpRequestData req)
        {
            // Nothing to do in *getReady*, just return success
            return req.CreateResponse(HttpStatusCode.OK);
        }

        /// <summary>
        /// Calculates the next shots for the given boards.
        /// </summary>
        /// <remarks>
        /// Your player has to play multiple simultaneous games. So you player receives
        /// multiple shot requests for multiple games running in parallel. Therefore, your
        /// player must calculate a shot for each shot request.
        /// </remarks>
        [Function("GetShots")]
        public static async Task<HttpResponseData> GetShots(
            [HttpTrigger(AuthorizationLevel.Function, "post", Route = "getShots")] HttpRequestData req)
        {
            // Deserialize the request body
            string bodyContent;
            using (var reader = new StreamReader(req.Body)) { bodyContent = await reader.ReadToEndAsync(); }
            var shotRequests = JsonSerializer.Deserialize<ShotRequest[]>(bodyContent);

            // Create a helper variable that will receive our calculated
            // shots for each shot request.
            var shots = new BoardIndex[shotRequests.Length];

            // Loop over all shot requests
            for (var i = 0; i < shotRequests.Length; i++)
            {
                // Get the current shot request
                var shotRequest = shotRequests[i];

                // If there has not been a previous shot, shoot on A1.
                // Otherwise, shoot on the next square. To calculate the next square,
                // we can use a helper function of `BoardIndex`.
                if (shotRequest.LastShot == null) shots[i] = "A1";
                else shots[i] = shotRequest.LastShot.Value.Next();
            }

            // Serialize the response and return it
            var response = req.CreateResponse();
            await response.WriteAsJsonAsync(shots);
            return response;
        }
    }
}
```

## Test Our Player

### Run Without Debugging

In a new console window, navigate to the folder where your Azure Functions player is stored. Run your player with the command `func host start`.

### Start Debugging

As mentioned before, you cannot start a debugging session from Visual Studio 2019 by pressing *F5* or hitting the green *Play* button (at least this wasn't possible at the time of writing). This feature will be added to newer versions of Visual Studio in the near future.

Instead, you have to start your player in the console with the command `func host start --dotnet-isolated-debug`. Core Tools will run targeting your worker and the process will stop with the following message:

```txt
Azure Functions .NET Worker (PID: <process id>) initialized in debug mode. Waiting for debugger to attach...
```

At this point, your worker process will be paused, waiting for the debugger to be attached. You can now use Visual Studio to [manually attach to the process](https://docs.microsoft.com/en-us/visualstudio/debugger/attach-to-running-processes-with-the-visual-studio-debugger?view=vs-2019#BKMK_Attach_to_a_running_process).

Once the debugger is attached, the process execution will resume and you will be able to debug.

### Test *getReady* API Endpoint

It is a good idea to test your player locally before registering it on the *Battleship Coding Contest* website. You can use any web API client of your choice. Good, free options are e.g.:

- [*Postman*](https://www.postman.com/)
- [*REST Client* extension for *Visual Studio Code*](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)
- [*Insomnia*](https://insomnia.rest/)

First, let us test the `getReady` API endpoint of our player. It is used to inform a player that a tournament with game requests is coming up.

```txt
GET http://localhost:7071/api/getReady
```

Let's take *Postman* as an example. The request would like this:

![*getReady* in *Postman*](images/postman-getReady-func.png)

### Test *getShots* API Endpoint

Next, let us test the `getShots` API endpoint.

```txt
POST http://localhost:7071/api/getShots
Content-Type: application/json

[
    {
        "lastShot": "A1",
        "board": "        W                     H                                       H         WWWW                "
    }
]
```

In *Postman*, the request would look like this:

![*getShots* ins *Postman*](images/postman-getShots-func.png)

## Enhance The Player

Now it is up to you! Work on your player's algorithm. Test your player with your API client of choice.

Here is a very useful tips for debugging your player: You will frequently need to look at game board data. The helper library can help you in such situations. You have to use Visual Studio's *Immediate Window* like this:

![Display game board in *Immediate Window*](images/vs2019-debugger-immediate-window.png)

## Next Steps

Now that you have created a player, your have to make it available for the *Battleship Coding Contest*. You have multiple options to do that:

- Deploy your player's web API to a server or a cloud environment that is accessible over the public internet.
- [[Running Players Locally]]
