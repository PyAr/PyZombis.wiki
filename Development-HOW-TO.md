# Quick Start Tutorial

## Pre-requisites

You need to create a GitHub account and fork the project: 
https://docs.github.com/es/repositories/creating-and-managing-repositories/cloning-a-repository
<br>
<br>
![forking](https://user-images.githubusercontent.com/55462040/159157624-0224a9ca-c7c7-4d09-a825-3c147a1e4f4e.gif)



### Python interpreter

For Windows, download the installer from the official page: [www.python.org/downloads](https://www.python.org/downloads/release/python-3813/)

For Ubuntu:
```
sudo apt-get install python3.8 python3.8-venv
```

### Git

To clone the source code repository, you will need to install Git.
For windows, see instructions in https://github.com/git-guides/install-git

For Ubuntu:
```
sudo apt-get install git
```

## Dev environment

Download the source code (remember to use the URL for your fork):
```
git clone https://github.com/PyAr/PyZombis.git
cd PyZombis
```
<br>

![cloning](https://user-images.githubusercontent.com/55462040/159157657-d5fffecf-6e70-4e19-a1ac-a5260ac74c9d.gif)


Create a virtual environment:
```
# linux:
virtualenv .venv
# windows:
python3 -m venv .venv
        or
python -m venv .venv
```

Activate the virtual environment:
```
# linux:
. .venv/bin/activate
# windows:
.venv\Scripts\activate
```

Install the dependencies:
```
pip install -r requirements.txt
```

Finally, install End2End test framework (browsers):
```
python -m playwright install
```
<br>

![installation](https://user-images.githubusercontent.com/55462040/159157930-8b5e0585-89ce-4833-bfaa-ba05d0842386.gif)


Ubuntu needs some additional packages:
```
sudo apt-get install libatk1.0-0 libatk-bridge2.0-0 libxkbcommon0 libgbm1 libpango-1.0-0 libatspi2.0-0
```

## Build and serve the book

You need to activate the virtual environment (previous step)

To "compile" the code and create the interactive book pages, run:
```
runestone build
```

Then you can start a minimal webserver to browse the book at http://localhost:8080/
```
runestone serve
```
<br>

![runestone_bs](https://user-images.githubusercontent.com/55462040/159157938-eaf4e698-b7d1-460d-a929-6ad70d9101d0.gif)




## Run the tests

You need to activate the virtual environment (previous step)
You need to have running the webserver in background (see previous step)

```
pytest
```
<br>

![pytest](https://user-images.githubusercontent.com/55462040/159157890-e3b2fcf8-ed5f-4cfd-bf81-ff6ce7fe2f52.gif)

### Write a new E2E test:

Run the test generator to record your actions: https://playwright.dev/python/docs/codegen

```
playwright codegen http://localhost:8080/
```
<br>

![playwright](https://user-images.githubusercontent.com/55462040/159157883-16587fd6-2c36-46f1-a308-203ff8445ed7.gif)


## Creating a Pull Request

To submit your code, you need to 

* Create a branch (for example `my_first_branch`, name it appropiatelly)
* Commit your changes (with a message like "Fixes issue #..." with the ticket number)
* Push (upload) the changes to the remote repository

Recommended reading: https://docs.github.com/en/get-started/quickstart/contributing-to-projects

Example
```
git checkout -b my_first_branch
git commit -a -m "Fixes issue #101"
git push --set-upstream origin my_first_branch
```

If you created a new file, please include it before committing with `git add mynewfile.py`

Then, you can open a ticket for this branch in GitHub: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request