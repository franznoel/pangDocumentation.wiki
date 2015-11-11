## Object Oriented Programming
### Dependency Injection
One example of **Dependency Injection** is the relation between Author and Question classes. The Question class can not exist without an Author attribute. So, instead of creating a variable which stores the Author Class, programming the _attributes_ and _methods_ of the Author without calling the Author Class can make a class more stable because the Author Class is responsible of its own self, eventhough Question is dependent on the Author. 

Looking at the long term, **Dependency Injection** allows the entire program to become more stable because removing one class can less likely affect the entire program. 

