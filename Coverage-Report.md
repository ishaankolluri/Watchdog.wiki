##How to run Coverage: 
`./test_coverage.sh` will produce an index.html file that shows more detailed coverage.
`./manage.py test` will write the coverage report to stdout.

##Documentation:
We have written some new scripts alongside `django-nose`, our coverage tool. Our initial coverage report(noted as the file `coverage_report.txt` evolves from commit to commit) recorded our code coverage at 74%, with deficiencies in `models.py` and `views.py`. We have attempted to implement changes to update the quality of our coverage to 87%, as seen in the commit history, and below, we have enumerated the reasons why 100% could not ultimately be achieved.

`views.py`:
Some conditional branches were not being fully tested in the file `simulator/views.py`. After accounting for those, we added additional checks for `login/signup` authentication, and were able to bring the coverage on views.py up to 99%. The only part that we currently have not added coverage for is for the Google Finance API’s `getQuotes` method, which itself returns a `400` on improper usage. The coverage report was updated to reflect the overhaul.

`models.py`:
This file is difficult to add coverage for; the first 5 lines of each model are schema-related content that are not exercised on creation of new objects, but instead serve as a schema for Django to apply to SQL tables.


The resultant coverage report was:

```
Watchdog at dyn-209-2-232-91 in ~/Desktop/ase_project on coverage [!$]
$ ./test_coverage.sh
nosetests --with-coverage --cover-package=simulator --cover-html --verbosity=1
Creating test database for alias 'default'...
..........................
Name                                   Stmts   Miss  Cover
----------------------------------------------------------
simulator.py                               0      0   100%
simulator/admin.py                         1      1     0%
simulator/apps.py                          4      4     0%
simulator/forms.py                        14      0   100%
simulator/migrations/0001_initial.py       8      0   100%
simulator/migrations.py                    0      0   100%
simulator/models.py                       36     21    42%
simulator/urls.py                          4      0   100%
simulator/views.py                       153      2    99%
----------------------------------------------------------
TOTAL                                    220     28    87%
----------------------------------------------------------------------
Ran 26 tests in 16.729s

OK
Destroying test database for alias 'default'..
```

The coverage report has been updated from commit to commit.