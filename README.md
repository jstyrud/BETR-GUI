# BETR-GUI
This is the project repository for the paper 

**Design and Evaluation of an Assisted Programming Interface for Behavior Trees in Robotics**

A preview version can be found at:
https://arxiv.org/abs/2602.09772

## Installation instructions
Create a project folder, clone this repo and install requirements
```
git clone https://github.com/jstyrud/BETR-GUI
```

A slightly adapted version of hypermapper needed:
```
git clone https://github.com/anonforreviewonly/hypermapper/tree/hypermapper-v3
cd hypermapper
pip install -e .
cd ..
```

Py_trees:
```
git clone https://github.com/jstyrud/py_trees
cd py_trees
pip install -e .
```
Install graphviz: https://graphviz.org/download/

### Install any missing requirements
pip install -r requirements.txt

The requirements file above is based on a pip freeze from the environment used for the experiments.

## Execution
The GUI is started by running
python bt_gui/gui_main.py