## set up gpg signing

- transfer your gpg keys, tip [here](http://montemazuma.wordpress.com/2010/03/01/moving-a-gpg-key-privately/)
- specify the default key, the normal gnupg config is ignored
  by packaging tools
- inform packaging tools of our name

        echo DEBSIGN_KEYID=04F4EE9B >> ~/.devscripts
        echo 'export DEBFULLNAME="Dave Cottlehuber"' >> ~/.bash_aliases
        echo 'export DEBEMAIL="dch@apache.org"'  >> ~/.bash_aliases

## set up cached release

Apparently you can use a newer Ubuntu or Debian to create older
packages. I wish I'd known that earlier.

    cd ~ && pbuilder-dist precise create

## get the package rules into bzr

    git clone git://github.com/dch/couchdb-launchpad.git $BUILD/apache-couchdb
    cd $BUILD/apache-couchdb
    echo .git >> .bzrignore
    bzr init
    bzr add .
    bzr commit -m "import couchdb 1.5.0"

While we are working we will disable tests:

    sed -i s/disable-init/disable-init\ --disable-tests/ debian/rules

## test the build

We are now ready to test the package definitions:

    bzr builddeb -- -us -uc

## grab the packages

After a wee while, a suitable set of packages will be deposited
into `~/build-area/`, you can rsync the `.deb` files anywhere
and test them.

## a quick test

Make sure that dependencies are met beforehand, as `dpkg` won't
take care of that, and that previous versions of your package
are removed first via `apt-get remove <old-package>`.

After running `dpkg -R -i <path_to_deb_files>`, check that all
the files and scripts are present, and that core functionality
works as expected.

## doing it properly

You'll need to undo the sed work from earlier, and then rebuild
with the gpg signing on the way past.

    export BUILD=~/build
    cd $BUILD/apache-couchdb
    bzr builddeb -S
    cd $BUILD/build-area
    pbuilder-dist precise build *.dsc

## uploading the ppa

The version should change after each update, note you can use
`dch` tool to apply these easily, it will bump the `ubuntu#`
version:

    dput ppa:couchdb/dev apache-couchdb_1.5.0-0ubuntu2_source.changes

## installing the built ppa

```
apt-get install python-software-properties -y
add-apt-repository ppa:couchdb/dev -y
apt-get update -y
apt-get remove couchdb couchdb-bin couchdb-common -y
apt-get install couchdb -y