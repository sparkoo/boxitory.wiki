Welcome to the boxitory wiki!

# Boxitory

is repository for Vagrant's Virtual Machine boxes, which can manage box versions and provides Vagrant compatible http interface. Boxes are stored on local filesystem.

## Dev

#### Build & run

`./mvnw install && java -jar target/boxitory-{version}.jar`

By default, http server will start on port *8083*.

#### Build status (travis-ci)

devel [![Build Status](https://travis-ci.org/sparkoo/boxitory.svg?branch=devel)](https://travis-ci.org/sparkoo/boxitory)

master: [![Build Status](https://travis-ci.org/sparkoo/boxitory.svg?branch=master)](https://travis-ci.org/sparkoo/boxitory)

#### Versioning

Versioning respects [Semantic Versioning 2.0.0](http://semver.org/spec/v2.0.0.html). Latest version of boxitory is always [here](https://github.com/sparkoo/boxitory/releases).

#### Branching workflow

Branching workflow respects [Long-Running Branches Workflow](https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows), with stable `master` branch. All new features/bugfixes should be developed into specific _feature branches_ or _fork_ and merged into `devel` branche via *Pull Request*. In release process, `devel` branch is merged into `master` , properly tagged, and release is built from tagged commit in `master`.