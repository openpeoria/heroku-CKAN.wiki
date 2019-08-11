Tested with CKAN 2.8.3 on Ubuntu 18.04.3

# Prerequisites

## Install required software

### Python 2 (the CKAN data portal does not yet support Python 3)

1. Install Python 2.7

```bash
sudo apt-get install python-dev python-pip 
```

3. Install `virtualenv` to manage your Python environments

```bash
sudo apt-get install python-virtualenv
```

### Git (distributed version control software)

1. install Git

```bash
sudo apt-get install git-core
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
sudo apt-get install postgresql libpq-dev
```

### Magic (implementation of the file command)

1. install libmagic

```bash
sudo apt-get install libmagic-dev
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

1. Start the server

```bash
sudo service postgresql start
```

2. Create a PostgreSQL user

```bash
sudo -u postgres createuser -U postgres ckan_default
```
3. By default, the user will be created without a password, so you need to create one.

```bash
sudo -u postgres psql -c "ALTER USER ckan_default WITH PASSWORD 'your_password';"
```

4. Open the `development.ini` file and edit line 47, replacing `password` with the password you have created in step 3.

`sqlalchemy.url = postgresql://ckan_default:password@localhost/ckan_default`


5. Create a PostgreSQL database

```bash
sudo -u postgres createdb -U postgres -O ckan_default ckan_default -E utf-8
```


6. Create database tables

```bash
paster --plugin=ckan db init -c development.ini
```

You should see `Initialising DB: SUCCESS` message.

7. Start ckan

```bash
paster --plugin=ckan serve development.ini
```

You should see `serving on http://127.0.0.1:5000` message.

8. Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser and you should see the CKAN front page.

Reference: 
* [Installing CKAN from source](http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html)

Going forward, whenever you want to be able to open CKAN page in your browser you will need to have your PostgreSQL service and your CKAN services to be running. This means that you will need to run the two commands from Step 1 and Step 7 in your CLI from your local  `data-portal` directory.

```bash
sudo service postgresql start
```

```bash
paster --plugin=ckan serve development.ini
```

Read more about how to work with CKAN CLI * [here](https://docs.ckan.org/en/2.8/maintaining/paster.html)

After running these two commands keep your CLI window open for the duration of time while you are browsing the CKAN page.

When you are done browsing just close the page and if you don't need the PstgreSQL service to be up, run the command to stop the service.

```bash
sudo service postgresql stop
```