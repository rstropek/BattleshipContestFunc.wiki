- [Introduction](#introduction)
- [Installing *ngrok*](#installing-ngrok)
- [Create Tunnel](#create-tunnel)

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

Now you can setup your tunnel. In this tutorial, we assume that you have created a player [with ASP.NET Core 5](Building Players with ASP.NET Core 5.md) and therefore your player's web API runs on *https://localhost:5001*. If you use a different platform, replace the protocol (http vs. https) and/or port accordingly.

Create your tunnel with one single command: `ngrok http https://localhost:5001`. Voila, now you have a public URL that you can use with the *Battleship Coding Contest*.

![Opened *ngrok* tunnel](images/ngrok-tunnel.jpg)

**Note:** There is no need to restart the *ngrok* tunnel whenever you restart your player or start a new debugging session.
