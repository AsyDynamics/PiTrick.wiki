# Virtualenv

A very good article to give a hands on of virtualenvwrapper: <br>
**Understanding Virtual Environments in Python** <br>
https://code.tutsplus.com/tutorials/understanding-virtual-environments-in-python--cms-28272

# Save output of command window into local file
**tee** - capture command output while also viewing it live <br>
command | tee ~/outputfile.txt <br>
command |& tee ~/outputfile.txt  (catch stderr as well) <br>
Command > outputFile.txt <br>
Command >> outputFile.txt (append data) <br>