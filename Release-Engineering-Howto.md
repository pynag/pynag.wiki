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
tito tag --no-auto-changelog --use-version=0.#.#
```

## Create source tarball and upload to pypi
```
./setup.py sdist upload
```

## Upload tarball to googlecode
  * Copy the relevant version info text from the CHANGES file to the description of the tarball.


## Update debian archives
  * svn co svn+ssh://palli-guest@svn.debian.org/svn/python-modules/packages/pynag/trunk
  * cd trunk; uscan
  * dch -i 

## Update freshmeat/freecode information
Login and "Submit new release", include short description of what was changed in Release Notes.

## Update exchange.nagios.org
Edit pynag listing.

## Update monitoringexchange.org
Edit pynag listing

## Update wiki
https://github.com/pynag/pynag/wiki/Building-from-source

## Post to pynag-discuss
Send an e-mail to pynag-discuss outlining changes made.