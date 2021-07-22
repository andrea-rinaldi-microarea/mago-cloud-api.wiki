# Data Service
It provides read access to data managed in the MagoCloud subscriptions. The definition of the data to be returned, tables involved, filters and parameters are described by metadata called __Reference Object__.

Such metadata are used by MagoCloud, for example, to define the content of the Radar, those of the combobox allowing picking data from other masters (__HotLink__), and so on. 

Data Service can use:
* standard Reference Objects, those that are part of the core of MagoCloud and thus are predefined in it. There are plenty of them, for each Business Object.
* custom Reference Objects, defined by the user and meant to provide a customized way of filtering and sorting data _(TBD)_
* on-the-fly Reference Objects: in case the definition of a custom Reference Object is not convenient (i.e.: seldom used), the metadata of it can be passed inside the call. As it is less efficent, its use has to be carefully evaluated. _(TBD)_

Data returned by a Data Service are paginated.

Here we comment the basic methods and functionalities of the Data Service. For a full list of its methods, see its Swagger pages. _(TBD)_