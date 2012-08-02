# Installing on RPM based distributions


## Introduction 
Packaged RPMs are available for Fedora, Red Hat Enterprise Linux and CentOS.

Source RPMs are available for distributions which do not already include pynag in [Downloads](http://code.google.com/p/pynag/downloads/list), see bottom.

## Details

### Fedora 16< 
`
sudo yum install pynag
`

### Red Hat Enterprise Linux and CentOS
Enable [Extra Packages for Enterprise Linux](http://fedoraproject.org/wiki/EPEL), instuctions can be found at [How can I use EPEL](http://fedoraproject.org/wiki/EPEL#How_can_I_use_these_extra_packages.3F).

After you have enabled [EPEL](http://fedoraproject.org/wiki/EPEL Extra Packages) you can simply yum install

`sudo yum install pynag`


### Building Source RPM
You can download the source rpm from [Downloads](http://code.google.com/p/pynag/downloads/list) and after installing the RPM build tools you can execute

`rpmbuild --rebuild pynag-0.#.#-#.src.rpm`

That should generate the pynag rpm for your distribution, you should be able to run

`rpm -ivh pynag-0.#.#-#.noarch.rpm`