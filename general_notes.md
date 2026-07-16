### Microservices
- Services get cloned when a certain limit is reached. For a limit of 1000, if 900 comes it clones to another server.
- A main computer divides the load and gives to other systems. This is called *load balancer*. When requests are low, it shuts down unused systems. 
- **Microservices** breaks the functions to chunks of services to avoid more time for booting. Only required services are scaled. Example: User can be scaled but not authentication. It generally uses *Clean Architecture*.