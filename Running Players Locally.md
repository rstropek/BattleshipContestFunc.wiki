- [Introduction](#introduction)
- [Installing *ngrok*](#installing-ngrok)
- [Create Tunnel](#create-tunnel)
  - [ASP.NET Core 5](#aspnet-core-5building-players-with-aspnet-core-5md)
  - [Java with Spring Boot](#java-with-spring-bootbuilding-players-with-java-and-spring-bootmd)
  - [Other Players](#other-players)

## Introduction

If you have a server reachable from the public Internet or a cloud environment like [*Microsoft Azure*](https://azure.microsoft.com/), you can run deploy your player to it and run your player. However, many people might not have a publicly reachable server at their disposal. Don't worry, we got you covered. You can still participate in the *Battleship Coding Contest* by running your player locally and making it available at least temporarily on the public Internet.

For temporarily publishing a port on your computer on the Internet, we recommend trying [*ngrok*](https://ngrok.com/) or [*localtunnel*](https://theboroer.github.io/localtunnel-www/). In this example we will use *ngrok* because we have made good experiences with this platform.

**Caution:** System's like *ngrok* or *localtunnel* will make a port on your local computer temporarily available on the Internet. Make sure to care for proper protection andr disable the tunnel whenever you do not need it.

## Installing *ngrok*

*ngrok* offers a [free plan](https://ngrok.com/pricing). This free offer is sufficient for participating in the *Battleship Coding Contest*.

**Note:** Many advanced features of the *ngrok* service used in this tutorial require that you sign up for an account and install an *Authtoken*. Therefore, you need to perform the following simple steps:

* Sign-up for a (free) account of *ngrok*. Once you have done that, you get access to your [*ngrok* dashboard](https://dashboard.ngrok.com/).
* Install *ngrok* on your computer [from your dashboard](https://dashboard.ngrok.com/get-started/setup).
* Install the *Authtoken* you can get [from your dashboard](https://dashboard.ngrok.com/get-started/your-authtoken).

## Create Tunnel

Now you can setup your tunnel. The below subsections describe how to create a tunnels for different player types.

**Note:** There is no need to restart the *ngrok* tunnel whenever you restart your player or start a new debugging session.

### [ASP.NET Core 5](Building Players with ASP.NET Core 5.md)

Create your tunnel with one single command: `ngrok http https://localhost:5001`. Voila, now you have a public URL that you can use with the *Battleship Coding Contest*.

![Opened *ngrok* tunnel](images/ngrok-tunnel.jpg)


### [Java with Spring Boot](Building Players with Java and Spring Boot.md)

Create your tunnel with one single command: `ngrok http http://localhost:8080`. Voila, now you have a public URL that you can use with the *Battleship Coding Contest*.

**NOTE:** You could also use a shortcut for this command: `ngrok http 8080`.

![Opened *ngrok* tunnel](images/java-player/ngrok-tunnel.png)

### Other Players

If you use a different platform, you can create a tunnel the command `ngrok http <HOST>:<PORT>`.


