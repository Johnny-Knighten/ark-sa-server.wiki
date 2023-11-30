# Goal

The features and architecture of this container is highly inspired by the [lloesche/valheim-server](https://hub.docker.com/r/lloesche/valheim-server) container image. It has hand's down been one of the best featured and easy to use game server container I have used. There has been a handful of ARK Survival Ascended container projects started since the launch of the game; however, I wasn't really satisfied by the features and configurability. This repo is my attempt to build a "best-of-class" game container that offers many quality of life features to ease server administrations.

# Process Management

For those who are new to Docker containers, they are designed around having one long term "primary" process typically with the PID of 1. Although they are designed around this there is nothing stopping you from running many processes inside a container. The big thing you have to know about the "primary" process is that it is the only process inside the container that will directly receive the `SIGINT` or `SIGTERM` signal when the container is told to stop (`docker stop`/`docker compose down`). When a container is told to stop it sends the stop signals to the "primary" process while the other process are ignorant that they need to stop. To further complicate things, by default, docker only gives containers 10seconds before it sends a `SIGKILL` signal and kills all processes instantly. So what this means is if we have multiple long running processes we need some way to manage their life-cycle within the container, otherwise they ungracefully die. For some applications, that can be completely okay, but for others (like game servers) we need to gracefully handle how they close. For instance, if you just tamed that hard to get dino, and a split second later the container is terminated, if the container is not setup correctly is could lead to data loss and bye bye dino.

When evaluating the goals of this container there were three big features that screamed we needed some type of process management:
* The fact that this is a a multiplayer game server
  * We need to exit gracefully to minimize the chance of data loss
* The need to run multiple process for the entire life of the container
  * The big one being needing to run CRON inside the container to schedule events
* The need to be able to stop and start specific processes triggered by events
  * Related to the above point, we need to be able to schedule updates, backups, and restarts

I went with [Supervisor](http://supervisord.org/) as it was the one I had primary experience with in a container based environment. Also with it being Python based it should be relatively easy to extend and develop [eventlisteners](http://supervisord.org/events.html) if needed. Although its good to keep in mind that eventlisteners are not language specific and just mode adhere to an interface.

## Supervisor
### Key Processes
### Process Flow
## CRON