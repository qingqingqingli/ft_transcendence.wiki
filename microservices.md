### Microservices

- A Microservice is a web service that is responsible for one piece of domain logic. Microservices interact with each other via simple network protocols like REST to complete actions but they have no knowledge of how other services work internally. This harmonious interaction between microservices is a microservice architecture.

- The guiding principle of microservices is to build an application by splitting its business components into small services that can be deployed and operated independently from each other.

- The microservice architecture style is an approach to developing a single application as a suite of small services, each running in its own process and communicating with lightweight mechanism, often an HTTP resource API. (Martin Fowler)

- Advantages:
	- Smaller in size and specialized which makes them easy to understand
	- Decoupled wchih means that you can refactor a service without having a fear breaking the other components of the system, or slowing down the development of the other teams
	- Give more flexibility to your developers as they can pick different technologies if required without being constrained by the needs of other services

## Three secrets to building microservices ([source](https://www.atlassian.com/continuous-delivery/microservices/building-microservices))

1. *Start with a monolith (define clear modules in advance)*

- Try as much as you can to have clear modules identified so that you can extract them later out of the monolith. **You can also start by separating the logic from your web UI and make sure that it interacts with your backend via a RESTful API over HTTP.**

- Splitting a monolithic architecture should only be done when there's a clear understanding of the service boundaries


2. *Organise your teams the right way*

- Any organization that designs a system (defined broadly) will produce a design whose structure is a copy of the organization's communication structure. (Conway's Law)

- You should create smaller teams that have all the competencies required to develop and maintain the services they're in charge of. Werner Vogels, CTO of Amazon, described this situation with the phrase "you build it, you run it".

3. *Split the monolith to build a microservices architecture*

- **Keep communication between services simple with a RESTful API**
	- The communication protocol between your services should be as simple as possible, only in charge of transmitting data without transforming it.
	- All the magic will happen in the endpoints themselves – they receive a request, process it, and emit a response in return.
	- Microservice architectures strive to keep things as straightforward as possible to avoid tight coupling of the components.

- **Divide your data structure**
	- When you divide your data structure, it will allow different modules invole their data structure without influencing other modules. This means that each service might end up having its own datastore to persist the data that it needs. It obviously introduces new problems as you will end up having some data duplicated in different databases.
	- Adopt an **event-driven architecture** to help syncing data across multiple services. This allows the account service logic to be kept simple as it doesn't need to know all the other dependent services. It simply tells the system what it did and other services listen and act accordingly.
	- Keep a **foreign key reference** in other service modules. They would then interact with the account service to get the relevant customer data when needed instead of duplicating existing records.

- **Build your microservices architecture for failure**
	- Your system is now distrucbuted with multiple points of failure and you need to cater for that.
	- You need to take in account not only cases where a service is not responding, but also be able to deal with slower network responses.

- **Emphasize monitoring to ease microservices testing**
	- When it comes to **unit tests** it will still be quite similar as the monolith and you shouldn't feel more pain at that level. However when it comes to **integration and system testing** things will become much more difficult.
	- One advantage of adopting a microservice architecture is that **your system should be resilient to partial failure**, so if you start to see anomalies in the delivery tracking service of our Pizzup application it won't be as bad as if it were a monolithic system.

- **Embrace continuous delivery to reduce deployment friction**
	- Embrace continuous delivery to reduce the risks of release failure

### Event-driven architecture

### Integration techniques

- We need to decide where to integrate (client/server), when to integrate (static/dynamic), and what to integrate (data/code/content).

- With microservices we get a better architectural/organisational fit (see Conway’s Law), independent team deploys, and support for a heterogenous system.

- If you develop consumer-facing websites and value both “Time to Interaction” performance and long-term evolvability from heterogeneity, you should use server-side rendering.

- How do we want to integrate our services? Integrating on data is safe, but don’t allow for economies of scale (the effort is duplicated by each team). Integrating on code creates the need for release trains, which is costly and hurts agility. Integrating on content (also known as transclusion) allow the teams to decouple their release cycles, while not duplicating their efforts.

### Mastering chaos - a Netflix guide to microservices ([source](https://www.youtube.com/watch?v=CZ3wIuvmHeM))

- An evolutionary response
	- Separation of concerns (modularity, encapsulation)
	- Scalability (horizontally scaling, workload partitioning)
	- Virtualization & elsticity (automated operations, on demand provisioning) -> you need to have a virtualised and elastic environment to run microservices.

- Microservices are an abstraction
	- Data is usually stored in persistence layer
	- Microservices have complex levels of structures to them

	//add the microservice as an abstration picture

1. Dependency
	- Intra-service request
		- Cascading failure: when one service fail, without proper defence mechanism, it can take down your entire service for your members
	- Critical microservices
		- Identify critical services that still function when all of the dependencies go away
	- Client libraries
		- A slippery slope to go back to the monilith style
		- There is no black and white solutions to it. The decision is to simplify the libraries to cut down the heap consumption
	- CAP theorem (choose between consistency and availability)
		- Eventual consistency
	- Infrastructure
		- Multi-region strategy

2. Scale
	- Stateless service
		- Not a cache or a database; frequently accessed metadata; no instance affinity; loss a node is a non-event
		- Auto scaling managed spinning failed node back up
	- Stateful service
		- Databases & caches
		- Custom apps which hold large amounts of data
		- Loss of a node is a notable event
	- Redundancy is fundamental
	- Hybrid microservices
		- Workload partitioning
		- Request-level caching
		- Secure token fallback

		// add auto scaling groups

3. Variance
	- Operational drift
		- Overtime
		- Across microservices
		- Sugggestion: have an environment that makes the best practices sub-concious and not required a lot of time for people to think about it

	// add continuous learning

	- Polyglot & containers (intentional change)
		- Separation of concerns

	- Cost of variance
		- Productivity tooling
		- Insight & triage capabilities
		- Base image fragmentation
		- Node management
		- Library/platform duplication
		- Learning curve - production expertise

	- Strategic stance
		- Raise awareness of costs
		- Constrain centralized support
		- Prioritize by impact
		- Seek reusable solution

4. Change


### Resources
- [Micro­service Websites](https://gustafnk.github.io/microservice-websites/)
- [Microservices: a definition of this new architectural term](https://martinfowler.com/articles/microservices.html)
- [microservices intro](https://www.atlassian.com/continuous-delivery/microservices)