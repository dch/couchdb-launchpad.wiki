## set up gpg signing

- transfer your gpg keys, tip [here](http://montemazuma.wordpress.com/2010/03/01/moving-a-gpg-key-privately/)
- specify the default key, the normal gnupg config is ignored
  by packaging tools
  `echo export DEBSIGN_KEYID=04F4EE9B >> ~/.devscripts`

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


