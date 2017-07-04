
## Install virtualenv and virtualenvwrapper on Ubuntu
### Open a terminal and install the following packages.

> sudo apt-get install python-pip python-dev build-essential

> sudo pip install virtualenv virtualenvwrapper

> sudo pip install --upgrade pip

### Setup virtualenvwrapper in ~/.bashrc.

> cp ~/.bashrc ~/.bashrc-org

> printf '\n%s\n%s\n%s' '# virtualenv' 'export WORKON_HOME=~/virtualenvs' \
> 'source /usr/local/bin/virtualenvwrapper.sh' >> ~/.bashrc

### Enable the virtual environment.

> source ~/.bashrc

> mkdir -p $WORKON_HOME

> mkvirtualenv api_name

### To deactivate the api virtual environment, run the following command:

> deactivate

### To enable the api virtual environment, run the following command:

> workon api_name
