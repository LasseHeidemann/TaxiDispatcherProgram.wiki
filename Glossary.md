**App-User**: The customer who uses the App to order a taxi

**Dispatcher**: The employee who uses the PHP program to match customers to available taxis.

**Admin**: The owner of the company, who can create, update and delete taxis.

**Taxi**: A car to transport customers from one place to another. There are normal (1-4 people) and big taxis (5-7 people) and they can have child seats and can the driver can offer help for handicapped persons.

**Shared Taxi**: A taxi the customer can share with people who want in the same direction as the customer. Will take longer, but also cheaper for the customer. Only possible if the "Shared" app mode is enabled.

**Shared App mode**: Determines if the customers can order shared taxis or not. It's only possible if it is enabled.

**Order**: The request of the customer to get transported from his location to a destination. Can be booked for now or later. 

**Matched Order**: The Dispatcher takes the order of a customer and matches it to an available taxi.

**Customer Reliability**: Seen by the Dispatcher when a customer orders a taxi. It is determined by a simple algorithm (3+ cancels in last 10 orders = unreliable, 1/2 = normal, 0 = reliable (algorithm is possibly subject to change)). The Dispatcher is then free to prioritize a more reliable customer.

**Payment**: Only cash, no cashless payment.
