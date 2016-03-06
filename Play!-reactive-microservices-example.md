This project was created in learning phase. It was the try of using Play! for creating microservices with microservice architecture. 

In last steps we did some performance testing with [Gatling](http://gatling.io/).

On next lines I describe how try this project, how deploy it ...

Be aware it is just simple show case ! 


## What about is this repository 


- deduping service calls
- streaming responses to client with BigPipe (fast enough)
- Microservices and Play!
- all with Java 8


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


You need to clone all 3 standalone Play! projects

```shell
cd {your_project_super_dir}
git clone https://github.com/peterszatmary/play-service-backend.git
git clone https://github.com/peterszatmary/play-service-one.git
git clone https://github.com/peterszatmary/play-main-microservice-app.git
```


## Running the app

To trying the app you have two posibilities. Starting app in dev mode or starting app in prod mode.

### Starting app in dev mode

```shell
cd {your_path_to_project}/play-main-microservice-app
./activator run -Dhttp.port=9003
cd {your_path_to_project}/service-backend
./activator run -Dhttp.port=9002
cd {your_path_to_project}/service-one
./activator run -Dhttp.port=9001
```

### Starting app in prod mode

You need to deploy all 3 microservices separately.

**Building apps**

```shell
cd {your_path_to_project}/play-main-microservice-app
./activator stage
cd {your_path_to_project}/service-backend
./activator stage
cd {your_path_to_project}/service-one
./activator stage
```

For more information [see](https://www.playframework.com/documentation/2.4.x/Production).

After stage all 3 modules was target directory created for you.


**Run**

```shell
cd {your_path_to_project}/play-main-microservice-app/target/universal/stage/bin
./xxxxx -Dhttp.port=9003
cd {your_path_to_project}/service-backend/target/universal/stage/bin
./xxxxx -Dhttp.port=9002
cd {your_path_to_project}/service-one/target/universal/stage/bin
./xxxxx -Dhttp.port=9001
```


**Change configurations**
```shell
cd {your_path_to_project}/play-main-microservice-app/target/universal/stage/conf
cd {your_path_to_project}/service-backend/target/universal/stage/conf
cd {your_path_to_project}/service-one/target/universal/stage/conf
```



## Testing with Gatling

... comming soon ...


