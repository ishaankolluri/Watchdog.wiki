###Static Analysis:
We used `pylint` to examine our codebase with static analysis. It looks for programming errors, and enforces good code standards while avoiding smelly paradigms. We ran the checker on two of the primary files for business logic, `views.py` and `models.py`. Please note that some of the errors returned by `pylint`(E.g: `Class/Instance of ___ has no “ ____” member`) may not be properly addressed, as they are needed to successfully compile and run the program. 


####`simulator/views.py`
At the time of static analysis, there were several deprecated artifacts and grammatical cleanup issues that pylint identified, as well as some invalidities we did not note, giving us a 5.8/10 in terms of code quality. This entailed reorganizing imports, cleaning up operator syntax, and small PEP8 standard fixing.
Prefix Code Report:

[https://github.com/ishaankolluri/ase_project/blob/master/static_analysis/view_prefix_code_report.txt]

After fixing as many of the low-to-medium hanging fruit, and rerunning pylint with pylint --generated-members=objects to circumvent the compatibility issue when linting Django model object managers, we received an increased score of 9.86/10. The only fix that has not been addressed is a large amount of branching in the market_execution view, which is currently needed to correctly change records in the database.
Postfix Code Report:

[https://github.com/ishaankolluri/ase_project/blob/master/static_analysis/view_postfix_code_report.txt]

####`simulator/models.py`
A short file, our initial score yielded small semantic smells with a score of 8.89/10.
Prefix Code Report:

[https://github.com/ishaankolluri/ase_project/blob/master/static_analysis/models_prefix_code_report.txt]

After cleaning the basic smells up, the score increased to 10/10.
Postfix Code Report: 

[https://github.com/ishaankolluri/ase_project/blob/master/static_analysis/models_postfix_code_report.txt]
