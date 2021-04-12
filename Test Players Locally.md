- [Introduction](#introduction)
- [Testing With Postman](#testing-with-postman)
  - [Test *getReady* API Endpoint](#test-getready-api-endpoint)
  - [Test *getShots* API Endpoint](#test-getshots-api-endpoint)
- [Testing With .NET Tool](#testing-with-net-tool)
- [Testing With Docker Container](#testing-with-docker-container)

## Introduction

It is a good idea to test your player locally before registering it on the *Battleship Coding Contest* website.

As players are just web APIs, you can use any web API client or your choice to test it. You can use any web API client of your choice. Good, free options are e.g.:

- [*Postman*](https://www.postman.com/)
- [*REST Client* extension for *Visual Studio Code*](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)
- [*Insomnia*](https://insomnia.rest/)

In this article we are going to use [*Postman*](https://www.postman.com/).

The second option is to use the *Battleship Coding Contest Runner*. It is a tool written in .NET. If you have the .NET 5 SDK installed, you can get it from NuGet and use it directly. If you do not have the .NET SDK, you can use the corresponding Docker image. In this article we describe both approaches.

## Testing With Postman

In the following example we assume that your player runs with a development SSL certificate (*https*) on *localhost* on port 5001. Adjust protocol, host name and port appropriately so that they fit your development environment.

### Test *getReady* API Endpoint

First, let us test the `getReady` API endpoint of our player. It is used to inform a player that a tournament with game requests is coming up.

```txt
GET https://localhost:5001/api/jacksparrow/getReady
```

The request would like this in *Postman*:

![*getReady* in *Postman*](images/postman-getReady.png)

Note that the player correctly returned [HTTP status code 200](https://http.cat/200).

### Test *getShots* API Endpoint

Next, let us test the `getShots` API endpoint.

```txt
POST https://localhost:5001/api/jacksparrow/getShots
Content-Type: application/json

[
    {
        "gameId": "78e66143-c931-477d-a84f-84e8fb402de2",
        "lastShot": "A1",
        "board": "        W                     H                                       H         WWWW                "
    }
]
```

In *Postman*, the request would look like this:

![*getShots* ins *Postman*](images/postman-getShots.png)

## Testing With .NET Tool

We provide a *Battleship Coding Contest* (BSCC) runner with which you can execute the API operations *getReady* and *getShots* locally. It has been implemented in .NET and published on NuGet as a [*global tool*](https://docs.microsoft.com/en-us/dotnet/core/tools/global-tools). The name of the NuGet package is [*NBattleshipCodingContest.Runner*](https://www.nuget.org/packages/NBattleshipCodingContest.Runner/). If you do not have .NET installed, use the corresponding Docker image as described further below.

Install the global tool using the following command (please check on [NuGet](https://www.nuget.org/packages/NBattleshipCodingContest.Runner/) for the latest available version).

```txt
dotnet tool install --global NBattleshipCodingContest.Runner --version 0.3.0-alpha
```

Once you have installed the tool, you can start the runner using the `bscc` command:

![Run the *bscc* tool](images/bscc-tool.png)

Use the `bscc --help` command to see all available commands. If you want to learn more about the available commands, run `bscc <command> --help` (e.g. `bscc test --help`).

Two options of the *bscc* tool are particularly important:

| Argument  | Abbreviation | Description                                                        |
| --------- | ------------ | ------------------------------------------------------------------ |
| --api-url | -a           | Web API URL of your player (default: *http://localhost:7071/api/*) |
| --api-key | -k           | Required API key (default: None)                                   |

## Testing With Docker Container

You can use the BSCC *Battleship Coding Contest* (BSCC) runner using Docker. The name of the corresponding Docker image is [*rstropek/bscc-runner*](https://hub.docker.com/repository/docker/rstropek/bscc-runner).

Here is an example how you would call the *getReady* endpoint using Docker:

```txt
docker run --rm rstropek/bscc-runner test -a http://host.docker.internal:7071/api
```

The *--rm* option will delete the container automatically once the tool has completed its job. Note that the statement uses the *-a* (web API URL) option to specify [*host.docker.internal*](https://docs.docker.com/docker-for-windows/networking/#use-cases-and-workarounds) as the host name. It refers to the host on which Docker runs, which is typically *localhost* if you run Docker on your development machine.

![Run the *bscc* tool in a Docker container](images/bscc-container.png)

The command line options of the BSCC runner in the Docker container as the same as for the .NET tool described above.
