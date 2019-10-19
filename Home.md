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
&nbsp;&nbsp;&nbsp;[4.3 Description of a geoflow configuration](#geoflow_config)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.3.1 Overall structure](#geoflow_config_structure)<br/>
&nbsp;&nbsp;&nbsp;[4.4 How to create a geoflow configuration file](#geoflow_config_create)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.4.1 Create manually a configuration file](#geoflow_config_manual)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[4.4.2 Use the configuration Shiny User Interface](#geoflow_config_shiny)<br/>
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

#### 4.3 Description of a geoflow configuration

Before creating a configuration file first let's describe how the ``geoflow`` is structured and what are the key concepts.

<a name="geoflow_config_structure"/>

##### 4.3.1 Overall structure

A geoflow configuration contains several parts (some that are optional) that are defined here below.

Name | Definition | Optional/Required
-----|------------|-------------------
[**id**](#geoflow_config_id)|A string identifier/name for the workflow|Required
[**mode**](#geoflow_config_mode)|A string, either 'raw' or 'entity' that defines the workflow mode: <br>* _raw_ mode: simple mode that allows to trigger basic tasks with R (known in geoflow as _actions_) in sequential way. This mode can be used by users that just want to chain R scripts. <br>* _entity_ mode: mode were all the _actions_ will be performed based on a set of entities. In geoflow, an ``entity`` includes both metadata and data elements. In most of cases, an _entity_ will describe a dataset for which we want to perform actions such as metadata handling/publishing in a web metadata catalogue, spatialdata upload in Geoserver, etc etc. With this mode, ``geoflow`` will take each _entity_ for which a set of _actions_ will be executed.|Required
[**metadata**](#geoflow_config_metadata)|Part where the _entity_ set is defined, to be used for executing actions in mode _entity_.|Required with _entity_ mode
[**software**](#geoflow_config_software)|Part where the software to interact with will be defined. It can be a software from where the user wants to get data, or a software where to publish data using [geoflow](https://github.com/eblondel/geoflow) e.g. a GeoNetwork metadata catalogue, a GeoServer, etc.|Optional
[**actions**](#geoflow_config_actions)|Part where the _actions_ to use are defined. These can be source R scripts in case of the _raw_ mode, or entity-based actions in case of mode _entity_. An action put in the list can be enabled/disabled and parameterized with a set of options that is specific to each action.|Required
[**profile**](#geoflow_config_profile)|Global metadata workflow. Information that is common to all entities in case of mode _entity_, and that can be exploited in some of the actions. e.g. add a project logo for all dataset descriptions.|Optional
[**options**](#geoflow_config_options)|Global workflow options|Optional

<a name="geoflow_config_create"/>

#### 4.4 How to create a geoflow configuration file

<a name="geoflow_config_manual"/>

##### 4.4.1 Create manually a configuration file

If we take the different blocks that define the structure of a geoflow configuration (as introduced in section 4.3), the skeleton of the JSON configuration file will be then as follows:

```{json}
{
  "id": "my-workflow",
  "mode": "entity",
  "metadata": { <metadata sources defined here> },
  "software": [ <pieces of software defined here> ],
  "actions": [ <actions defined here>  ],
  "profile": { <global profile (metadata) defined here> },
  "options": { <global options defined here> },
}
```

TODO

<a name="geoflow_config_shiny"/>

##### 4.4.2 Use the geoflow configuration Shiny User Interface

NOT YET AVAILABLE


<a name="package_issues"/>

### 5. Issue reporting
***

Issues can be reported at https://github.com/eblondel/geoflow/issues

