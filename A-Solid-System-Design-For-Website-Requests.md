
Without the cloud, it is important to understand how each servers communicate. Developers seems to have missed the parts where hardware is needed because of dependency of using cloud servers. 

A server can have different roles in the Internet. Content Delivery Network (CDN), Load Balancers, Application Servers, Caching Servers, and Database Servers are used to make the pages load efficiently. Each servers may or may not exist, depending on the complexity of the given problem when serving data to the users.

# Content Delivery Network (CDN)
Using a CDN is a way of delegating caching. The business can build it, or hire a third party company to provide the data.

If the cached website is not built with Akamai or other Content Delivery Network, businesses creating a CDN makes work as complex as creating an application server because the CDN calculates the time zones and the nearest location before it gives the correct data for the users. Some CDN, in order to serve dynamic caching, serves the static data based on the cookies or sessions inside the browser to store the state.


# Load Balancers
A load balancer is different from a DNS server. The DNS server only stores a list of load balancers' IP addresses. A load balancer's job is to point to the application servers, but it controls where to place each request. Depending on the system design, load balancers assign each server the task using Random, Round Robin, Fastest Response, Least Connections, Observed, or Predictive methodologies. [https://devcentral.f5.com/articles/intro-to-load-balancing-for-developers-ndash-the-algorithms]

#### Programming Load Balancers: 
Programming load balancers require backend development and the use of data structure. Here are some algorithms and an opinionated example of how it works:

Let's say you have the list of servers in a JSON file, XML, or array. We can picture it in a table:


    Number	IP Address 	Server Request Capacity 	Server Load 	Speed 	Overall Score
    1		10.0.0.1 	5 							2 				5 		7 
    2 		10.0.0.2 	10 							7 				6 		3
    3 		10.0.0.3 	1 							0 				3 		9
    4 		10.0.0.4 	4 							3 				1 		2

Here are the types of load balancer systems and how it is used:
* **Random** - from the list of application servers, programming the load balancer to randomly select the application server distributes the load of each request.
* **Round Robin** - The Round Robin system selects the servers incrementally. When the load balancer goes to the last server in the list, the load balancer restarts its counting.
** **Weighted Round Robin** - since some application servers can handle multiple requests (known as Server Request Capacity in our table), we can assign it multiple times, depending on the Server Request Capacity number.
** **Dynamic Round Robin** - sometimes, you might not want the server to be overloaded. Thus, we can create a formula that can calculate how much request we can give to our application servers based on its current Server Load and Server Request Capacity.
* **Fastest** - The load balancer keeps sending the request and gives scores to each application server. Whichever will send the fastest response time, the load balancer will send the data to the application server.
* **Least Connections** - least connections can be calculated by percentage of Server Request Capacity divide it by the Server Load, or it can also be based on the quantity of user connections. The developer will need to decide how the formula will calculate load balancing.
* **Observed** - Observed combines both fastest connection and Least Connection.
* **Predictive** - The load balancer checks the continuous trend of each request overtime comparing it to the Overall score of the application servers. Then, it decides whether the application servers needs rest for a few moments or send the data right away based on the Overall Score calculated from the observed method.

# Cache Servers and Application Servers
Cache servers and Application servers can be one and the same server depending on the system design. 

Some example of Cache Servers are Redis, Memcache, and Membase. Cache servers uses hash tables, a key/value pair of query and results. If the memcache storage is full, it deletes the least requested key/value pair. 

If the Cache Server and Application Server are separate, Solid State Drive or Hard Disk Drives only stores the installed caching software. The code for storing, getting, and updating the data to the caching system will come from the application. 

If the cache and the application are in the same server, which you can also do with GAE, cache servers can also store data in drives if the caching software uses NoSQL.

Google App Engine (GAE) Datastore can also act as the cache server using Memcached. Alternatively, using ndb of Google App Engine Python can allow programmers to use GAE Datastore to easily cache data and become the backend for SQL databases.

The application makes use of the caching software before it queries the database or make a calculation. The application should write in the database, while updating the cache in the RAM. Cach server admin can selectively flush the entire cache or specific query coming from the key/value pair.

The most important hardware of a cache server is the RAM, which holds the data for easy access, whether the cache and application server are separate or the same.

Aside from protecting the written data, hashing the cached value becomes important because it creates a unique identifier for the cached key/value pair whenever multiple writes happen at the same time. 

# Application Server
The application server stores the system for your main application. Applications can vary from a Software as A Service (SaaS), blog, eCommerce, or any website serving high traffic. Most processes, are done in the application server. So, it becomes most important for the servers to be less likely overloaded, which needs a solid system design. The application server should consider the cache servers when coding the application. 

For example, the application server should be programmed to less likely get the data from the database servers. Instead, the application server should come from the cache servers, while continuously checking if the query from the key/value pair inside the cache server is available. 

# Database Servers
Database servers can include MySQL, Oracle SQL, MS SQL, or PostgreSQL. The database servers should be programmed only to store the data ones insert or update happens, acting as a backup when the data is given is needed if it is not available in caching servers. During the first launch, the database servers may be used frequently. There is also a setting on each database server's configuration which can set the RAM, acting as a smaller cache system. 

# Conclusive Design
The request should less likely hit the application servers and the database servers if the CDN and Cache Servers are configured efficiently. If the database servers gets more request and seems overloaded, increasing the capacity of the cache servers first should always be efficient. Then, it will always be safe to increase the database capacity, just in case cache servers will be down. 
