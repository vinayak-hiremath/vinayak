#Steps:
Step 1:Mapping regular entities Types
	for each regular entity type create a relation that 
	includes all the simple attributes of that entity.


Step 2:Mapping of wear Entities Types
	For each weak entity type create a relation that
	includes all simple attributes of the weak entity.

Step 3:Mapping of Binary 1:N relationship Types
	includes one side of the relationship as foreign 
	key in the other favour total participation.

Step 4:Mapping of Binary 1:N Relationship Types
	include the 1 side's primary key as a foreign
	key on the N side relation(table).

Step 5:Mapping of Binary N:N Relationship Types
	Create a new relation who's primary key is a
	combination of both entities primary keys. Also 
	include any relationship attributes


#TECHIMPACKT
Company Data Storage Requirements

TECHIMPACKT:

The company is organized into branches. Each branch has a unique number, a name, and a particular employee who manages it.

The company makes it’s money by selling to clients. Each client has a name and a unique number to identify it.

The foundation of the company is it’s employees. Each employee has a name, birthday, sex, salary and a unique number.

An employee can work for one branch at a time, and each branch will be managed by one of the employees that work there. We’ll also want to keep track of when the current manager started as manager.

An employee can act as a supervisor for other employees at the branch, an employee may also act as the supervisor for employees at other branches. An employee can have at most one supervisor.

A branch may handle a number of clients, with each client having a name and a unique number to identify it. A single client may only be handled by one branch at a time.

Employees can work with clients controlled by their branch to sell them stuff. If nescessary multiple employees can work with the same client. We’ll want to keep track of how many dollars worth of stuff each employee sells to each client they work with.

Many branches will need to work with suppliers to buy inventory. For each supplier we’ll keep track of their name and the type of product they’re selling the branch. A single supplier may supply products to multiple branches.

  
#ER-Diagram
<img width="1356" height="1600" alt="WhatsApp Image 2026-04-28 at 4 05 13 PM" src="https://github.com/user-attachments/assets/80eee0d5-bb06-47f4-b043-27a22d075658" />

#Schema Diagram
<img width="1024" height="575" alt="WhatsApp Image 2026-04-28 at 4 05 16 PM" src="https://github.com/user-attachments/assets/2088610c-1d4e-4dff-9302-7a3101590916" />

