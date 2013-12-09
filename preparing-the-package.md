## prep the box

This assumes you have a suitable vanilla ubuntu 12.04.

Either use dch's ansible [playbook](https://github.com/dch/couchdb-launchpad/wiki/ansible)
or go doge in the shell:

```bash
apt-get install python-software-properties -y
add-apt-repository ppa:keithw/mosh -y
apt-get update -y -qq && apt-get upgrade -y -qq
# compiler and make stuff
apt-get install -q -y build-essential git autoconf autoconf-archive gnu-standards
# couch stuff
apt-get install -q -y libmozjs185-dev libicu-dev curl libcurl4-openssl-dev \
    erlang-base erlang-dev erlang-manpages erlang-eunit erlang-nox erlang-xmerl erlang-inets
# docs stuff
apt-get install -q -y libtool help2man python-pip
# we skip sphinx & tex stuff as we will be building from release tarball 
#   sudo pip install -U python-sphinx python-pygments 
#   apt-get install -q -y texinfo \
#    texlive-latex-base texlive-latex-recommended texlive-latex-extra texlive-fonts-recommended
# packaging tools
apt-get install -q -y \
    quilt debhelper pbuilder rubygems bzr \
    dh-make ubuntu-dev-tools bzr-builder packaging-dev gnupg
# ops tools
apt-get install -y dstat htop sysstat blktrace iotop procps ngrep avahi-daemon yajl-tools tmux mosh
sudo pip install http
```

## set up bzr

```
bzr launchpad-login jsonified
bzr whoami "Dave Cottlehuber <dch@jsonified.com>"
```

## grab the source & compile a version

```
export BUILD=~/build
mkdir -p $BUILD
cd $BUILD
wget http://tweedo.com/mirror/apache/couchdb/source/1.5.0/apache-couchdb-1.5.0.tar.gz
rm -rf $BUILD/apache-couchdb-1.5.0 ; \
  tar xzf apa*.gz && \
  cd apa* && \
  ./configure && make && sudo make install
```
## get bzr to build the package

```
(cd $BUILD; bzr dh-make apache-couchdb 1.5.0 apache-couchdb-1.5.0.tar.gz)
```

The above will take a fair bit of time.

## tweak package as required

Inside `$BUILD/apache-couchdb` there will now be a `./debian/` folder.

Import latest upstream package, and prune liberally.
This is the hardest step as there's really no firm
guidance that I could refer to.

The end result will be this repo, or close to it.

See [testing the package](https://github.com/dch/couchdb-launchpad/wiki/testing-the-package)
for next steps.

