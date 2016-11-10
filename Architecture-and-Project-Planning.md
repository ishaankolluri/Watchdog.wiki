#CRC Cards
The following are the three CRC cards for our project (User, Position, Instrument):

##User

###Responsibilities: 
- sign up and create new user
- secure password info
- authenticate user 
- login with user info
- logout with user info

###Collaborators:
- Position (used to develop user profile and portfolio)


___


##Position

###Responsibilities:
- store quantity purchase and sell info for a specific stock instrument 
- store price purchase and sell info for a specific stock instrument 
- calculates the net profit

### Collaborators:
- User (one user to many stock positions)
- Instrument (one instrument can have many associated positions)


___


##Instrument

###Responsibilities:
- retrieve specs for company stocks
- update stock prices for search function

###Collaborators: 
- Position (position contains instrument)


___


#Class Diagram
![](https://s16.postimg.org/74hpmmmr9/class_diagram_updated.jpg)