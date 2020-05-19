The following steps need to be performed if you want to publish a new version to PyPI.
1. Update the version (in `frank/__init__.py`).
2. If you added new, non-Python files to the project that need to be distributed as well, e.g., configuration files, add them to MANIFEST.in.
3. Open a terminal and go into the project's root dir (where setup.py is located) `python setup.py sdist` to create a tar with all the package files.
4. Check the resulting files, especially the egg file: are all the files contained?
5a. If everything is ok, upload the new version to PyPI: `python setup.py sdist upload`
5b. Alternatively to 5a, upload to PyPI with `twine upload dist/*` (see https://packaging.python.org/tutorials/packaging-projects/)

From: https://github.com/mtazzari/uvplot/wiki/How-to-upload-a-new-version-to-PyPI