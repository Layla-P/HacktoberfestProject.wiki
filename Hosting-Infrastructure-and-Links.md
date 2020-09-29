# Project URLs

* **Production** [https://www.prtracker.net/](https://www.prtracker.net/)
* **Test Slot**  [https://prtrackerweb-test.azurewebsites.net/](https://prtrackerweb-test.azurewebsites.net/)



<br/>

# Infrastructure

* Default Single instance Azure **S1 WebApp**, located US East1.
* Azure FrontDoor.   Provides SSL.  

> Note:  Apex domain (https://prtracker.net/) is understood to not be supported, without using Azure DNS.  We are not using IP-based DNS, because of use of AFD layer.