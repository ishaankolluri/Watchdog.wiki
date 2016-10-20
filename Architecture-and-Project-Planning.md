#CRC Cards
The following are the three CRC cards for our project (User, Position, Instrument):

##User

###Responsibilities: 
- save personal user info
- secure password info
- history of when joined
- edit account info

###Collaborators:
- position (used to develop user profile and portfolio)


___


##Position

###Responsibilities:
- store quantity purchase info for a specific stock instrument 
- store price purchase info for a specific stock instrument 
- associated with an instrument in the db

### Collaborators:
- user (one user to many stock positions)
- instrument (one instrument can have many associated positions)


___


##Instrument

###Responsibilities:
- retrieve specs for company stocks
- update stock prices for search function

###Collaborators: 
none


___


#Class Diagram
![](https://s14.postimg.org/vyxrrc4xt/class_diagram.jpg)