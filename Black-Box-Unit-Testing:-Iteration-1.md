# Black Box Unit Testing for the 1st Iteration
Please refer to the Architecture and Project Planning Wiki for updated CRC cards and the Trello board for responsibilities.
***
## How to run unit tests in Django
We used Django's built in unit-testing framework to conduct our black box testing.
In order to execute unit tests in the Django web application framework, the steps are enumerated below:
* `cd ase_project` - Enter the top-level of the repository.
* `source ase/bin/activate` - Activate the virtual environment. Run `./update.sh` as needed.
* `./manage.py test` - This will look for and run tests under the regex `test*.py`. Please see `tests/test_views.py` and `tests/test_models.py`.

## Equivalence Partitions & Boundary Cases
At a macro level, certain classes of inputs to the system may vary between numbers and string literals. Both are handled appropriately at the model level, and have been tested to ensure models process these values accordingly.
### Form-Related Tests
#### Login and Signup
The class of tests for signup and login are fairly binary - we use Django's built in authentication protocols(which are tested by the developers of Django themselves) to process user login and signup. Note that restrictions on size of User attributes are currently left up to the built-in Django `User` model. Therefore, our tests for these views(`test_login_view`, `test_signup_view`, and `test_secure_page`) together encompass the ability for the user to see the first two views if not logged in, and test whether the user can see a restricted view when they have not been and have been authenticated.
#### Market Execution
The `test_market_execution` test is comprehensive, as it relies on another tested function - `getstockdata_views` to identify the symbol that the market buy/sell is being performed on. Please see testing for that function below.

There were several classes of inputs that market execution could receive.
* Symbol Queries
* Type of Execution
* Quantities

##### Symbol Queries
This view is currently dependent on `getstockdata_views`, which is guaranteed to have been called prior to this view. In our test, to showcase this, we initially call `getstockdata_views` with a string representing the symbol. There is a global, `CURRENT_STOCK_MODAL`, that we expect to store the stock symbol, so that `market_execution` can perform a market buy/sell on the right instrument and position. We assert that the global contains this value.
##### Type of Execution
Another binary class of user inputs is either `buy` or `sell`. Based on these, the behavior and effect of making changes to the quantity of a `Position` can greatly differ. In `test_market_execution`, the conditional branching behavior is reflected greatly.
##### Quantities
These are initially delivered as strings, but we have ultimately converted them to Decimals later. These have several equivalence classes. The number should not be 0 or less, as we have restricted that in the UI, but if it ends up being less than 0, the execution will not process. If the number is between 1 and 500, the behavior differs based on whether the function is `buy` or `sell`.

If the user is placing a market buy, then the test will reflect our decision to fail the market buy, keeping the user's position the same, and redirect. If this is a market sell, then there is no restriction on the equivalence class except the size of the user's portfolio. We also test for when the user tries to sell a stock they do not own.

### Service-Related Tests
These tests are simpler in the sense that there is no direct user request input. Their cases are mostly data-related or authentication-based.
#### Home Page UI
We initially log in our test user to the mock test system. We do not test whether this fails if the user is not logged in - that functionality is left to `test_secure_page`. We analyze whether the page was rendered correctly with information that we expect to see if the HTTP Status code is 200.
#### Profile UI
This test ensures that the positions associated with the test user are properly displayed, and when changes are made to the portfolio model-side, the profile changes to reflect that information. It first checks that the sample position that was created is present in the profile template, and when a new position is created, reloading the `profile` view adds a new entry to the page. 
#### Leaderboard UI
This test ensures that if there is a single user, that user appears on the leaderboard page. If another test user is added with positions, we ensure that his or her name appears on the leaderboard as well.
#### Get Stock Data
This interfaces with an external library to receive a JSON object containing stock data. The class of inputs is essentially a single query string representing the symbol of the stock that the user requests information about. The test takes a query string and tests whether the view returns the JSON object with the correct index (`LastTradePrice`) needed to perform market operations.
### Model Tests
#### Instrument
Instrument has two custom methods, `update_price` and `__str__`. 

`update_price` is tested by providing the model with both a string and a number, and we confirm that the new number has been written to the `current_price` attribute appropriately.

`__str__` is simply a human-readable way to output the information - this test is simple in the sense that it ensures that all attributes of the Instrument model is being displayed in the way it was designed.
#### Position
Position has the custom methods `market_buy` and `market_sell` in addition to `__str__`.

The test for `__str__` behaves the same as that of the Instrument model.

The `market_buy` test address two inputs. One is if the input is less than 500 - in that case, it checks that the quantity of the sample position has changed after the `market_buy` method, and that it returns True. If the value is greater than 500, the return value should be False and the value of the position quantity should not have changed.

The `market_sell` method test first checks whether the quantity to be sold exceeds the number owned by the user, and returns False. Additionally, it simply checks that a valid market sell, which is an input less than or equal to the quantity owned in the position, executes to True and is reflected in the updated quantity.

## Reflection
Writing and executing tests exposed code smells such as duplication and violations of the MVC architecture, which allowed us to go back and slightly modify our code in a test-after development cycle.
### Bugfixes due to Testing
Our tests initially revealed to us that sometimes we did not convert the user input, generally a string, to the proper model-level stored input. This was done through `self.assertEquals` statements, and convinced us that we needed to have the model handle the validity of the input, either by converting it to a `Decimal` or raising an error.

Additionally, we noticed that a user could purchase an unlimited amount of a certain stock. In the spirit of preventing simulated market volatility, we have restricted the input to 500, and in our tests, ensured that Django will redirect to `home` without throwing an error.
### Issues To Address/Look out For
After our demo, the following issues were identified - these will be included as part of our next sprint/iteration, and are listed below.
* If a user tries to create an account with an identical username and password, the HTTP response is 200 OK.
* The signup view should return 201 on a successful update to the data.
* The signup API does not adequately report errors to the client.
* Multiple tabs being opened affect which stocks are being purchased, due to a global value that will be removed.
* We are redirecting rather than throwing a more pertinent error code on `market_execution` and `logged_in`. 
* We should return 403 rather than allowing a 500 Internal Server Error to happen if the session is invalid.

#### Django Messaging
Upon successful write to a model, we use `django.contrib.auth.messages` to send information to the template in the event of a successful or unsuccessful write. Since Django 1.4, unit testing has not been able to adequately handle messaging storage. Testing the `market_execution` view continuously spawned a storage error, so a cache was created to mock out the message itself.
#### Response Redirects
When a view returns `HttpResponseRedirect`, it does not return the full rendered body. We expected some HTML content to be returned, but a redirected response will return a status code of 302. Due to this, we misunderstood the output of the `market_execution` test, and adjusted our expectations accordingly: If the status code is not 302, we have not successfully completed the view.
***