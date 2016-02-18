Currently, tests are run in a somewhat hacky way, copying tutorial files to the `tests` directory, running cases, then using the Python Nose testing library to analyze the outputs. Essentially, the end results of the code are tested, rather than unit tests. 

To run the tests, it is recommended you install the [Anaconda Python (3.5) distribution](https://www.continuum.io/downloads), then run

    ./Alltest

This will attempt to build the library, then run some test cases and check the output. 