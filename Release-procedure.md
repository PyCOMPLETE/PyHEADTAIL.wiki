Please proceed as follows:
 - Merge new features into the develop branch
 - Change the version number in ```PyHEADTAIL/_version.py``` and commit the change
 - Run the tests!
 - Create a release branch and push it to the github repository:
```
git checkout -b release/v1.14.0
git push --set-upstream origin release/v1.14.0
```
 - From github, open a pull request to the master
