# covid19-visualization
Visualization tool for SARS-CoV2 outbreak in India using GeoPandas and Bokeh

## **App deployment**

### 1. [Jupyter notebook](https://github.com/MoadComputer/covid19-visualization/blob/main/examples/India_SARS_CoV2.ipynb)

  **For Jupyter/JupyterHub/JupyterLab in AMD64/x86-64 Linux machines** 
    
  * Run the notebook by selecting from the menu: ```Kernel``` and  then: ```Restart Kernel and Run All Cells...```
  [![Jupyter how-to](https://raw.githubusercontent.com/MoadComputer/covid19-visualization/refs/heads/main/examples/Jupyer_howto.png)](https://github.com/MoadComputer/covid19-visualization/blob/main/examples/India_SARS_CoV2.ipynb)

  **For Jupyter in AARCH64 Linux machines**
    
  * Deploy Bokeh server for AARCH64 Linux using the cheatsheet below
  * Edit the first cell to: ```setup=False```
  * Run the notebook

  **For Jupyter in Windows machines**
   
  * Deploy Bokeh server using the cheatsheet below
  * Activate conda virtualenv: ```conda activate GeoPandas```
  * Install Jupyter and ipykernel: ```conda install -c conda-forge python=3 notebook ipykernel --yes```
  * Run Jupyter: ```jupyter notebook```
  * Edit the first cell to: ```setup=False```
  * Run the notebook

### 2. Bokeh server app

* Git clone the repositroy: ```git clone https://github.com/MoadComputer/covid19-visualization; cd covid19-visualization```
* Launch the Bokeh server: ```bokeh serve --show ./app/India_SARS_CoV2.py```
* Use ```session-token-expiration``` flag, to set the token expiration time in milli-seconds, if GitHub throttling or bandwidth issues with app loading is present: ```bokeh serve --session-token-expiration 9000 --show ./app/India_SARS_CoV2.py```
* Go to your browser location and the app will be served
  ![Bokeh static output](https://github.com/MoadComputer/covid19-visualization/raw/main/examples/India_SARS_CoV2_Bokeh_output.png)

## **Bokeh server deployment cheatsheet**

**For AMD64/x86-64 Linux users**

* Install git: ```apt install git```
* Clone the repo: ```git clone git clone https://github.com/MoadComputer/covid19-visualization; cd covid19-visualization```
* Use the requirements file to install dependencies: ```python3 -m pip install -r ./requirements.txt```

**For AARCH64 Linux users**

* Install build tools and CMake: ```apt install make clang llvm libc++-dev libc++abi-dev```
* Install ```llmvmlite``` for python3: ```python3 -m pip install llvmlite```
* Install ```libatlas-dev```: ```apt install libatlas-base-dev```
* Install AARCH64 linux dependencies: ```apt install libgdal-dev gdal-bin python3-gdal libtiff-dev  libsqlite3-dev sqlite```
* Clone and prepare PROJ repository for CMake: ```git clone https://github.com/OSGeo/PROJ; cd ./PROJ; ./autogen```
* Configure PROJ: ```./configure```
* Make and install PROJ: ```make; make install```
* Install pyproj: ```python3 -m pip install git+https://github.com/pyproj4/pyproj.git```
* Install pandas: ```apt install python3-pandas```
* Install app dependencies: ```python3 -m pip install fiona geopandas shapely bokeh --no-deps```
* Install ```altair```, ```tqdm```, ```vega-datasets```, ```visvalingamwyatt``` for Jupyter notebook examples and  GeoJSON minification: ```python -m pip install -r ./jupyter_notebook_requirements.txt```

**For Windows users (Using [Anaconda Python3](https://repo.anaconda.com/archive/Anaconda3-2026.07-1-Windows-x86_64.exe))**

* Update conda: ```conda update -n base -c defaults conda```
* Create virtual Anaconda3 environment: ```conda create -n GeoPandas -c conda-forge python=3.14.6 geopandas --yes```
* Activate virtual Anaconda3 environment: ```conda activate GeoPandas```
* Install git: ```conda install -n GeoPandas -c anaconda git```
* Install bokeh: ```conda install -n GeoPandas -c bokeh bokeh```
* Install matplolib: ```conda install -n GeoPandas -c conda-forge matplotlib descartes```
* Install ipympl: ```conda install -n GeoPandas -c conda-forge ipympl```
* Install nodejs: ```conda install -n GeoPandas -c anaconda nodejs```
* Install nbformat: ```conda install -n GeoPandas -c anaconda nbformat```
* Update nbformat: ```conda update nbformat```
* Install jupyter: ```conda install -n GeoPandas -c anaconda jupyter```
* Update jupyter: ```conda update jupyter```
* Install ```altair```, ```tqdm```, ```vega-datasets```, ```visvalingamwyatt``` for Jupyter notebook examples and  GeoJSON minification: ```python -m pip install -r ./jupyter_notebook_requirements.txt```
* Launch jupyter: ```python -m notebook```
* To remove the application: deactivate the virtual environment ```conda deactivate GeoPandas``` and run ```conda env remove --name GeoPandas```

## **The missing SARS-CoV2 statistical data points**
* From 1st July 2024 till 4th January 2025, due to the inability of the data handling script to manage the unannounced web-source migration of the publicly available SARS-CoV2 statistical data JSON file from: https://mohfw.gov.in to: https://covid19dashboard.mohfw.gov.in
* From 5th May 2026 onward, due to the lack of public availability of the SARS-CoV2 statistical data JSON file from MoHFW India, hosted at: https://covid19dashboard.mohfw.gov.in