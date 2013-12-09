```yaml
# bootstraps a remote node to respect ansible's authority
---
- hosts: all
  sudo: yes
  tasks:
    - name: create ansible user if missing
      user: name=ansible password=* createhome=yes system=yes state=present uid=666

    - name: ensure system groups are present
      group: name={{item}} state=present system=yes
      with_items:
         - admin
         - ansible

    - name: enable key-based ssh access for ansible user
      authorized_key: user=ansible key='$FILE(/zfs/shared/sync/keys/ssh/{{item}})'
      with_items:
         - jsonified_ansible_20130625.pub
         - jsonified_dch_20121025.pub

    - name: ensure sudoers.d is enabled
      lineinfile: dest=/etc/sudoers state=present backup=yes regexp='^#includedir /etc/sudoers.d' line='#includedir /etc/sudoers.d'

    - name: set up password-less sudo for ansible users
      copy: content='%ansible ALL=(ALL) NOPASSWD:ALL' dest=/etc/sudoers.d/ansible owner=root group=root mode=0440

    - name: install repo tools
      apt: pkg={{item}} state=installed
      with_items:
#        - python-software-properties
        - python-pycurl
        
    - name: Add mosh stable repository from PPA
      apt_repository: repo=ppa:keithw/mosh update_cache=yes
      
    - name: install bat-belt ops tools
      apt: pkg={{item}} state=installed
      with_items:
        - dstat
        - htop
        - sysstat
        - blktrace
        - iotop
        - procps
        - ngrep
        - avahi-daemon
        - yajl-tools
        - tmux
        
    - name: install monitoring tools
      apt: pkg={{item}} state=installed
      with_items:
        - libyajl-dev
        - libprotobuf-c0-dev
        - protobuf-c-compiler
        - libcurl4-openssl-dev
        - libnl-dev
        - iproute-dev
        - libgcrypt-dev
  
    - name: install build tools
      apt: pkg={{item}} state=installed
      with_items:
        - erlang-dev
        - erlang-manpages
        - erlang-eunit
        - erlang-nox
        - erlang-xmerl
        - erlang-inets
        - libmozjs185-dev
        - autoconf
        - autoconf-archive
        - gnu-standards
        - libicu-dev
        - curl
        - libcurl4-openssl-dev
        - libtool
        - help2man
        - texlive-latex-base
        - texlive-latex-recommended
        - texlive-latex-extra
        - texlive-fonts-recommended
        - gnupg
        - texinfo
        - python-sphinx
        - python-pip
        - python-pygments
        - git
        - quilt
        - debhelper
        - pbuilder
        - rubygems
        - bzr
        - ubuntu-dev-tools
        - dh-make
        - build-essential
        - packaging-dev
        - bzr-builder
        - mosh


# sudo pip install -U pygments httpie
#sudo cp /usr/share/doc/avahi-daemon/examples/ssh.service /etc/avahi/services/
#sudo service avahi-daemon restart
```