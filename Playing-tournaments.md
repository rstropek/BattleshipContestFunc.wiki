- [Registering Your User](#registering-your-user)
- [Add Player](#add-player)
  - [Web API Url](#web-api-url)
  - [Throttling](#throttling)
  - [API Key](#api-key)
- [Testing Players and Starting Tournaments](#testing-players-and-starting-tournaments)

## Registering Your User

Before you can let your players participate in the *Battleship Coding Contest*, you have to [register for the contest](https://globalazure.at/battleship/#battleship-coding-contest-player).

For signing in, you can use your existing Google or Microsoft account if you have one. If not, you can register with username and password. Once you signed in, you have to enter some data about you and accept the contest's [terms and conditions](https://globalazure.at/battleship/teilnahmebedingungen/).

## Add Player

After registering, you can start adding players. Players that should participate in the contest need to be available via the public internet. If you do not have a server or cloud environment available, you can run your player locally and open a temporary tunnel to the internet (see [[Publishing Local Players]] for details).

### Web API Url

The web API URL has to be an absolute URL. The BSCC runtime will add *getReady* and *getShots* to this URL to call the player (read more in [[Player Web API]]).

### Throttling

You can enable *throttling* for your player if necessary. If you do, the tournament engine will send only few API requests to the player and then wait for approx. a minute until the next requests are sent. This behavior is important for players that are only accessible via connections with a limited number connections per minute (e.g. [*ngrok*](https://ngrok.com/) free plan).

### API Key

If you do not want to make your player callable for everybody, you can specify an API key. If an API key is defined for a player, the player's web API will receive the API key in the `code` query string parameter. E.g. if a player has an API key *secretKey* and the web API URL is *https://battleshipplayer.com/api*, the URL would look something like *https://battleshipplayer.com/api/getReady?code=secretKey*.

The API key is particularly interesting for player running in [*Azure Functions*](https://docs.microsoft.com/en-us/azure/azure-functions/). Create your function with authorization scope *Function* and specify a *Host Key* as the API key when registering your player in BSCC (read more about Azure Functions authorization scopes in [Microsoft's documentation](https://docs.microsoft.com/en-us/azure/azure-functions/security-concepts#authorization-scopes-function-level)).

## Testing Players and Starting Tournaments

Once you added your player, you can test it.

If the test is successful, you can start a tournament. During a tournament, your player has to play 500 games and the BSCC engine calculates the average number of shots that it needed to sink all ships.

If somethings goes wrong, you can take a look at your player's log. We do not recommend to attach your debugger while running a tournament online. You will immediately see timeout errors. For debugging, run your player locally (see [[Test Players Locally]] for details).

![Testing and running players](images/web-test-run-players.png)
