Please proceed as follows:
 - Merge master into the develop branch (if needed)
 - Merge new features into the develop branch
 - Run the tests!
 - Change the version number in ```PyHEADTAIL/_version.py``` and commit the change
 - Regenerate sphinx documentation:
```bash
# (this requires the sphinx package, which can be 
# installed by ```pip install sphinx```)
cd docsrc
make html
cp -r build/html/* ../docs
```

 - Commit the changes in the sphinx documentation
 - Create a release branch and push it to the github repository:
```bash
git checkout -b release/v1.14.0
git push --set-upstream origin release/v1.14.0
```
 - From github, open a pull request to the master
 - Merge the pull request from github (requires approval from a second maintainer)
 - Delete the release branch in github
 - Pull the new master
```bash
git checkout master
git pull
```
 - Tag the new version and push the new tags
```bash
git tag -a v1.14.0 -m "PyHEADTAIL v1.14.0"
git push --tags
```
 - Make a new release on github
 - Make sure you have twine and hub. On Ubuntu they can be installed by:
```bash
snap install hub --classic
pip install twine
```

 - Push a new release to PyPI, using release script (you need to be a PyHEADTAIL maintainer in PyPI):
```bash
python release.py
```

This procedure is based on the following presentation:
 - [https://indico.cern.ch/event/687072/contributions/2818657](https://indico.cern.ch/event/687072/contributions/2818657)