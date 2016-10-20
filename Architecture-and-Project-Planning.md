#CRC Cards
The following are the three CRC cards for our project (User, Position, Instrument):

##User

###Responsibilities: 
- first name
- last name
- username
- email
- password
- date added
- personal user info
- secure password info
- history of when joined
___

##Collaborators:
- position (used to develop user profile and portfolio)


___


##Position

###Responsibilities:
- symbol
- quantity purchased
- price purchased
- date purchased 
- user
- store user purchase info for a specific stock instrument 
- associated with an instrument in the db
___

### Collaborators:
- user (one user to many stock positions)
- instrument (one instrument can have many associated positions)


___


##Instrument

###Responsibilities:
- symbol ("GOOG")
- current price
- last trade datetime
- cache updated stock prices for search function

###Collaborators: 
none


___


#Class Diagram
![](https://s21.postimg.org/4mdkd8lpj/class_diagram.jpg)