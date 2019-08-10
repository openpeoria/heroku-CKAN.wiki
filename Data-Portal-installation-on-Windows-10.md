Tested with CKAN 2.8.3 on Windows 10

# Prerequisites

![](https://www.lifewire.com/thmb/XpNsxaLX2gymPkvkGMdD_UwahDI=/960x0/filters:no_upscale():max_bytes(150000):strip_icc()/002_how-to-open-command-prompt-2618089-5c6467fbc9e77c0001566ec6.jpg)

## Open the PowerShell

1. Click the windows button in the lower-left corner of the screen
2. Type "power" into the search field
3. When the selection says "PowerShell", press **Enter**

## Install required software

### Python 2 (the CKAN data portal does not yet support Python 3)

1. Install Python 2.7 ([python-2.7.16.msi](https://www.python.org/ftp/python/2.7.16/python-2.7.16.msi) / [python-2.7.16.amd64.msi](https://www.python.org/ftp/python/2.7.16/python-2.7.16.amd64.msi))

2. Add the `Python27` directory to your `PATH` so your system has access to the Python commands by typing the following command in `powershell`:

```powershell
[Environment]::SetEnvironmentVariable("Path", "$env:Path;C:\Python27\;C:\Python27\Scripts\", "User")
```

## Open the Command Prompt

1. Click the windows button in the lower-left corner of the screen
2. Type "cmd" into the search field
3. When the selection says "Command Prompt", press **Enter**

3. Install `virtualenv` to manage your Python environments by typing the following command in the **Command Prompt**:

```bash
pip install virtualenv
```

### Git (distributed version control software)

1. install Git ([Git-2.22.0-32-bit.exe](https://github.com/git-for-windows/git/releases/download/v2.22.0.windows.1/Git-2.22.0-32-bit.exe) / [Git-2.22.0-64-bit.exe](https://github.com/git-for-windows/git/releases/download/v2.22.0.windows.1/Git-2.22.0-64-bit.exe))

2. Open the **Git Bash** desktop icon. The following steps must be completed by typing the commands in the **Git Bash**.

3. Set your name (replace `Your Name` with your first and last name, e.g., `Reuben Cummings`):

```bash
git config --global user.name "Your Name"
```

3. Set your commit email address (replace `your@email.address` with your email address, e.g., `reubano@gmail.com`):

Note: This should be the same email address you used to signup for your GitHub account

```bash
git config --global user.email "your@email.address"
```

4. Check that both configurations have been set correctly:

```bash
git config --global --list
```

### PostgreSQL (relational database)

1. install [pgadmin4-4.11-x86.exe](https://ftp.postgresql.org/pub/pgadmin/pgadmin4/v4.11/windows/pgadmin4-4.11-x86.exe)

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

4. Create a directory to hold the cloned project by typing the following commands in the **Git Bash**:

```bash
mkdir Projects
cd Projects
```

5. Type `git clone`, and then paste the URL you copied in step 3 above. It will look like `git clone https://github.com/YOUR-USERNAME/data-portal`, but with your GitHub username instead of `YOUR-USERNAME`.

6. Press **Enter**. Your local clone will be created.

# Portal Setup

## Python environment setup

The following steps must be completed by typing the commands in the **Command Prompt**.

1. Create and activate a virtual environment:

```bash
cd %USERPROFILE%\Projects\data-portal
virtualenv --no-site-packages --python=C:\Python27\python.exe venv
```



2. Close out the Command Prompt Window and then re-open it (this allows your environment variables to refresh)

3. Install required Python libraries

```bash
cd %USERPROFILE%\Projects\data-portal
venv\Scripts\activate
pip install -r requirements.txt -r dev-requirements.txt python-magic-bin
```

## Fanstatic setup

1. Patch the `fanstatic_resources.py` file to work with Windows directories by typing the following command in the **Git Bash**.

```bash
mv fanstatic_resources.py venv/src/ckan/ckan/lib/fanstatic_resources.py
```

## PostgreSQL setup

- Download PostgreSQL: [https://www.enterprisedb.com/thank-you-downloading-postgresql?anid=1256714](https://www.enterprisedb.com/thank-you-downloading-postgresql?anid=1256714)

 - Once the download is complete, launch it to begin installing PostgreSQL 11

- You will need to select a superuser password.  Remember it.
- Other than that, though, you can follow all of the defaults (especially port, don't change the port).
- When the installation is finished uncheck 'Launch Stack Builder at exit"
- If you do launch Stack Builder, just exit without adding any additional components.

### Start the pgAdmin tool

1. The installation will have created a new program group called "PostgreSQL 11".  Within that program group, launch "pgAdmin 4".  This will launch the admin tool in your browser.  It will ask for a master password.  The password you remembered from earlier may not work, so you may need to reset the master password.

![](https://linuxhint.com/wp-content/uploads/2018/06/p1-2.png)

### Create a PostgreSQL user

1. Navigate to **Servers -> Databases -> Login/Group Roles** from the left-hand side tree control 

2. Right click on **Login/Group Roles**, select **Create**, and click on **Login/Group Roles… **

3. In the dialog box, type `ckan_default` in **Name** field

4. Click on the **Definition** tab and enter a user password

![](https://linuxhint.com/wp-content/uploads/2018/06/p3-2.png)

5. Click on **Privileges** tab and enable the permission for `Can login?`

![](https://linuxhint.com/wp-content/uploads/2018/06/p4-2.png)

6. Click **Save**

### Create a PostgreSQL database

1. Right click on **Databases**, select **Create**, and click **Database…**

2. In the dialog box, type `ckan_default` in **Database** field

3. In the dialog box, select `ckan_default` as the **Owner**

## PostgreSQL initialization

The following steps must be completed by typing the commands in the **Command Prompt**.

1. Open the `development.ini` file and edit line 47 

`sqlalchemy.url = postgresql://ckan_default:password@localhost/ckan_default`

to replace `password` with the password you chose in step 3 above.

```bash
Notepad development.ini
```

2. Create database tables

```bash
paster --plugin=ckan db init -c development.ini
```

You should see `Initialising DB: SUCCESS`

6. Start ckan

```bash
paster --plugin=ckan serve development.ini
```

You should see `serving on http://127.0.0.1:5000`

7. Open [http://localhost:5000](http://localhost:5000), and you should see the CKAN front page.

Reference: 
* [How to Install CKAN 2.5.2 on Windows 7](https://github.com/ckan/ckan/wiki/How-to-Install-CKAN-2.5.2-on-Windows-7)
* [Installing CKAN from source](http://docs.ckan.org/en/latest/maintaining/installing/install-from-source.html)
* [The Hitchhiker’s Guide to Python!](https://docs.python-guide.org/)
* [PGAdmin4 Tutorial Beginners](https://linuxhint.com/pgadmin4_tutorial_beginners/)