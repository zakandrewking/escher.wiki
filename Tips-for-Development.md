A number of tools make development of Escher a lot easier. These include:

- require.js
- jasmine and jasmine-py
- py.test

To install Escher for developement, you should fork the github repository and clone your fork. Do not install with `python setup.py install`, as this method removes all the source files from the installation directory. Instead, add the escher/escher directory to your PYTHONPATH, or add a .pth file to your site-packaages.

### Install jasmine-py

`pip install jasmine`

Then, from the escher home directory, run the `jasmine` command, and the test results should appear in a browser.