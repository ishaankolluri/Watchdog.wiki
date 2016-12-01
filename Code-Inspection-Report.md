#Component 1 - 
####The module that fetches stock data from the Google finance API and allows users to buy and sell stocks.


**Readers** - Dhruv Shekhawat, Ishaan Kolluri

**Recorders** - Michelle Lu, Kevin Ye


Files - 

* views.py/getstockdata_views()
* views.py/delete_image()
* views.py/market_execution()
* test/test_views.py


Issues discovered -
* On our backend, we need to validate whether Google Finance API successfully returns valid data for a stock. Some stocks are deprecated due to which the application might crash.
* Initially we did not deem it necessary to test whether a graph is being generated (and deleted) successfully as we were already testing the function that fetches data for plotting the graph. We assumed that if the data is checked for validity then the graph would always be valid. However, during the code inspection we collectively decided to test the graphs as we were using two different APIs for fetching the stock data. We employ Google API for obtaining the most recent price for a stock but use the Yahoo API for getting the historical data for a stock. We need to do this as none of the APIs perform both the tasks together. Also, as stock graphs are one of the most important components of our application we must test them robustly to ensure that they do not fail in either create or delete operations. 






#Component 2 -
####The module that handles user authentication and security


**Readers** - Michelle Lu, Kevin Ye

**Recorders** - Dhruv Shekhawat, Ishaan Kolluri


Files -

* views.py/login_req()
* views.py/logout_req()
* views.py/signup()


Issues discovered -
* Django comes with a pre-built functionality of handling cases where a user tries to sign up with an already existing username. At present, Django returns a Response of 200. We need to handle such cases explicitly and return a Response 400.
* The Signup page allows for password visibility while typing a password. We need to fix this as it’s a potential security vulnerability.
* When users not having an account on our application try to login, we need to notify them about signing up first. We realized that this is a mistake that a lot of users make unintentionally.
