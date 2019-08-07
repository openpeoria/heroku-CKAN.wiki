Tested with CKAN 2.8.3 on macOS 10.13.6

# Prerequisites

## 1. [Open the terminal](https://support.apple.com/guide/terminal/apd5265185d-f365-44cb-8b09-71a064a42125/2.8/mac/10.13)

## 2. Install build tools: 

 - [Python 2](https://docs.python-guide.org/starting/install/osx/)
 - [virtualenv](https://docs.python-guide.org/dev/virtualenvs/#lower-level-virtualenv)
 - [optional] [virtualenvwrapper](https://docs.python-guide.org/dev/virtualenvs/#lower-level-virtualenv)
 - [optional] [Homebrew](https://brew.sh/) or [MacPorts](https://www.macports.org/install.php) *

`*` these are free third-party package managers used to install some of CKAN's dependencies. Use Homebrew if you are new to software development. Use MacPorts if you are experienced with software development and don't mind installing [Xcode Command Line Tools.](https://developer.apple.com/download/more/)

## 3. [Fork](https://help.github.com/en/articles/fork-a-repo#fork-an-example-repository) the [openpeoria/data-portal repo](https://github.com/openpeoria/data-portal).

## 4. Clone your forked repo

In your terminal, type the following commands

```bash
mkdir -p ~/Documents/Projects
cd ~/Documents/Projects
```

[Now follow these steps](https://help.github.com/en/articles/fork-a-repo#keep-your-fork-synced)

# Installation

## 1. Create and activate a virtual environment

### virtualenv

In your terminal, type the following commands:

```bash
cd data-portal
virtualenv -p /usr/bin/python2.7 venv
source venv/bin/activate
```

### virtualenvwrapper

If you have virtualenvwrapper, type the following instead:

```bash
cd data-portal
mkvirtualenv --no-site-packages --python=python2.7 ckan
workon ckan
```
## 2. Install requirements

In your terminal, type the following commands:

```bash
pip install -r dev-requirements.txt -r requirements.txt 
```
## 3. Install PostgreSQL

###  If you haven't installed either Homebrew or MacPorts

[Download Postgres.app](https://postgresapp.com/downloads.html)

### If you installed Homebrew

```bash
brew install postgresql
```

### If you installed MacPorts

In your terminal, type the following command:

```bash
sudo port install postgresql11 postgresql11-server
```

## 4. Find the PostgreSQL username

In your terminal, type the following command:

```bash
dscl . list /Users | grep postgres
```

You should see a value of either `postgres` or `_postgres`. Remember this value for the remaining steps.

## 5. Start PostgreSQL

Note: If you are using Postgres.app, make sure you have installed the [CLI Tools](https://postgresapp.com/documentation/cli-tools.html) first.

In your terminal, type the following command (you may need to replace the user with the one obtained above in step 4):

```bash
sudo -u postgres pg_ctl start
```

## 6. Create a PostgreSQL user

```bash
sudo -u postgres createuser -U postgres ckan_default
```

## 7. Create a PostgreSQL database

```bash
sudo -u postgres createdb -U postgres -O ckan_default ckan_default -E utf-8
```

Open `development.ini` and edit the following line to replace it with the password you chose above.

`sqlalchemy.url = postgresql://ckan_default:<pass>@localhost/ckan_default`

## 8. Create database tables

```bash
paster db init -c development.ini
```

You should see `Initialising DB: SUCCESS`

## 9. Start ckan

```bash
paster serve development.ini
```

You should see `serving on http://127.0.0.1:5000`

Open [http://127.0.0.1:5000](http://127.0.0.1:5000), and you should see the CKAN front page.

Reference: 
* [How to Install CKAN 1.7 on OS X 10.7 Lion](https://github.com/ckan/ckan/wiki/How-to-Install-CKAN-1.7-on-OS-X-10.7-Lion)
* [Installing CKAN from source](http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html)
* [Apache Solr](http://lucene.apache.org/solr/)