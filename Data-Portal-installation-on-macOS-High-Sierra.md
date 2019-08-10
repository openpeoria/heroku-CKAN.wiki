Tested with CKAN 2.8.3 on macOS 10.13.6

# Prerequisites

## Open the terminal

1. Click the magnifying glass in the upper-right corner of the menu bar, or press Command-Space bar. (Spotlight Search)

![](https://support.apple.com/library/content/dam/edam/applecare/images/en_US/macos/highsierra/macos-high-sierra-menu-bar-spotlight-crop.jpg)

2. Type "Terminal" into the search field
3. When the selection says "Terminal.app", press **Enter**

## Install build tools

### Xcode Command Line Tools (gives your mac a C compiler)

1. In your terminal, type the following command:

```bash
xcode-select --install
```

### Homebrew (third-party macOS package manager)

#### install 

1. In your terminal, type the following command:

```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

2. The script will explain what changes it will make and prompt you before the installation begins.

#### configure 

Now you will update your `PATH` environment variable so your system has access to the Homebrew commands

3. Ensure you have `~/.profile` file by typing the following command in your terminal:

```bash
touch ~/.profile
```

4. Add the Homebrew directory to your `PATH` by typing the following command in your terminal

```bash
echo "export PATH=\"/usr/local/bin:/usr/local/sbin:$PATH\"" >> ~/.profile
```

## Install required software

### Python 2 (the CKAN data portal does not yet support Python 3)

1. Install Python 2.7

```bash
brew install python@2
```

2. Add the `python@2` directory to your `PATH` so your system has access to the Python commands

```bash
echo "export PATH=\"/usr/local/opt/python@2/libexec/bin:$PATH\"" >> ~/.profile
```

3. Install `virtualenv` to manage your Python environments

```bash
pip install virtualenv
```

### Git (distributed version control software)

1. install Git

```bash
brew install git
```

2. Set your name (replace `Your Name` with your first and last name, e.g., `Reuben Cummings`)

```bash
git config --global user.name "Your Name"
```

3. Set your commit email address (replace `your@email.address` with your email address, e.g., `reubano@gmail.com`). 

Note: This should be the same email address you used to signup for your GitHub account

```bash
git config --global user.email "your@email.address"
```

4. Check that both configurations have been set correctly

```bash
git config --global --list
```

### PostgreSQL (relational database)

1. install

```bash
brew install postgresql@10
```

### Magic (implementation of the file command)

1. install libmagic

```bash
brew install libmagic
```

# Git and GitHub

## Fork the `openpeoria/data-portal` repo

1. In the top-right corner of the [repo page](https://github.com/openpeoria/data-portal), click **Fork**. 

![fork button](https://help.github.com/assets/images/help/repository/fork_button.jpg)

## Clone your forked repo

1. On GitHub, navigate to **your** fork of the data-portal repository, e.g., `https://github.com/yourusername/data-portal`

2. Under the repository name, click **Clone or download**

![clone repo](https://help.github.com/assets/images/help/repository/clone-repo-clone-url-button.png)

3. In the Clone with HTTPs section, click the clipboard icon to copy the clone URL for the repository. 

![https clone](https://help.github.com/assets/images/help/repository/https-url-clone.png)

4. Create a directory to hold the cloned project

```bash
mkdir -p ~/Documents/Projects
cd ~/Documents/Projects
```

5. Type `git clone`, and then paste the URL you copied in step 3 above. It will look like `git clone https://github.com/YOUR-USERNAME/data-portal`, but with your GitHub username instead of `YOUR-USERNAME`

6. Press **Enter**. Your local clone will be created.

# Portal Setup

## Python environment setup

1. Create and activate a virtual environment

```bash
cd data-portal
virtualenv --no-site-packages --python=python2.7 venv
source venv/bin/activate
```

2. Install required Python libraries

```bash
pip install -r requirements.txt -r dev-requirements.txt 
```

## PostgreSQL setup

1. start the server

```bash
sudo pg_ctl -D /usr/local/var/postgres start
```

2. Create a PostgreSQL user

```bash
sudo createuser -U postgres ckan_default
```

3. Create a PostgreSQL database

```bash
sudo createdb -U postgres -O ckan_default ckan_default -E utf-8
```

4. Open the `development.ini` file and edit line 47 

`sqlalchemy.url = postgresql://ckan_default:password@localhost/ckan_default`

to remove `:password` so that it looks like this 

`sqlalchemy.url = postgresql://ckan_default@localhost/ckan_default`

Note: if you created a database password, replace `password` with your password.

```bash
open development.ini
```

5. Create database tables

```bash
paster --plugin=ckan db init -c development.ini
```

You should see `Initialising DB: SUCCESS`

6. Start ckan

```bash
paster --plugin=ckan serve development.ini
```

You should see `serving on http://127.0.0.1:5000`

7. Open [http://127.0.0.1:5000](http://127.0.0.1:5000), and you should see the CKAN front page.

8. If you get an error similar to the following:

In the browser: `Internal Server Error`
In the terminal: `OSError: [Errno 13] Permission denied: '/tmp/default/session...'`

You need to modify the directory permissions:

```bash
cd /tmp/default
sudo chmod -R 755 session
```



Reference: 
* [How to Install CKAN 1.7 on OS X 10.7 Lion](https://github.com/ckan/ckan/wiki/How-to-Install-CKAN-1.7-on-OS-X-10.7-Lion)
* [Installing CKAN from source](http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html)
* [The Hitchhiker’s Guide to Python!](https://docs.python-guide.org/)