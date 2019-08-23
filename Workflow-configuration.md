[geoflow](https://github.com/eblondel/geoflow) relies on the definition of workflow which is handled by a single [JSON](https://en.wikipedia.org/wiki/JSON) file, that should be customized by the data manager according to his/her needs.

# Overall structure

The configuration file contains several parts (some that are optional) that are defined here below.

Name | Definition | Optional/Required
-----|------------|-------------------
[**id**](#geoflow_config_id)|A string identifier/name for the workflow|Required
[**mode**](#geoflow_config_mode)|A string, either 'entity' or 'raw' that defines the workflow mode. The mode _raw_ is a simple mode that allows to trigger simple scripts (known in geoflow as _actions_) in sequential way. The mode _entity_ is a mode were all the actions will be performed based on a set of entities, usually describing datasets for which we want to perform actions such as publishing, metadata handling, etc.|Required
[**metadata**](#geoflow_config_metadata)|Part that defines the reference entities used for executing actions in mode _entity_|Required if mode _entity_
[**software**](#geoflow_config_software)|Part where the software to interact with will be defined. It can be a software from where the user wants to get data, or a software where to publish data using [geoflow](https://github.com/eblondel/geoflow) e.g. a GeoNetwork metadata catalogue, a GeoServer, etc.|Optional
[**actions**](#geoflow_config_actions)|Part where the actions to use are defined. These can be source R scripts in case of mode _raw_, or entity-based actions in case of mode _entity_. An action put in the list can be enabled/disabled and parameterized with a set of options that is specific to each action.|Required
[**profile**](#geoflow_config_profile)|Global metadata workflow. Information that is common to all entities in case of mode _entity_, and that can be exploited in some of the actions. e.g. add a project logo for all dataset descriptions.|Optional
[**options**](#geoflow_config_options)|Global workflow options|Optional

The skeleton of the JSON configuration file will be then as follows:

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

# Configuration parts

<a name="geoflow_config_id"/>

## id

This is a just simple string that identifies the user workflow. This string will be referenced in the logs of each workflow execution, and can be useful in case the user handles multiples flows with different configurations (e.g. one workflow per project).

<a name="geoflow_config_mode"/>

## mode

At its earliest stage, [geoflow](https://github.com/eblondel/geoflow) was designed to chain a set of processings handled by different scripts. This is known as _raw_ mode, where the user just wants to use geoflow to chain some tasks with a set of R scripts.

In order to facilitate the management of datasets within Spatial Data Infrastructures (SDI), including their processing, publication and description with proper metadata, a new mode called _entity_ was introduced. The concept of _entity_ refers to the description of a dataset or subset of it for which the user wants to perform actions. In this mode, each action defined in geoflow will be executed for each entity of the list of entities that will be defined in the [**metadata**](#geoflow_config_metadata) configuration part. 

<a name="geoflow_config_metadata"/>

## metadata

The metadata part is the section of the workflow configuration where to define the sources of metadata content. Such content is split into two categories:
* _entities_: source for the list of entities, where each _entity_ represents the metadata
* _contacts_: source for the directory of contacts, referenced with roles in the dataset metadata

Whether is for _entities_ or _contacts_, the configuration consists in declaring the ``source`` (a file or URL) and the ``handler``, ie the source format.

The sources of _entities_ and _contacts_ can be handled for different ``handlers`` (for the timebeing ``gsheet`` - for Google spreadsheets, ``csv`` or ``excel`` files). The list of ``entity`` and ``contact`` handlers can be retrieved in R with ``list_entity_handlers()`` and ``list_contact_handlers()``. For the time being, [geoflow](https://github.com/eblondel/geoflow) provides basic format handlers, but the list of handlers is expected to be extended, eg LDAP handler for contacts.

JSON snippet for _entities_:

```{json}
    "entities": {
      "handler": "gsheet",
      "source": "https://docs.google.com/spreadsheets/d/1iG7i3CE0W9zVM3QxWfCjoYbqj1dQvKsMnER6kqwDiqM/edit?usp=sharing"
    }
```

JSON snippet for _contacts_:

```{json}
    "contacts" : {
      "handler": "gsheet",
      "source": "https://docs.google.com/spreadsheets/d/144NmGsikdIRE578IN0McK9uZEUHZdBuZcGy1pJS6nAg/edit?usp=sharing"
    }
```

JSON snippet for the metadata part (including _entities_ and _contacts_)

```{json}
  "metadata": {
    "entities": {
      "handler": "gsheet",
      "source": "https://docs.google.com/spreadsheets/d/1iG7i3CE0W9zVM3QxWfCjoYbqj1dQvKsMnER6kqwDiqM/edit?usp=sharing"
    },
    "contacts" : {
      "handler": "gsheet",
      "source": "https://docs.google.com/spreadsheets/d/144NmGsikdIRE578IN0McK9uZEUHZdBuZcGy1pJS6nAg/edit?usp=sharing"
    }
  }
```

It is possible to use a custom ``handler`` function provided by user. For this,  the ``handler`` should be the name of the R function to be provided by an R script. The R script must be defined in a extra property named "script". In this configuration, the source property becomes optional (it could be hardcoded in the user's ``handler``).

JSON snippet for custom contact LDAP ``handler``:

```{json}
    "contacts" : {
      "handler": "my_ldap_function_to_load_contacts",
      "source": "my_ldap_endpoint",
      "script": "my_ldap_script.R"
    }
```

<a name="geoflow_config_software"/>

## software

The ``software`` part of the configuration consists in listing the pieces of software needed for the workflow. Since it is a list of software, the base JSON definition will be an array (using square brackets):

```{json}
"software": [
     <here will be listed the pieces of software>
]
```

### List of software managed by geoflow

By default [geoflow](https://github.com/eblondel/geoflow) manages specific software to interact with. These software are essentially R interfaces to web-applications / software APIs. The list of software managed by geoflow can be retrieved in R with ``list_software()``:

|software_type |definition                                                                |
|:-------------|:-------------------------------------------------------------------------|
|csw           |OGC Catalogue Service for the Web (CSW) client powered by 'ows4R' package |
|wfs           |OGC Web Feature Service (WFS) client powered by 'ows4R' package           |
|geonetwork    |GeoNetwork API Client, powered by 'geonapi' package                       |
|geoserver     |GeoServer REST API Client, powered by 'geosapi' package                   |
|zenodo        |Zenodo client powered by 'zen4R' package                                  |

### How to configure a software

To configure a piece of software, the latter should be provided with various elements:
* an **id**: it should be a user string id to identify the software in question.
* a **type**: string, either "input" (software to use as _source_, to fetch data) or "output" (software to use as _target_, to publish/manage data)
* a **software_type**: a string identifying the software types as managed by geoflow (see above table). For example, to declare a GeoServer software, the ``software_type`` "geoserver" will be used.
* a set of **parameters**: that depend on the type of software configured. For the software managed by geoflow, it is possible to interrogate geoflow to know which parameters are needed given a ``software_type`` by doing in R ``list_software_parameters(<software_type>)`` (e.g. for GeoServer type in R ``list_software_parameters("geoserver")``
* a set of **properties**: that depend on the type of software configured. Those are extra configuration elements to use with the software considered. For the software managed by geoflow, it is possible to interrogate geoflow to know which properties can be used fiven a ``software_type`` by doint in R ``list_software_properties(<software_type>)`` (e.g. for Geoserver type in R ``list_software_properties("geoserver")``)

Let's look at a ``geoserver`` software declaration:

```{r}
list_software_parameters("geoserver")
```
These are the ``parameters`` that need to be declared in order to interact with the Geoserver software:

|name   |definition                                                    |
|:------|:-------------------------------------------------------------|
|url    |GeoServer application URL                                     |
|user   |Username for GeoServer authentication                         |
|pwd    |Password for GeoServer authentication                         |
|logger |Level for 'geosapi' logger messages (NULL, 'INFO' or 'DEBUG') |

```{r}
list_software_properties("geoserver")
```

These are the ```properties```that need to be declared in order to configure the publication with Geoserver:

|name      |definition               |
|:---------|:------------------------|
|workspace |GeoServer workspace name |
|datastore |GeoServer datastore name |

JSON snippet for declaring a ```GeoServer```for publishing purpose:

```{json}
       {
		"id": "my-geoserver",
		"type": "output",
		"software_type": "geoserver",
		"parameters": {
			"url": "http://localhost:800/geoserver",
			"user": "admin",
			"pwd": "geoserver",
			"logger": "DEBUG"
		},
		"properties" : {
			"workspace": "my_geoserver_workspace",
			"datastore": "my_geoserver_datastore"
		}
	}
```


### How to use a user's custom software

TODO


<a name="geoflow_config_actions"/>

## actions

TODO


<a name="geoflow_config_profile"/>

## profile
 
The ``profile`` is a part where global workflow metadata can be defined. For the time-being, this is essentially a placeholder. In the future this section may be further enriched with metadata elements that can be shared globally to all _entities_ managed and _actions_ applied on them.

It is already possible to define one or more logo URLs to be shared in actions such as ``geometa_create_iso_19115``.

JSON snippet of _profile_:

```{json}
  "profile": {
	"project": "Test geoflow project",
	"organization": "My organization",
	"logos": [
		"https://via.placeholder.com/300x150.png/09f/fff?text=geometa",
		"https://via.placeholder.com/300x150.png/09f/fff?text=ows4R"
	]
  }
```

<a name="geoflow_config_options"/>

## options

The ``options`` is by definition optional. The table below defines the possible geoflow global options:

Name|Definition|Default value
----|----------|-------------
``line_separator``|Defines the suite of characters used for splitting metadata components with a single tabular cell of an _entity_ (eg. Description field)|**;\n** (likely to be modified for the 1st geoflow release)