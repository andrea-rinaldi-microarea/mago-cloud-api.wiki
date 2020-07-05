MagoCloud offers an API layer organized through different services:
* __Data Service__: provides read access to data managed by MagoCloud, single or multiple, with pagination
* __MagicLink__: allows reading and posting Business Objects (a.k.a. _Documents_)
* __ERP Services__: provides access to multiple business related functions, such as converting unit of measures, getting the available quantity of an item, and so on 

To access all the services is required to obtain an authentication token, provided by the __Account Manager__ service.

# Account Manager
The access to all the MagoCloud APIs and services is allowed only upon authorization. Any call must contain an _authentication token_ (JWT token), which must be obtained through this service.

The token is released only for valid accounts and only for the subscriptions they are allowed to access. The account may have been profiled with security by the subscription owner, and the APIs will not allow access to data and/or business objects that are not allowed by its profile. _(TBD)_

It is possible, then, not using regular user accounts for API use, but specific accounts profiled to access only the APIs and functions the integrated software is supposed to consume. This minimize the risk of introducing backdoors that can expose sensitive company data.

The __Account Manager__ service allows basic operations such login and logoff, and others such as knowing the subscriptions associated to an account, checking if the authentication token is valid and so on.
  