MagoCloud offers an API layer organized through different services:
* __Data Service__: provides read access to data managed by MagoCloud, single or multiple, with pagination
* __MagicLink__: allows reading and posting Business Objects (a.k.a. _Documents_)
* __ERP Services__: provides access to multiple business related functions, such as converting unit of measures, getting the available quantity of an item, and so on 

To access all the services is required to obtain an authentication token, provided by the __Account Manager__ service.

# Account Manager
The access to all the MagoCloud APIs and services is allowed only upon authorization. Any call must contain in its header an _authentication token_ (JWT token), which must be obtained through this service.
 
The token is released only for valid accounts and only for the Subscriptions they are allowed to access. The account may have been profiled with security by the Subscription owner, and the APIs will not allow access to data and/or business objects that are not allowed by its profile. _(TBD)_

It is possible, then, not using regular user accounts for API use, but specific accounts profiled to access only the APIs and functions the integrated software is supposed to consume.   
This minimize the risk of introducing backdoors that can expose sensitive company data.

The __Account Manager__ service allows basic operations such login and logoff, and others such as knowing the Subscriptions associated to an account, checking if the authentication token is valid and so on.

Here we comment the basic methods and functionalities of the Account Manager service. For a full list of its methods, see its Swagger pages. _(TBD)_

## Login / Logoff
The login can be done in two ways:
* __1-step__: requires the account name, the password and the Subscription ID. It is the easiest way to login in case the Subscription ID to connect to is already known
* __2-step__: at first, only the account name and the password are provided. A temporary JWT token is returned which allows to call just an API returning the list of Subscriptions the account has rights to access.

The 2-step approach may be useful, for example, to populate a drop-down with the available Subscriptions in a UI.

In case there is no need to choose a different Subscription ID, (i.e.: it is always the same), the 1-step approach can be easy to use.  
The Subscription ID is shown in the MagoCloud interface: from the User drop-down menu, Settings, Product Information tab, Connection Information.

The Logoff method requires to set the authentication token in the header just as any other API. Once called Logoff, the JWT token is invalidated, so make sure to not store it in a permanent way, or use the `IsValidToken` call to check if it is still usable.

## Authentication Header
Each call to any MagoCloud API requires a valid authentication token in the header of the http call .  
This is the required format:
* __name__: `"Authorization"`
* __value__: a JSON string with the following content:
```
{
  "Type":"JWT",
  "AppId":"<< free ID identifying your application >>",
  "SecurityValue":"<< your JWT token >>"
}
```
# Data Service
It provides read access to data managed in the MagoCloud subscriptions. The definition of the data to be returned, tables involved, filters and parameters are described by metadata called __Reference Object__.

Such metadata are used by MagoCloud, for example, to define the content of the Radar, those of the combobox allowing picking data from other masters (__HotLink__), and so on. 

Data Service can use:
* standard Reference Objects, those that are part of the core of MagoCloud and thus are predefined in it. There are plenty of them, for each Business Object.
* custom Reference Objects, defined by the user and meant to provide a customized way of filtering and sorting data _(TBD)_
* on-the-fly Reference Objects: in case the definition of a custom Reference Object is not convenient (i.e.: seldom used), the metadata of it can be passed inside the call. As it is less efficent, its use has to be carefully evaluated. _(TBD)_

Data returned by a Data Service are paginated.

Here we comment the basic methods and functionalities of the Data Service. For a full list of its methods, see its Swagger pages. _(TBD)_