
Without the cloud, it is important to understand how each servers communicate. Developers seems to have missed the parts where hardware is needed because of dependency of using cloud servers. 

A server can have different roles in the Internet. Content Delivery Network (CDN), Load Balancers, Application Servers, Caching Servers, and Database Servers are used to make the pages load efficiently. Each servers may or may not exist, depending on the complexity of the given problem when serving data to the users.

# Content Delivery Network (CDN)
If the website is not built with Akamai or other Content Delivery Network, it does not have a CDN. Otherwise, businesses creating a CDN makes work as complex as creating an application server because the CDN calculates the time zones and the nearest location before it gives the correct data for the users. Some CDN, in order to serve dynamic caching, serves the static data based on the cookies inside the browser.


# Load Balancers
A load balancer is different from a DNS server. The DNS server only stores a list of IP addresses of load balancers. A load balancer's job is to point to the application servers, but it controls where to place each request. Depending on the system design, load balancers assigns each server the task by Random, Round Robin, Fastest Response, Least Connections, Observed, or Predictive methods. [https://devcentral.f5.com/articles/intro-to-load-balancing-for-developers-ndash-the-algorithms]

#### Programming Load Balancers: 
Programming load balancers require backend development and the use of data structure. Here are some algorithms and an opinionated example of how it works:

Let's say you have the list of servers in a JSON file, XML, or array. We can picture it in a table:


    Number	IP Address 	Server Request Capacity 	Server Load 	Speed 	Overall Score
    1		10.0.0.1 	5 							2 				5 		7 
    2 		10.0.0.2 	10 							7 				6 		3
    3 		10.0.0.3 	1 							0 				3 		9
    4 		10.0.0.4 	4 							3 				1 		2

Here are the types of load balancer systems and how it is used:
* **Random** - creating a list of application servers, and program the load balancer to randomly select which application server should the user use.
* **Round Robin** - Round Robin selects the servers incrementally. When the load balancer goes to the last server in the list, the load balancer restarts its counting.
** **Weighted Round Robin** - since some application servers can handle multiple requests (known as Server Request Capacity in our table), we can assign it multiple times, depending on the Server Request Capacity number.
** **Dynamic Round Robin** - sometimes, you might not want the server to be overloaded. Thus, we can create a formula that can calculate how much request we can give to our application servers based on its current Server Load and Server Request Capacity.
* **Fastest** - The load balancer keeps sending the request and gives scores to each application server. Whichever will send the fastest response time, the load balancer will send the data to the application server.
* **Least Connections** - least connections can be calculated by percentage of Server Request Capacity divide it by the Server Load, or it can also be based on the quantity of user connections. The developer will need to decide how the formula will calculate load balancing.
* **Observed** - Observed combines both fastest connection and Least Connection.
* **Predictive** - The load balancer checks the continuous trend of each request overtime comparing it to the Overall score of the application servers. Then, it decides whether the application servers needs rest for a few moments or send the data right away based on the Overall Score calculated from the observed method.

# Cache Servers
Some example of Cache Servers are Redis, Memcache, and Membase. Cache servers uses hash tables, a key/value pair of query and results. If the memcache storage is full, it deletes the last requested key/value pair. The most important hardware of a cache server is the RAM, which stores the information for easy access. Solid State Drive or Hard Disk Drives stores the installed cache software. The code for storing, getting, and updating the data to the caching system will come from the application. 

Cache servers can also store data in drives, only if the software uses NoSQL to pull data.

# Application Server
An application server stores the system for your main application. This can vary from a Software as A Service (SaaS), blog, eCommerce, or any website serving high traffic. Most processes, are done in the application server. So, it becomes most important for the servers to be less likely overloaded, which needs a solid system design. The application server should consider the cache servers when coding the application. For example, the application server should be programmed to less likely get the data from the database servers. Instead, the application server should give the data coming from the memcache, continuously checking if the query from the key/value pair inside the memcache is available. 

# Database Servers
Database servers can include MySQL, Oracle SQL, MS SQL, or PostgreSQL. The database servers should be programmed only to store the data ones insert or update happens, acting as a backup when the data is given is needed if it is not available in caching servers. During the first launch, the database servers may be used frequently. There is also a setting on each database server's configuration which can set the RAM, acting as a smaller cache system. 


# Conclusive Design
The request should less likely hit the application servers and the database servers if the CDN and Cache Servers are configured efficiently. If the database servers gets more request and seems overloaded, increasing the capacity of the cache servers first should always be efficient. Then, it will always be safe to increase the database capacity, just in case cache servers will be down. 
