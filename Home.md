# geoflow – R engine to orchestrate and run geospatial (meta)data workflows

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3138920.svg)](https://doi.org/10.5281/zenodo.3138920)

R engine to orchestrate and run geospatial (meta)data workflows


***
If you wish to sponsor ``geoflow``, do not hesitate to [contact me](mailto:emmanuel.blondel1@gmail.com)

Many thanks to the following organizations that have provided fundings for strenghtening the ``geoflow`` package:

<a href="https://en.ird.fr/"><img src="https://eblondel.github.io/assets/partners/ird.png" height="60"/></a>

***


**Table of contents**

[**1. Overview**](#package_overview)<br/>
[**2. Package status**](#package_status)<br/>
[**3. Credits**](#package_credits)<br/>
[**4. User guide**](#user_guide)<br/>
&nbsp;&nbsp;&nbsp;[4.1 How to install geoflow](#install_guide)<br/>
&nbsp;&nbsp;&nbsp;[4.2 How to use geoflow](#geoflow_execute)<br/>
&nbsp;&nbsp;&nbsp;[4.3 How to create a geoflow configuration file](#geoflow_config)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.1 Create manually a configuration file](#geoflow_config_manual)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.2 Use the configuration Shiny User Interface](#geoflow_config_shiny)<br/>
[**5. Issue reporting**](#package_issues)<br/>

<a name="package_overview"/>

### 1. Overview and vision
***

The principle of geoflow is to offer a simple framework in R to execute and orchestrate geospatial (meta)data management and publication tasks in an automated way.

<a name="package_status"/>

### 2. Development status
***

On GitHub under consolidation.

First version in CRAN expected end 2019.

<a name="package_credits"/>

### 3. Credits
***

(c) 2019, Emmanuel Blondel, Julien Barde, Wilfried Heintz

Package distributed under MIT license.

If you use ``geoflow``, w would be very grateful if you can add a citation in your published work. By citing ``geoflow``, beyond acknowledging the work, you contribute to make it more visible and guarantee its growing and sustainability. For citation, please use the DOI: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3138920.svg)](https://doi.org/10.5281/zenodo.3138920)

<a name="user_guide"/>

### 4. User guide
***

<a name="install_guide"/>

#### 4.1 How to install geoflow

For now, the package can be installed from Github
```R
install.packages("devtools")
```
Once the devtools package loaded, you can use the install_github to install ``geoflow``. By default, package will be installed from ``master`` which is the current version in development (likely to be unstable). 

```R
require("remotes")
install_github("eblondel/geoflow")
```

<a name="geoflow_execute"/>

#### 4.2 How to use geoflow in R

In R, using ``geoflow`` consists essentially in running the function ``executeWorkflow", which takes a single parameter: the name of a configuration file in JSON format:

```
executeWorkflow("config.json")
```

The workflow that is going to be executed is entirely described in a configuration file. The main preparatory work of the data manager will then to prepare the configuration file, depending on the tasks to perform.

> Note: It is planned to offer a shiny app interface, through geoflow, that will allow configure the workflow in a user-friendly manner (The shiny app will then take care of creating the appropriate JSON configuration file in a transparent way)

<a name="geoflow_config"/>

#### 4.3 How to create a geoflow configuration file

To create a geoflow configuration file, first let's describe how the configuration file is structured.

TODO

<a name="geoflow_config_manual"/>

##### 4.3.1 Create manually a configuration file

TODO

<a name="geoflow_config_shiny"/>

##### 4.3.2 Use the geoflow configuration Shiny User Interface

NOT YET AVAILABLE


<a name="package_issues"/>

### 5. Issue reporting
***

Issues can be reported at https://github.com/eblondel/geoflow/issues

