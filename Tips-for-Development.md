## JavaScript Dev files

The Escher library is packaged using require.js. To run a server with the unpackaged files, add a file called `.can_dev` to the top Escher directory. Then, when you load the escher web application locally, you should see options in the Tool dropdown menu for `Builder (dev)` and `Viewer (dev)`

## Publishing to PyPI

Upload to PyPi (https://packaging.python.org). Make sure you have a `~/.pypirc` file. Then:

```
pip setup.py sdist
pip setup.py bdist_wheel --universal`
twine upload dist/*
```
