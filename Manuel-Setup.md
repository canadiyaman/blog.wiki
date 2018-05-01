**INSTALLATION STEPS**

**1. System Update**

 * `sudo apt-get update`

**2. Language settings**
 * `export LC_CTYPE=en_US.UTF-8`
 *  `export LC_ALL=en_US.UTF-8`
 * `export LANGUAGE=en_US.UTF-8`
 * `export LANG=en_US.UTF-8`
 * `locale-gen en_US.UTF-8`
 * `dpkg-reconfigure locales`

**3. Git Setup**
  * `sudo apt-get install git`
  * `git config --global user.name "Can Adıyaman"`
  * `git config --global user.email 123@mail.com`

**4. Download Project ( _You can create special folder for the project with `mkdir project` code_ )**
  * `git clone https://github.com/canadiyaman/blog.git`

**5. Ubuntu Packages**
  * `sudo apt-get install $(grep -vE "^\s*#" req.apt  | tr "\n" " ")`

**6. Redis Setup**
  * `sudo apt-get install build-essential tcl`
  * `cd /tmp` ( _We are installing the source codes on the /tmp folder because we don't need that codes after de installation_ )
  * `curl -O http://download.redis.io/redis-stable.tar.gz`
  * `tar xzvf redis-stable.tar.gz`
  * `cd redis-stable`
  * `make`
  * `make test`
  * `sudo make install`
  * `cd utils`
  * `sudo ./install_server.sh`
  * _For the test use_ `redis-cli ping` _code and if you get a "PONG" answer, everything is cool_
  * `sudo update-rc.d redis_6379 defaults`

**7. Virtual Environment Setup**
  * `sudo pip install virtualenvwrapper`
  * `source ~/.bashrc`
  * `nano ~/.bashrc`
    ```
      export WORKON_HOME=$HOME/.virtualenvs 
      source /usr/local/bin/virtualenvwrapper.sh
    ``` 
  * ( _After added these codes on the .bashrc file save and exit with CTRL + X - SHIFT + Y shortcuts_ )
  * `source ~/.bashrc`
  * `mkvirtualenv --python=python3 blog`
  * `nano ~/.virtualenvs/blog/bin/postactivate`
     ```
     export DJANGO_SETTINGS_MODULE="blog.settings"
     ``` 
  * ( _Add these code and exit with CTRL + X - SHIFT + Y shortcuts:_ ) 
  * `deactivate`
  * `workon blog`

**8. Project Packages Setup**
  * `pip install -r req.txt`

**9. Prepare ".Env" File**
  * `sudo cp .envfile .env`
  * `sudo nano .env`
  * ( _You should set this file to your server settings_ )

**10. Copy The Static Files On The Project**
  * `./manage.py collectstatic`

**11.Database Settings**
  * `sudo -i -u postgres`
  * `CREATE DATABASE databse_name;`
  * `CREATE USER user_name WITH PASSWORD 'password';`
  * `ALTER ROLE user_name CREATEROLE SUPERUSER;`
  * `ALTER ROLE user_name CREATEROLE LOGIN;`
  * `GRANT ALL PRIVILEGES ON database_name TO user_name;`
  * `\q`
  * `./manage.py migrate`
