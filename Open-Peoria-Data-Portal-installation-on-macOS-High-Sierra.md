Tested with CKAN 2.8.3 on macOS 10.13.6

# Prerequisites

## 1. [Open the terminal](https://support.apple.com/guide/terminal/apd5265185d-f365-44cb-8b09-71a064a42125/2.8/mac/10.13)

## 2. Install build tools: 

 - [Python 2](https://docs.python-guide.org/starting/install/osx/)
 - [virtualenv](https://docs.python-guide.org/dev/virtualenvs/#lower-level-virtualenv)
 - [optional] [virtualenvwrapper](https://docs.python-guide.org/dev/virtualenvs/#lower-level-virtualenv)
 - [optional] [Homebrew](https://brew.sh/) or [MacPorts](https://www.macports.org/install.php) *

`*` these are free third-party package managers used to install some of CKAN's dependencies. Use Homebrew if you are new to software development. Use MacPorts if you are experienced with software development and don't mind installing [Xcode Command Line Tools.](https://developer.apple.com/download/more/)

## 3. [Setup Git](https://help.github.com/en/articles/set-up-git#setting-up-git)

## 4. Fork the [openpeoria/data-portal repo](https://github.com/openpeoria/data-portal)

- In the top-right corner of the page, click **Fork**. 

![fork button](https://help.github.com/assets/images/help/repository/fork_button.jpg)

## 5. Clone your forked repo

- On GitHub, navigate to your fork of the data-portal repository
- Under the repository name, click **Clone or download**

![clone repo](https://help.github.com/assets/images/help/repository/clone-repo-clone-url-button.png)

- In the Clone with HTTPs section, click the clipboard icon to copy the clone URL for the repository. 

![https clone](https://help.github.com/assets/images/help/repository/https-url-clone.png)

In your terminal, type the following commands

```bash
mkdir -p ~/Documents/Projects
cd ~/Documents/Projects
```

Type `git clone`, and then paste the URL you copied earlier. It will look like this, with your GitHub username instead of `YOUR-USERNAME`: `git clone https://github.com/YOUR-USERNAME/data-portal`

- Press **Enter**. Your local clone will be created.

# Installation

## 1. Create and activate a virtual environment

### If you installed `virtualenv` without `virtualenvwrapper`

In your terminal, type the following commands:

```bash
cd data-portal
virtualenv --no-site-packages --python=python2.7 venv
source venv/bin/activate
```

### If you installed `virtualenvwrapper`

Type the following instead:

```bash
cd data-portal
mkvirtualenv --no-site-packages --python=python2.7 ckan
workon ckan
```

## 2. Install requirements

In your terminal, type the following commands:

```bash
pip install setuptools==36.1
pip install -e git+https://github.com/ckan/ckan.git@ckan-2.8.3#egg=ckan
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
sudo mkdir -p /opt/local/var/db/postgresql11/defaultdb
sudo su postgres -c 'cd /opt/local/var/db/postgresql11 && /opt/local/lib/postgresql11/bin/initdb -D /opt/local/var/db/postgresql11/defaultdb'
```

## 4. Start PostgreSQL

Note: If you are using Postgres.app, make sure you have installed the [CLI Tools](https://postgresapp.com/documentation/cli-tools.html) first.

In your terminal, type the following command:

### If you installed Postgres.app

```bash
sudo -u postgres pg_ctl start
```

### If you installed Homebrew

```bash
sudo -u postgres pg_ctl start
```

### If you installed MacPorts

```bash
sudo -u postgres pg_ctl -D /opt/local/var/db/postgresql11/defaultdb start
sudo -u postgres /opt/local/lib/postgresql11/bin/pg_ctl -D /opt/local/var/db/postgresql11/defaultdb start
```

## 5. Create a PostgreSQL user

```bash
sudo -u postgres createuser -U postgres ckan_default
```

## 6. Create a PostgreSQL database

```bash
sudo -u postgres createdb -U postgres -O ckan_default ckan_default -E utf-8
```

Open `development.ini` and edit the following line to replace it with the password you chose above.

`sqlalchemy.url = postgresql://ckan_default:<pass>@localhost/ckan_default`

## 7. Create database tables

```bash
paster --plugin=ckan db init -c development.ini
```

You should see `Initialising DB: SUCCESS`

## 8. Start ckan

```bash
paster --plugin=ckan serve development.ini
```

You should see `serving on http://127.0.0.1:5000`

Open [http://127.0.0.1:5000](http://127.0.0.1:5000), and you should see the CKAN front page.

Reference: 
* [How to Install CKAN 1.7 on OS X 10.7 Lion](https://github.com/ckan/ckan/wiki/How-to-Install-CKAN-1.7-on-OS-X-10.7-Lion)
* [Installing CKAN from source](http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html)