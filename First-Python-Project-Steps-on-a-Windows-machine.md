# First Python Project Steps on a Windows machine

Some steps to help other folks who wants to develop application in Python and Github while running Windows.

I will assume you have a Github account setup already. If not, yield for [help](https://help.github.com/desktop/guides/getting-started/)! 

1. Install Vagrant and Virtual Box (google it... they will save your life as soon as you know them. Also, this step is quite long to perform, so take it slow)

2. Create a new folder with your project name and execute

> mkdir SuperDiffer
> cd SuperDiffer
> vagrant init

3. Create a bootstrap.sh to hold your new machine installation steps (or copy mine)

4. Modify the Vagrantfile to use your bootstrap.sh (or copy mine)

5. Whenever you're ready, raise your machine with

> vagrant up

5.1 if something went wrong and you need to run bootstrap.sh again, run

> vagrant provision

5.2 if something went **really** wrong and you need to run bootstrap.sh again, run

> vagrant reload --provision

6. Create a README.md file, an AUTHORS file and a LICENSE file (MIT is a good one to start, see http://choosealicense.com/licenses/)

7. Download Github Desktop

7.1 the desktop application is terrible, but the MINGW32 console on Git Shell application helps a lot !

8. Open your Git Shell aplication init your repository and add github as a remote

> cd SuperDiffer 
> git init
> git remote add origin https://github.com/**user**/**repo**.git
> git add .
> git commit -m "First commit"
> git push -u origin master

9. Start rocking !

9.1 Don't get excited and throw yourself out in the Django (badumts!) - try Flask first. See on [http://flask.pocoo.org/](http://flask.pocoo.org/) more details.

9.2 I deeply recommend nose2 as a testing helper, coverage reporter and all - more details on [here](http://nose2.readthedocs.io/en/latest/getting_started.html).

9.3 Start to know VirtualEnv and creating a good setup.py - if not for the purpose of caring with others, it helped me a lot to run TravisCI smoothly !

### God references

https://jeffknupp.com/blog/2013/08/16/open-sourcing-a-python-project-the-right-way/

https://pythonhosted.org/an_example_pypi_project/setuptools.html

https://www.dabapps.com/blog/introduction-to-pip-and-virtualenv-python/
