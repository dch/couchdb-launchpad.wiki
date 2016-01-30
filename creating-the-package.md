# Creating and updating CouchDB packages on Ubuntu

## Preparation

- vagrant
- ansible 2.0
- VMWare fusion/workstation or VirtualBox

You can do this all in a cloud VM, but given the requirement to upload a PGP signed tarball, you should keep your code-signing keys safe and use a VM instead.

```
# get the Vagrantfile & ansible file
curl -LO https://git.io/vzhBQ
curl -LO https://git.io/vzhRU
# the provisioner runs automatically
vagrant up
# sync your PGP key for signing packages
rsync ~/.gnupg vagrant@ubuntu1510.local: -rivP
```

Now you can connect using ssh with forwarded keys `ssh -a vagrant@ubuntu1510.local` so git & bzr work

## config stuff

```
# one-off setup
bzr launchpad-login skunkwerks
bzr whoami "Dave Cottlehuber <dch@apache.org>"
git config --global user.email dch@apache.org
git config --global user.name "Dave Cottlehuber"
git config --global push.default matching
echo DEBSIGN_KEYID=04F4EE9B >> ~/.devscripts
echo 'export DEBFULLNAME="Dave Cottlehuber"' >> ~/.bash_aliases
echo 'export DEBEMAIL="dch@apache.org"'  >> ~/.bash_aliases
echo 'alias l="/bin/ls --color -AFGhl"' >> ~/.bash_aliases
echo 'alias gf="git commit --all --verbose --amend --no-edit"' >> ~/.bash_aliases
echo 'export LANG=en_US.UTF-8' >> ~/.bash_aliases
echo 'export PPA=ppa:couchdb/dev' >> ~/.bash_aliases
echo 'export PACKAGE=couchdb' >> ~/.bash_aliases
echo 'export BUILD=~/build' >> ~/.bash_aliases
echo 'COMPONENTS="main universe multiverse restricted"' > ~/.pbuilderrc
```

- then reconnect to pick up these settings

## for each session

``` 
export VERSION=1.6.1
rm -rf $BUILD; mkdir -p $BUILD
```

## compile

```
cd $BUILD
export LP=$BUILD/lp
git clone --no-checkout git://github.com/dch/couchdb-launchpad.git $LP
# appease debian packaging system by renaming tarball so it can find it
curl -L http://www.us.apache.org/dist/couchdb/source/${VERSION}/apache-couchdb-${VERSION}.tar.gz \
    -o apache-couchdb_${VERSION}.orig.tar.gz 
cd $BUILD/lp
# checkout only the debian sub tree as we will drop in all the rest
# from the unpacked Apache CouchDB source tarball.
git checkout master -- debian
# drop the top-level archive name
tar --strip-components=1 -xzf $BUILD/*.tar.gz
git add -A
git commit -am "import CouchDB ${VERSION} from release tarball"
# apply any patches you need to here, for example:
# curl https://github.com/apache/couchdb/commit/95cb436b.patch | patch -p1
# git commit -am "patch: apply configure patch for newer OTP releases
# >
# > https://github.com/apache/couchdb/commit/95cb436b.patch"
# update debian/changelog and manually tweak the ubuntu versioning to match
# if you are building distro versions for a PPA, consider using -0ubuntuX~ppaY
# which allows a newer Ubuntu package to override the existing one. YMMV.
dch --newversion=${VERSION}-0ubuntu12 Apache CouchDB ${VERSION} support OTP 18
# review and edit the changelog, note its very whitespace sensitive
vi ./debian/changelog
# make debian diff the old & new sources
dpkg-source --commit
# commit your changes as needed
git add -A
git commit -am "deep and meaningful message"
# build locally using debuild, then clean afterwards
# needs your GPG key twice
debuild
# the new .deb packages will be in .. if you want to test them
# clean up
git clean -fdx
rm ../*ubuntu*
# needs your GPG key twice again
# note we use -sd instead of -sa as the tarball is already present in LP
debuild -S -sd
# upload the signed diff
dput -f $PPA ../apache-couchdb_*_source.changes
```

You can follow build progress at https://launchpad.net/~couchdb/+archive/ubuntu/dev/+builds?build_text=&build_state=all

## doing multiple releases

It's possible to loop over many releases but in practice
the versions of Ubuntu contain incompatible tweaks to
upstart, systemd, and other things so a custom port tree
is needed for each version.

```
cd $LP
RELEASES="alpha beta gamme"
for RELEASE in $RELEASES ;
do
  git clean -fdx
  git reset --hard
  mv ../*.orig.tar.gz ../*.debian.tar.gz .
  rm -f ../apache-couchdb*
  mv *.tar.gz ..
  dch -D $RELEASE --increment package for $RELEASE
  git commit debian/changelog -m "increment package for $RELEASE"
  debuild -S -sd
  dput ${PPA} ../*_source.changes
done
```

## some notes from irc

```
12:10 <geser> dch: just increment the version. 1.6.0-0ubuntu3 would work for trusty
12:11 <cjwatson> there's advice on versioning linked from the PPA section of help.launchpad.net somewhere
12:14 <dch> OK it seems the “best” way to do this is simply ` dch -D trusty —increment`
12:14 <dch> which DTRT
12:22 <dch> ok, submitted that but I get a warning about multiple upload of the orig.tar.gz, is there a way to suppress dput trying to upload the .orig.tar.gz again? 
12:22 <dch> and thanks for your help, I think it’s almost done :-)
12:25 <cjwatson> Don't pass -sa to debuild
12:26 <cjwatson> Or pass -sd to force the orig to be excluded from the .changes, although that's hardly ever necessary ...
```