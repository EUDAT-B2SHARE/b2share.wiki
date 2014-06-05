This installation guide is based on CentOS 6.5 minimal iso.

All the current instructions have been integrated into a vagrant file and 2 scripts, see [https://github.com/B2SHARE/invenio-scripts/tree/master/invenio-pu](https://github.com/B2SHARE/invenio-scripts/tree/master/invenio-pu)

### Stop and disable iptables:
    /etc/init.d/iptables stop
    chkconfig iptables off

### Set up SELinux:
    /usr/sbin/setenforce Permissive
    vim /etc/selinux/config    # set SELINUX=permissive

**RESTART SYSTEM!!!!** 

### Install required packages
    yum install -y wget
    wget http://www.mirrorservice.org/sites/dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
    rpm -Uvh epel-release-6-8.noarch.rpm
    yum install -y git python-pip httpd mysql mysql-server gnuplot html2text netpbm \
               python-chardet python-simplejson mod_wsgi mod_ssl MySQL-python \
               libxml2-python libxslt-python poppler ghostscript-devel \
               giflib-devel sbcl pylint pychecker pyflakes epydoc mod_xsendfile \
               python-BeautifulSoup automake16 gcc python-devel mysql-devel \
               libxslt-devel libxml2-devel gettext-devel python-magic \
               java-1.7.0-openjdk-devel redis python-redis\
               automake autoconf unzip bzip2-devel  bzip2 npm

### Install Python 2.7
Invenio requires Python 2.7 which might break e.g. yum on CentOS/RHEL.
For safe compilation and installation, the following code could be run in a script
(adapted from http://rajaseelan.com/2012/01/28/installing-python-2-dot-7-2-on-centos-5-dot-2/):

    #!/bin/bash
    # v0.0.1
    # Compile Python 2.7.6 from scratch 
    # Tested on Centos 6.5

    CURR_DIR=`pwd`
    SRCDIR="$CURR_DIR/src"
    BUILDDIR="$CURR_DIR/build"

    # Create Source Directories
    if [ ! -d "$SRCDIR" ]
    then
    mkdir -pv $SRCDIR
    fi

    if [ ! -d "BUILDDIR" ]
    then
    mkdir -pv $BUILDDIR
    fi


    pybuild_remove() {
    echo Removing all set ENV Vars
    unset PREFIX CFLAGS CPPFLAGS LDFLAGS LD_RUN_PATH C_INCLUDE_PATH
    unset CPLUS_INCLUDE_PATH
    }

    pybuild_add() {
    echo Adding default ENV Vars
    export PREFIX="/opt/python-2.7.6"
    export C_INCLUDE_PATH="$PREFIX/include"
    export CPLUS_INCLUDE_PATH=$C_INCLUDE_PATH
    export LIBRARY_PATH="$PREFIX/lib"
    export LD_RUN_PATH="$PREFIX/lib"
    }

    pybuild_add_prepython() {
    echo Adding pre Python build includes
    export C_INCLUDE_PATH="$PREFIX/include/ncurses:$PREFIX/include/readline:$PREFIX/include/openssl:$C_INCLUDE_PATH"
    export CPLUS_INCLUDE_PATH="$C_INCLUDE_PATH"
    }

    build_cleanup() {
    echo cleaning up $BUILDDIR
    cd $BUILDDIR
    rm -rf $BUILDDIR/*
    }

    dl_if_none() {
    # takes 2 parameters
    # $1 - filename
    # $2 - url
    echo Downloading source file
    if [ -e "$SRCDIR/$1" ]
    then
    echo Source file $1 already exists
    else
    wget $2 -O "$SRCDIR/$1"
    fi
    }

    pybuild_sqlite3() {
    dl_if_none sqlite-autoconf-3071000.tar.gz http://www.sqlite.org/sqlite-autoconf-3071000.tar.gz
    tar -C $BUILDDIR -zxf $SRCDIR/sqlite*
    cd $BUILDDIR/sqlite*
    pybuild_add
    ./configure --prefix=$PREFIX
    make
    make install
    pybuild_remove
    build_cleanup
    }


    pybuild_bzip2() {
    dl_if_none bzip2-1.0.6.tar.gz http://www.bzip.org/1.0.6/bzip2-1.0.6.tar.gz
    tar -C $BUILDDIR -zxf $SRCDIR/bzip2*
    cd $BUILDDIR/bzip2*
    pybuild_add
    make -f Makefile-*
    make install PREFIX=$PREFIX
    make
    make install PREFIX=$PREFIX
    pybuild_remove
    build_cleanup
    }


    pybuild_zlib() {
    dl_if_none zlib-1.2.8.tar.gz  http://zlib.net/zlib-1.2.8.tar.gz
    tar -C $BUILDDIR -zxf $SRCDIR/zlib*
    cd $BUILDDIR/zlib*
    pybuild_add
    ./configure --prefix=$PREFIX
    make
    make install
    pybuild_remove
    build_cleanup
    }


    pybuild_openssl() {
    dl_if_none openssl-1.0.0g.tar.gz http://www.openssl.org/source/openssl-1.0.0g.tar.gz
    tar -C $BUILDDIR -zxf $SRCDIR/openssl*
    cd $BUILDDIR/openssl*
    pybuild_add
    ./config --prefix=$PREFIX -I$PREFIX/include -L$PREFIX/lib threads shared --openssldir=$PREFIX/openssl zlib
    make
    make install
    pybuild_remove
    build_cleanup
    }

    pybuild_ncurses() {
    dl_if_none ncurses-5.9.tar.gz http://ftp.gnu.org/pub/gnu/ncurses/ncurses-5.9.tar.gz
    tar -C $BUILDDIR -zxf $SRCDIR/ncurses*
    cd $BUILDDIR/ncurses*
    pybuild_add
    ./configure --with-normal --with-shared --prefix=$PREFIX --enable-rpath --enable-sp-funcs --enable-const --enable--ext-mouse
    make
    make install
    pybuild_remove
    build_cleanup
    }

    pybuild_readline() {
    dl_if_none readline-6.2.tar.gz ftp://ftp.gnu.org/gnu/readline/readline-6.2.tar.gz
    tar -C $BUILDDIR -zxf $SRCDIR/readline*
    cd $BUILDDIR/readline*
    pybuild_add
    ./configure --prefix=$PREFIX 
    make
    make install
    pybuild_remove
    build_cleanup
    }

    pybuild_gdbm() {
    dl_if_none gdbm-1.10.tar.gz ftp://ftp.gnu.org/gnu/gdbm/gdbm-1.10.tar.gz
    tar -C $BUILDDIR -zxf $SRCDIR/gdbm*
    cd $BUILDDIR/gdbm*
    pybuild_add
    ./configure --prefix=$PREFIX 
    make
    make install
    pybuild_remove
    build_cleanup
    }

    pybuild_bsdbm() {
    dl_if_none db-4.3.29.tar.gz http://download.oracle.com/berkeley-db/db-4.3.29.tar.gz
    tar -C $BUILDDIR -zxf $SRCDIR/db*
    cd $BUILDDIR/db-*/build_unix
    pybuild_add
    ../dist/configure --prefix=$PREFIX
    make
    make install
    pybuild_remove
    build_cleanup
    }

    pybuild_python() {
    dl_if_none Python-2.7.6.tgz  https://www.python.org/ftp/python/2.7.6/Python-2.7.6.tgz
    tar -C $BUILDDIR -xvzf $SRCDIR/Python*
    cd $BUILDDIR/Python*
    pybuild_add
    pybuild_add_prepython
    ./configure --enable-shared --prefix=$PREFIX --enable-ipv6 --with-dbmlib order=gdbm:bdb --with-threads
    make
    make install
    pybuild_remove
    build_cleanup
    }

    build_python27() {

    pybuild_remove
    echo "**************************************************************** 1 DONE ************************************************************"
    read -p "Press any key to continue... " 
    pybuild_sqlite3
    echo "****************************************************************  2 DONE  ************************************************************"
    read -p "Press any key to continue... " 
    pybuild_bzip2
    echo "****************************************************************  3 DONE  ************************************************************"
    read -p "Press any key to continue... " 
    pybuild_zlib
    echo "****************************************************************  4 DONE  ************************************************************"
    read -p "Press any key to continue... " 
    pybuild_openssl
    echo "****************************************************************  5 DONE  ************************************************************"
    read -p "Press any key to continue... " 
    pybuild_ncurses
    echo "****************************************************************  6 DONE  ************************************************************"
    read -p "Press any key to continue... " 
    pybuild_readline
    echo "****************************************************************  7 DONE  ************************************************************"
    read -p "Press any key to continue... " 
    pybuild_gdbm
    echo "****************************************************************  8 DONE  ************************************************************"
    read -p "Press any key to continue... " 
    pybuild_bsdbm
    echo "****************************************************************  9 DONE  ************************************************************"
    read -p "Press any key to continue... " 
    pybuild_python
    echo "****************************************************************  10 DONE  ************************************************************"
    read -p "Press any key to continue... " 
    }

    build_python27


### Set up your path
    export PATH="/usr/local/bin:$PATH"
    export PATH="/opt/python-2.7.6/bin/:$PATH"

### Install setuptools for version 2.7.6
    wget --no-check-certificate https://pypi.python.org/packages/source/s/setuptools/setuptools-1.4.2.tar.gz
    tar -xvf setuptools-1.4.2.tar.gz
    cd setuptools-1.4.2
    python2.7 setup.py install

### Install pip and virtualenv for Python 2.7.6 
    $ curl https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py | python2.7 -
    $ easy_install pip
    $ pip install virtualenv
    $ easy_install Babel
    $ pip install -U virtualenvwrapper
    $ source .bashrc
    $ mkdir -p $HOME/bin
    $ which git-new-workdir || { \
         wget https://raw.github.com/git/git/master/contrib/workdir/git-new-workdir \
         -O $HOME/bin/git-new-workdir; chmod +x $HOME/bin/git-new-workdir; }
NOTE: Check that ~/bin is in your $PATH.

    $ export PATH+=:$HOME/bin
    


### Running MySQL 
    /etc/init.d/mysqld start
     export MYSQL_ROOT=invenio
     mysqladmin -u root password $MYSQL_ROOT
    

## Install Invenio PU branch
Copied from: https://github.com/jirikuncar/invenio/blob/pu/INSTALL.rst

### Quick instructions for the impatient Invenio admin
### a. Installation

The first step of the installation is to download the development version of
Invenio. This development is done in the ``pu`` branch.

    $ cd $HOME/src/
    $ export BRANCH=pu
    $ git clone https://github.com/jirikuncar/invenio.git

We recommend to work using virtual environments <http://www.virtualenv.org/> so packages are installed
locally and it will make your live easier. ``(invenio)$`` tells your that the
*invenio* environment is the active one.

    $ mkvirtualenv invenio
    (invenio)$ # we are in the invenio environment now and
    (invenio)$ # can leave it using the deactivate command.
    (invenio)$ deactivate
    $ # Now join it back, recreating it would fail.
    $ workon invenio
    (invenio)$ # That's all there is to know about it.

Let's install Invenio in the environment just created.

    (invenio)$ cdvirtualenv
    (invenio)$ mkdir src; cd src
    (invenio)$ git-new-workdir $HOME/src/invenio/ invenio $BRANCH
    (invenio)$ cd invenio

Installing the Python dependencies.

    (invenio)$ pip install -e . --process-dependency-links --allow-all-external

Some modules may require specific dependencies listed in the
``requirements-[dev,img,mongo,...].txt`` files. Pick the ones you need.
E.g. to add images support, we can do as follow:

    (invenio)$ pip install -r requirements-img.txt

Compiling the translations.

    (invenio)$ pybabel compile -fd invenio/base/translations/

Installing the npm dependencies and the external JavaScript and CSS libraries.

    (invenio)$ npm install
    (invenio)$ bower install

``grunt`` and ``inveniomanage collect`` will create the static folder with all
the required assets (JavaScript, CSS and images) from each module static folder
and bower.

    (invenio)$ grunt
    (invenio)$ inveniomanage collect


### b. Configuration

Generate the secret key for your installation.

    (invenio)$ inveniomanage config create secret-key

If you are planning to develop localy in multiple environments please run the following commands.

    (invenio)$ inveniomanage config set CFG_EMAIL_BACKEND flask.ext.email.backends.console.Mail
    (invenio)$ inveniomanage config set CFG_BIBSCHED_PROCESS_USER $USER
    (invenio)$ inveniomanage config set CFG_DATABASE_NAME $BRANCH
    (invenio)$ inveniomanage config set CFG_DATABASE_USER $BRANCH
    (invenio)$ inveniomanage config set CFG_SITE_URL http://0.0.0.0:4000

Invenio comes with default demo site configuration examples that you can use
for quick start.

    (invenio)$ cd $HOME/src/
    (invenio)$ git clone https://github.com/inveniosoftware/invenio-demosite.git
    (invenio)$ cdvirtualenv src
    (invenio)$ git-new-workdir ~/src/invenio-demosite/ invenio-demosite $BRANCH
    (invenio)$ cd invenio-demosite
    (invenio)$ pip install -e .


### c. Development

Once you have everything installed you can create database and populate it with demo records.

    (invenio)$ inveniomanage database init --user=root --password=$MYSQL_ROOT --yes-i-know
    (invenio)$ inveniomanage database create
    (invenio)$ inveniomanage demosite create

Now you should be able to run the development server. Invenio uses Celery (<http://www.celeryproject.org/>) and Redis (<http://redis.io/>) which must be running alongside with the web server.

    $ # make sure that redis is running
    $ sudo service redis-server status
    redis-server is running
    $ # or start it with start
    $ sudo service redis-start start

    $ # launch celery
    $ workon invenio
    (invenio)$ celeryd -E -A invenio.celery.celery --workdir=$VIRTUAL_ENV

    $ # in a new terminal
    $ workon invenio
    (invenio)$ inveniomanage runserver
     * Running on http://0.0.0.0:4000/
     * Restarting with reloader


**Troubleshooting:** As a developer, you may want to use the provided
``Procfile`` with honcho (<https://pypi.python.org/pypi/honcho>). It
starts all the services at once with nice colors. Be default, it also runs
flower (<https://pypi.python.org/pypi/flower>) which offers a web interface
to monitor the *Celery* tasks.

    (invenio)$ pip install flower

When you have the servers running, it is possible to upload the demo records.

    $ # in a new terminal
    $ workon invenio
    (invenio)$ inveniomanage demosite populate

And you may now open your favourite web browser on <http://0.0.0.0:4000/>.

Optionally, if you are using Bash shell completion, then you may want to
register python argcomplete for inveniomanage.

    eval "$(register-python-argcomplete inveniomanage)"

Good luck, and thanks for choosing Invenio.

       - Invenio Development Team
         <info@invenio-software.org>
         <http://invenio-software.org/>


## Tips: 

### mkvirtualenv command not found

`$ find / -iname virtualenvwrapper.sh`

`/opt/python-2.7.6/bin/virtualenvwrapper.sh`

`$ source /opt/python-2.7.6/bin/virtualenvwrapper.sh`

### node command not found when running Bower/ Grunt

Do $ which nodejs and create a softlink to it named node in the same directory where nodejs is located. Note that some UNIX systems might have another utility called node already installed.

### Bower and Grunt not found:

`$ npm install -g grunt-cli bower`