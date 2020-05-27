
1. Install Anaconda [here](https://docs.continuum.io/anaconda/install/)

2. Create your first environment - this lets us create a sandboxed environment so that we can install packages:
Open up a Git Bash window, and type:
```conda create -n water_env python=3.6```
Follow and accept the prompts as necessary

3. *Activate* the environment - this tells conda which environment we'd like to use for this project
```source activate water_env```

4. Install packages for Jupyter notebooks and numpy
```conda install numpy jupyter```

5. Start running a jupyter notebook server on your machine
```jupyter notebook```

6. If it doesn't pop up immediately, go to http://localhost:8888 in a web browser, and try to create a new notebook (New--> Python 3)

7. Download a sample getting started notebook [here](https://jupyter.brynmawr.edu/services/public/dblank/CS245%20Programming%20Languages/2016-Fall/Labs/Chapter%2002%20-%20Introduction%20to%20Python.ipynb) and step through it - ```Shift+Enter``` will run a cell of code. 
