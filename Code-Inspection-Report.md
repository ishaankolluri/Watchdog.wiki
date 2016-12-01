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
* On our backend, we need to validate whether Google Finance API successfully returns valid data for a stock or not. Some stocks are deprecated due to which the application might crash.
* Initially we did not deem it necessary to test whether a graph is being generated (and deleted) successfully as we were already testing the function that fetches data for plotting the graph. We assumed that if the data is checked for validity then the graph would always be valid as well. However, during the code inspection we realized that we use two different APIs for fetching the stock data. We employ Google API for fetching the most recent value of a stock but we use the Yahoo API for getting the historical data for a stock. We do this since none of the APIs do both the tasks comprehensively. Also, as stock graphs are one of the most important components of our application we must test them robustly to ensure that they do not fail in either create or delete operations. 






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
* When users who do not have an account try to login, we need to notify them about signing up first. This is a mistake that a lot of users make unintentionally.
