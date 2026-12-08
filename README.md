---
Creation: "2026-06-12 12:55"
tags:
  - "#ToLink"
  - "#ToDo"
  - "#ToTag"
Description:
Score:
---
---
pipenv is surprisingly simple. If I had only known about it after I finished at Ironhack. I think I have some advantage of understanding now that I have more experience with the system. But a first we need to understand virtual environments in python.

Venv is the name of the module that does something surprisingly simply. It creates a directory inside the project directory with the name provided as an argument to the modules when it is run
python3 -m venv .venv
Here the venv modules creates a .venv directory and then it copies the version of python from system (I dont know where it gets version reference) but it gives it a clean pip library.
The clean pip library is the real reason you want to use venv. 
Once .venv is initialised with a python binary and clean pip library you can activate the venv
with
source .venv/bin/activate
which runs a script that simply edit .venv/bin into you PATH environment variable
it is as simple as that.

![Image of venv](assets/venv.png)

---
#### Sources
https://docs.python-guide.org/dev/virtualenvs/


