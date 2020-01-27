We are happy to take your github pull request. We employ Vincent Driessen's [git branching model](http://nvie.com/posts/a-successful-git-branching-model/) for feature-based development and our release process.

Feel free to fork the PyHEADTAIL repository to implement new features or fixes. If you would want your modifications to be included in PyHEADTAIL, please open a pull request to the develop branch. Before doing so, make sure that your version passes all the [tests](Tests).

**For maintainers:** the procedure to merge features and fixes into the master and release new versions on github and PyPI is available [here](Release-procedure).

<!--
### Concept
On the first of the [PyHEADTAIL Developer Meetings](https://indico.cern.ch/category/6360/) we developed a [workflow structure](https://indico.cern.ch/event/380927/contributions/904806/attachments/758892/1040993/Development_process.pdf) to simplify concurrent development of PyHEADTAIL.

Our adopted baseline:
- we structure ideas for future development or identified issues in our [mind map](https://www.mindmeister.com/506969754);
- we organise our current implementation work via our [trello kanban board](https://trello.com/b/OQQGimo5/pyheadtail-development);
- we employ Vincent Driessen's [git branching model](http://nvie.com/posts/a-successful-git-branching-model/) for feature-based development and our release process.

Note: Please write an e-mail to adrian.oeftiger (at) cern.ch if you require access to the mind map or the trello board.

### PyHEADTAIL Release Process

A detailed description of the procedure is provided in the following presentation:
 - [https://indico.cern.ch/event/687072/contributions/2818657](https://indico.cern.ch/event/687072/contributions/2818657)

Our main goal: keep the master branch as clean as possible. Based on the aforementioned branching model, the `develop` branch gathers all new features to be released. The release process is split into two steps:

1. initiate release:
    - specify new version (major/minor/patch)
        - open `release/vX.Y.Z` branch
    - successfully complete `make` (i.e. require working cython and f2py compilation)
    - open github pull request from `release/vX.Y.Z` into `master`
2. finalise release:
    - pass all unit tests in `PyHEADTAIL/testing` directory
    - bump version in `PyHEADTAIL/_version.py`
    - accept pull request and merge into `master`
    - delete `release/vX.Y.Z` branch
    - tag version on `master` commit (`git tag -a vX.Y.Z -m 'PyHEADTAIL vX.Y.Z'`)
    - publish github release
    - publish PyPI release

Between these two steps, further adjustments to the already included new features can be made to the release candidate. Further completed new features should go into the `develop` branch for the next release candidate.
 -->

_Figure: overview over the central ideas of the feature-based git branching model by Vincent Driessen_
![git branching model](http://nvie.com/img/git-model@2x.png)
