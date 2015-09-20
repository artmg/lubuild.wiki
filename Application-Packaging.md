## Introduction

This page covers the process for taking application source code which has been developed, and packaging it ready for delivery to (L)ubuntu systems.

Specifically, it focusses on taking code in an existing **GitHub** repository, and using **Launchpad** to build the binaries and make them available for distribution via a Personal Package Archive (PPA).

It does not cover packaging of _Click_ or _Snappy_ applications, only .DEB packages.

### PPAs ###

Personal Package Archives, according to the [Introduction to PPAs](http://developer.ubuntu.com/en/publish/other-forms-of-submitting-apps/ppa/), are a location


### Launchpad build farm ###

According to https://answers.launchpad.net/launchpad/+question/250434 Launchpad's build farm cannot access GitHub directly, so the source must be cloned across from GitHub to Launchpad before the build is requested.

## Research


### to be checked

These links are still to be combed through for potential value...

* mopidy's recipes and practices for building nightlies from GitHub into PPA https://github.com/mopidy/mopidy/issues/560
* setting up automatic import in Launchpad http://askubuntu.com/questions/237342/how-to-set-up-launchpad-to-import-from-github

## Steps

### code into Launchpad

_The above article https://answers.launchpad.net/launchpad/+question/250434 also gives example commands to help with the build and code for build debian package_. You can either Upload it with **dput** or request an import...

* build your source package - https://help.launchpad.net/Packaging/PPA/BuildingASourcePackage
* dput - https://help.launchpad.net/Packaging/PPA/Uploading

* import - see to be checked above and find 'official doc'

* You can use tools in a Vagrant VM to perform the build and transfer, such as https://github.com/alphagov/packager which creates the debian source packages (.dsc) files ready for upload and building into .deb packages. 

### Choose between GitHub and Launchpad 'extras'

Assuming the code is in GitHub, and packages are in Launchpad, what about all those additional storage features:
* documentation
* bug trackers
* etc  

How do you choose which site to use for these? If you DON'T own the GitHub repo, then this makes your choice easier (i.e. you have no choice), but you might want to:
1. ensure that the Launchpad features explicitly direct users to the GitHub features
2. consider using Launchpad features ONLY for packaging relating documentation

## Later steps

### submit for 'official' software centre

Once you have stable packages, you may choose to go further and submit the package for inclusion in the Ubuntu Software Centre, then start from http://developer.ubuntu.com/en/publish/other-forms-of-submitting-apps/my-apps-packages/

See also other comments about the process http://askubuntu.com/questions/217177/how-does-the-ppa-fit-into-the-scenario-of-publishing-an-application-to-the-ubunt


## Other Notes

### Launchpad as code repo

If you had source code versions ALSO hosted on Launchpad, these articles may be of interest...
* To keep GitHub code versions mirrored into Launchpad http://design.canonical.com/2015/01/auto-syncing-revision-history-from-github-to-launchpad/
* Some ideas about syncing versions back from Launchpad to GitHub: http://stackoverflow.com/questions/10072713/launchpad-and-github-sync



