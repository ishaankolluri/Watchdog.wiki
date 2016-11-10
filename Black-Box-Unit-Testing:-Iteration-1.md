# Black Box Unit Testing for the 1st Iteration
Please refer to the Architecture and Project Planning Wiki for updated CRC cards and the Trello board for responsibilities.
***

## How to run unit tests in Django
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

### Service-Related Tests
#### Home Page UI
#### Profile UI
#### Leaderboard UI
#### Get Stock Data

## Reflection
Writing and executing tests exposed code smells such as duplication and violations of the MVC architecture, which allowed us to go back and slightly modify our code in a test-after development cycle.
### Issues To Address/Look out For
#### Django Messaging
Upon successful write to a model, we use `django.contrib.auth.messages` to send information to the template in the event of a successful or unsuccessful write. Since Django 1.4, unit testing has not been able to adequately handle messaging storage. Testing the `market_execution` view continuously spawned a storage error, so a cache was created to mock out the message itself.
#### Response Redirects
When a view returns `HttpResponseRedirect`, it does not return the full rendered body. We expected some HTML content to be returned, but a redirected response will return a status code of 302. Due to this, we misunderstood the output of the `market_execution` test, and adjusted our expectations accordingly: If the status code is not 302, we have not successfully completed the view.
***