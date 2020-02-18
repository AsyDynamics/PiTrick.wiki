Install and configure:<br>
`sudo apt install virtualenv virtualenvwrapper` <br>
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

Or, use pip to install virtualenv etc:<br>
`pip install virtualenv virtualenvwrapper`<br>
`mkvirtualenv myenv`<br>
`mkvirtualenv -p /usr/local/bin/python3.5 py35`<br>
and the `mkproject` command will create a developing directory as well:<br>
`mkproject myproject`<br>
To work on certain env:<br>
`workon myenv`<br>
and to exit:<br>
`deactivate`<br>

other tips, check [here](https://howchoo.com/g/nwewzjmzmjc/a-guide-to-python-virtual-environments-with-virtualenvwrapper)<br>
`lsvirtualenv`<br>
`rmvirtualenv myenv`<br>
`lssitepackages`<br>
`wipeenv`