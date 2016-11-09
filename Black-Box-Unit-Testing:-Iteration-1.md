# Black Box Unit Testing for the 1st Iteration

## How to run unit tests in Django
In order to execute unit tests in the Django web application framework, the steps are enumerated below:
* `cd ase_project` - Enter the top-level of the repository.
* `source ase/bin/activate` - Activate the virtual environment. Run `./update.sh` as needed.
* `./manage.py test` - This will look for and run tests under the regex `test*.py`. Please see `tests/test_views.py`.

## Equivalence Partitions & Boundary Cases
### Form-Related Tests
#### Login and Signup
#### Market Execution

### Service-Related Tests
#### Home Page UI
#### Profile UI
#### Leaderboard UI
#### Get Stock Data

## Reflection
Writing and executing tests exposed code smells such as duplication and violations of the MVC architecture, which allowed us to go back and slightly modify our code in a test-after development cycle.
### Results

### Issues To Address/Look out For
#### Django Messaging
#### Response Redirects