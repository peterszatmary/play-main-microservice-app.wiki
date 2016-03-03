This project was created in learning phase. It was the try of using Play! for creating microservices with microservice architecture. 

In last steps we did some performance testing with [Gatling](http://gatling.io/).

On next lines I describe how try this project, how deploy it ...

Be aware it is just simple show case ! 


## Usage

Microservice architecture is created by 3 standalone microservices (these are just simple Play! standalone apps)

- [play-service-backend](https://github.com/peterszatmary/play-service-backend)
- [play-service-one](https://github.com/peterszatmary/play-service-one)
- [play-main-microservice-arch](https://github.com/peterszatmary/play-main-microservice-arch) you look at it now :)

### Comunication between microservices

Communication between microservices is simple as much as possible for learning purpose.
[play-main-microservice-arch](https://github.com/peterszatmary/play-main-microservice-arch) calls and use [play-service-backend](https://github.com/peterszatmary/play-service-backend) and [play-service-one](https://github.com/peterszatmary/play-service-one). There is no other communication.

 
Communication is streamed with BigPipe. In next version Play! (3.0) this solution will be obsolete because [Reactive Streams](https://www.youtube.com/watch?v=0i0RRZvARkM) will come with [Akka](https://www.youtube.com/watch?v=y_slPbktLr0)[-HTTP](http://www.lightbend.com/blog/typesafe-gets-sprayed).

## Cloning the project

## Deployment

You need to deploy all 3 microservices separately. ... TODO ...

## Testing with Gatling

... comming soon ...