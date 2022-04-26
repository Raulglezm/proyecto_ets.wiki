## Index
  - [Introduction](#Introduction).
  - [Description](#description).
  - [Actors Specification](#Actors-Specification).

### Introduction

 This document specifies the __use case diagram__ of the __ShopGaming__ application where the best players buy.
<div align="center">
<img src="https://github.com/Raulglezm/proyecto_ets/blob/0a11667c045bc28da93cbb2ab834fe6f7fd1d14e/caseOfUse.PNG" />
</div>


### Description
   The application can be interacted with two actors, where the user is the buyer who can see the history, filter, search, consult and log in; the seller, you can view history, add product or remove it.

### Actors Specification

  This document specifies the different actors involved in the proposed solution.

#### Actor

  |  Actor | ShopGaming |
  |---|---|
  | Description  | System in charge of maintenance every 7 days  |
  | Characteristics  | |
  | Relations |   |
  | References | __Renew the products__ |   
  |  Note |   |
  | Author  | _Wenhui Chen y Raúl González_ |
  |Date | _21/03/2022_ |

  |  Attribute |||
  |---|---|---|
  | Name  | _Description_  | _Type_ |
  | Renewal | We update the products | String |

#### Administrator

  |  Actor | ShopGaming |
  |---|---|
  | Description  | ShopGaming manager | |
  | Relations |   |
  | References | Add product, Delete product, View history, Consult Product (If they are out of stock or not), Modify Product, Show Product__ |   
  |  Note |   |
  | Author  | _Wenhui Chen y Raúl González_ |
  |Date | _21/03/2022_ |

### Specification of Use Cases

#### View History

|  Use Cases	CU | View History |
|---|---|
| Sources  | The use case is based on [this document](https://github.com/Raulglezm/proyecto_ets/blob/imagen/proyectoCasoDeUso.png).  |
| Actor  |  Administrator/User |
| Description | Admin/User view history. |
| Basic flow | Administrator/User reviews history. |
| Pre-conditions | Have searched articles. |  
| Post-conditions  | Look at your history. |  
|  Requirements |  |
|  Note |  |
| Author  | _Wenhui Chen y Raúl González_ |
| Date | _21/03/2022_ |

#### Add Product

|  Case of use	CU | Choose Product |
|---|---|
| Sources  | The use case is based on [this document](https://github.com/Raulglezm/proyecto_ets/blob/imagen/proyectoCasoDeUso.png).  |
| Actor  |  Administrator |
| Description | The administrator adds the product. |
| Basic flow | The administrator will previously search for a product to add it. |
| Pre-conditions | The product must exist and be available. |  
| Post-conditions  | Search product. |  
|  Requirements |  |
|  Note |  |
| Author  | _Wenhui Chen y Raúl González_ |
|Date | _21/03/2022_ |

#### Delete Product

|  Case of use	CU | Delete Product |
|---|---|
| Sources | The use case is based on [this document](https://github.com/Raulglezm/proyecto_ets/blob/imagen/proyectoCasoDeUso.png).  |
| Actor  |  Administrator |
| Description | Admin removes product. |
| Basic flow | The administrator will remove the product. |
| Pre-conditions | The product must exist. |  
| Post-conditions  | Exist product. |  
|  Requirements |  |
|  Note |  |
| Author  | _Wenhui Chen y Raúl González_ |
|Date | _21/03/2022_ |

#### Consult Product

|  Case of use	CU | Consult Product |
|---|---|
| Sources | The use case is based on [this document](https://github.com/Raulglezm/proyecto_ets/blob/imagen/proyectoCasoDeUso.png).  |
| Actor  |  Administrator/User |
| Description | The administrator/User will consult the product. |
| Basic flow | The administrator/User will consult the characteristics of the product. |
| Pre-conditions | The product must exist. |  
| Post-conditions  | Exist product. |  
|  Requirements |  |
|  Note |  |
| Author  | _Wenhui Chen y Raúl González_ |
|Date | _21/03/2022_ |


#### Filter

|  Case of use	CU | Filter |
|---|---|
| Sources | The use case is based on [this document](https://github.com/Raulglezm/proyecto_ets/blob/imagen/proyectoCasoDeUso.png).  |
| Actor  |  User |
| Description | The User will filter the product. |
| basic flow | The User will filter the product they want to search for. |
| Preconditions | The product must exist. |
| Post-conditions | Exist product. |
|  Requirements |  |
|  Note |  |
| Author  | _Wenhui Chen y Raúl González_ |
|Date | _21/03/2022_ |

#### Log in

|  Case of use	CU | Log in |
|---|---|
| Sources | The use case is based on [this document](https://github.com/Raulglezm/proyecto_ets/blob/imagen/proyectoCasoDeUso.png).  |
| Actor  |  User |
| Description | The User will log in. |
| basic flow | The User will log in. |
| Pre-conditions | It has to be a person. |
| Post-conditions  |  |  
|  Requirements |  |
|  Note |  |
| Author  | _Wenhui Chen y Raúl González_ |
|Date | _21/03/2022_ |

#### Registrarse

|  Caso de Uso	CU | Registrarse |
|---|---|
| Sources | The use case is based on [este documento](https://github.com/Raulglezm/proyecto_ets/blob/imagen/proyectoCasoDeUso.png).  |
| Actor  |  User and Seller |
| Description | Both will have to register to be able to log in. |
| Basic flow | The User can register. |
| Pre-coconditions | It has to be a person. |  
| Post-conditions  | You will be able to log in. |  
|  Requirements |  |
|  Note |  |
| Author  | _Wenhui Chen y Raúl González_ |
|Date| _25/04/2022_ |

