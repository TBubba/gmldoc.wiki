# Installation  

Disclaimer: *I'm not very familiar with the Python language or how it operates. This installation wiki is based on my personal interpretation and may not accurately describe what things are or how they work. However, it was enough for me to install and run the library from scratch. Also, I did it on Windows 7 and have no real idea how to do it on other operating systems.*

### Requirements  
You will need [**Python**](https://www.python.org/downloads/) (2.x), [**Jinja2**](http://jinja.pocoo.org/docs/dev/intro/#installation) (a python package) and the [**SASS**](http://sass-lang.com/install) compiler.

### Installation (Python)
Download and install [**Python**](https://www.python.org/downloads/) (2.x). If you are running it on Windows, then add it to the [**PATH**](http://superuser.com/questions/284342/what-are-path-and-other-environment-variables-and-how-can-i-set-or-use-them#answer-284351). This will come in handy when running python scripts in the future.

Download and install [**pip**](https://pip.pypa.io/en/stable/installing/#installing-with-get-pip-py). This makes downloading other packages easier. *(optional, but strongly recommended)*

Download and install [**Jinja2**](http://jinja.pocoo.org/docs/dev/intro/). If you installed pip, then this will be a cakewalk.

Add relevant paths to [**PYTHONPATH**](http://stackoverflow.com/questions/3701646/how-to-add-to-the-pythonpath-in-windows-7#answer-17176423). If you are on Windows, then you can edit it the same way you edit **PATH**.

Add the following (or corresponding, depending on your settings and version) paths to the **PYTHONPATH**, if you haven't already.

``C:\Python27;C:\Python27\Lib;C:\Python27\Lib\site-packages;`` 

### Installation (SASS)
Follow the "Command line" guide for your operating system on [**Sass**](http://sass-lang.com/install)'s website. That's all.