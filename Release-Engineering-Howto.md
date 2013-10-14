_DRAFT_

# Pre-Requirements

  * *[<font color="red">MUST</font>] Update CHANGES file*
  * *[<font color="red">MUST</font>] Update Version numbers*
  * *[<font color="#bb0">SHOULD</font>] Make sure docs and man pages have been updated*



# Details

## Update Version number
```
vim Makefile
vim pynag/__init__.py
vim pynag.spec
vim debian.upstream/changelog
```

## Tag Release
```
VERSION_NUMBER=0.7.0
RELEASE=1
git tag -a pynag-$VERSION_NUMBER-$RELEASE -m "New version released"
echo "$VERSION_NUMBER-$RELEASE /" > rel-eng/packages/pynag
```

## Create source tarball and upload to pypi
```
./setup.py sdist upload
```

## Upload tarball to googlecode
  * Copy the relevant version info text from the CHANGES file to the description of the tarball.


## Update debian archives
In order to update the debian archives you need a build environment set up:
```
apt-get install subversion svn-buildpackage pbuilder ubuntu-dev-tools
pbuilder-dist unstable create
```
For every new release of pynag run:
```
svn co svn+ssh://palli-guest@svn.debian.org/svn/python-modules/packages/pynag/trunk pynag
cd pynag
# Download tarball from google code
mkdir -p ../tarballs
uscan --force-download --dest-dir ../tarballs
# create a new changelog entry
dch -i 
# build a test package and then run lintian to make sure everything checks out
svn-do debuild -us -uc -S &&\
pbuilder-dist unstable ../build-area/pynag*dsc &&\
lintian -EvIL +pedantic ~/pbuilder/unstable_result/*changes

# Install and test package:
debi ~/pbuilder/unstable_result/*changes

# If everything checks out, lets commit our changes:
svn ci debian/changelog -m "New upstream release" 
```

## Update freshmeat/freecode information
Login and "Submit new release", include short description of what was changed in Release Notes.

## Update exchange.nagios.org
Edit pynag listing.

## Update monitoringexchange.org
Edit pynag listing

## Update wiki
https://github.com/pynag/pynag/wiki/Building-from-source

## Update pynag.org
* Link containing Latest version
* News section, http://pynag.org/#news


## Post to pynag-discuss
Send an e-mail to pynag-discuss outlining changes made.