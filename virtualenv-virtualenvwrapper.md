Install and configure:<br>
`sudo apt-get install virtualenv` <br>
`sudo apt install virtualenvwrapper`<br>
`echo "source /usr/share/virtualenvwrapper/virtualenvwrapper.sh" >> ~/.bashrc`<br>
`export WORKON_HOME=~/.virtualenvs`<br>
`mkdir $WORKON_HOME`<br>
`echo "export WORKON_HOME=$WORKON_HOME" >> ~/.bashrc`<br>
`echo "export PIP_VIRTUALENV_BASE=$WORKON_HOME" >> ~/.bashrc`<br>
`source ~/.bashrc`<br>

Usage:<br>
`mkvirtualenv -p python2.7 test`<br>
if it shows the path to python does not exist, try speicify it: <br>
`mkvirtualenv --python=/usr/bin/python* test` <br>
`workon test`<br>
`deactivate`<br>
`rmvirtualenv test`<br>

In sublime:<br>
ctrl+shift+p -> virtualenv activae -> choose the one<br>
check: https://askubuntu.com/a/244642