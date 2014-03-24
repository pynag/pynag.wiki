Please note. It is preferred to install pynag via packages instead of building from source. Only install from source if you need the latest version straight from git or if you are helping with the development of pynag.

```
# on redhat systems
yum install pynag

# on debian systems
apt-get install pynag

# install via pip:
pip install pynag
```

### Install from git

```
## Clone the code from git
git clone git://github.com/pynag/pynag.git 
## Build the source
cd pynag
python setup.py build
## Install
sudo python setup.py install
```


### Install from released tarball
Download the most recent tarball from [pypi.python.org](http://pypi.python.org/pypi/pynag/)
```
wget http://pypi.python.org/packages/source/p/pynag/pynag-0.6.0.tar.gz
## Extract
tar xvf pynag-0.8.3.tar.gz
## Build the source
cd pynag-0.8.3
python setup.py build
sudo python setup.py install
```