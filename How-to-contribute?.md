This project has grown over time based on a range of contributions from
people wanting to do something good none profit. If you follow these contributing guidelines your patch
will likely make it into a release a little quicker.

## Contributing

1. Fork the repo.

2. Run the tests. We only take pull requests with passing tests, and
   it's great to know that you have a clean slate.

3. Add a test for your change. Only refactoring and documentation
   changes require no new tests. If you are adding functionality
   or fixing a bug, please add a test.

4. Make the test pass.

5. Push to your fork and submit a pull request.


## Dependencies
The testing and development tools have a bunch of dependencies, most of them are specified in requirements directory inside repository.

Main dependency is to use *python in 3.x* version

If you want to add new package specify it in your pull request description
## Running the unit tests
The unit test suite covers most of the code, as mentioned above please
add tests if you're adding new functionality.

to run tests:
```
python3 manage.py test --settings=volontulo_org.settings.dev -v 3
```

