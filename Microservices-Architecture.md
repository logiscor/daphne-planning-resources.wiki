
Daphne will introduce major overhaul on architechture on iDrv while maximising reuse of codes from version 4 of the apps. 

It will use Microservices architecture to allow different parts of the iDrv ecosystem to thrive while allowing different teams work on different modules without affecting other services.



## Microservices

Microservices are small autonomous services that collaborate to form a broader application. It's important to understand that microservices should be autonomous, this means that they're independently deployable. We can upgrade just one microservice to a new version without having to upgrade all the others at the same time. Microservices should also own their own data, that means each microservice has its own independent database rather than sharing a database with other services. 

Each microservice should have a single, well‑defined responsibility, usually organized around business capabilities. Because microservices have a single responsibility, they ought to be relatively small, hence the name Microservices. We're trying to avoid creating gigantic services that have huge code bases and do everything, and this means that a microservice can be built and maintained by a small team of just a few developers, and in some ways this is one of the most compelling arguments for microservices, it gives us a way to scale our teams. And because microservices are autonomous, these teams are free to make progress and release new versions of their microservice without being held up by other teams.

<p align="center">
  <img src="https://user-images.githubusercontent.com/17756807/234500030-a50d8c50-f61d-4bdc-a101-6ee37f5ff521.png" />
</p>


## API - The Central Component

Each microservice exposes an API, it's quite often a HTTP API, but asynchronous communication with messaging is also commonly used. Anyone who wants to access the data owned by a microservice must do so via its API, which is essentially it's public interface. 

