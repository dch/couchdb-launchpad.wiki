# CouchDB LaunchPad scripts

This is the git home for the unbuntu launchpad installer of Apache CouchDB.

This is currently a work in progress; if the URL wasn't directly shared with
you be warned - this is not finished and might delete your data or eat your
relatives without prior consent.

# Release Notes

All files are installed in a non-versioned set of directories. The original
Ubuntu 12.04 release uses a versioned `/var/lib/couchdb/1.0.1/...` structure
that has been deprecated in upstream Debian packages as well as in later
Ubuntu releases. You'll now find files in `/var/lib/couchdb` as normal.

In comparison to the existing couchdb 1.2.0 packages, this now uses upstart
exclusively to manage the couchdb script and runtime. This is both simpler
and more reliable.

It is not possible to upgrade from lower than CouchDB 1.2.0 directly to 1.5.0.
Well it *might* be, but I'm not promising anything. Backup & note that it's
unsupport. YMMV.

The above changes match either ubuntu or debian latest packages so in future
things will continue to be just peachy.

# Installation

- for the moment, download the [.deb packages] locally
- install the dependencies as `dpkg` can't do that for you:
  `apt-get install -y erlang-eunit erlang-os-mon erlang-tools erlang-asn1`
- run `dpkg -R -i <path_to_deb_files>` 

[.deb packages]: http://people.apache.org/~dch/wip/couchdb-1-5.0-ubuntu-precise-packages/

# Removal

- use `apt-get remove couchdb couchdb-common couchdb-bin`
- this should preserve your:
    - data `/var/lib/couchdb`
    - related config files `/etc/couchdb/local.ini` and `/var/run/couchdb`

# Upgrading

Upgrading is only supported from the 1.2.x branches onwards. A sample
[1.2.1 package] is available.

- tbd, let's see

[1.2.1 package]: https://launchpad.net/~longsleep/+archive/couchdb/+files/couchdb_1.2.1-0ppa1%2B0_amd64.deb

# Managing the service

- `start couchdb`
- `stop couchdb`
- `restart couchdb`
