## Índice
  - [Introducción](#introducción).
  - [Descripción](#descripción).
  - [Especificación de actores](#especificación-de-actores).

### Introducción

  El presente documento especifica el __diagrama de casos de uso__ de la aplicación __ShopGaming__ donde compran los mejores jugadores.
<div align="center">
<img src="https://user-images.githubusercontent.com/91153605/159990104-f0ed9071-81ce-45cc-82a3-2c91b05c325c.png" />
</div>


### Descripción
   La aplicación se puede interactuar con dos actores, donde el usuario es el comprador que puede ver el historial, filtrar, buscar, consultar e iniciar sesión; el vendedor, puede ver historial, añadir producto o eliminarlo.

### Especificación de Actores

  En el presente documento se realiza la especificación de los diferentes actores que intervienen en la solución propuesta.

#### GPS

  |  Actor | ShopGaming |
  |---|---|
  | Descripción  | Sistema encargado del mantenimiento cada 7 día  |
  | Características  | |
  | Relaciones |   |
  | Referencias | __Renueva los productos__ |   
  |  Notas |   |
  | Autor  | _Wenhui Chen y Raul Gonzales_ |
  |Fecha | _21/03/2022_ |

  |  Atributo |||
  |---|---|---|
  | _Nombre_  | _Descripción_  | _Tipo_ |
  | Renovación | Actualizamos los productos | String |

#### Administrador

  |  Actor | ShopGaming |
  |---|---|
  | Descripción  | Gestor de ShopGaming | |
  | Relaciones |   |
  | Referencias | Añadir producto, Eliminar producto, Ver historial, Consultar Producto (Si están agotados o no), Modificar Producto , Mostrar Producto__ |   
  |  Notas |   |
  | Autor  | _Wenhui Chen y Raul Gonzales_ |
  |Fecha | _21/03/2022_ |

### Especificación de Casos de uso

#### Ver Historial

|  Caso de Uso	CU | Ver Historial |
|---|---|
| Fuentes  | El caso de uso se sustenta en [este documento](https://github.com/Raulglezm/proyecto_ets/blob/imagen/proyectoCasoDeUso.png).  |
| Actor  |  Administrador/Usuario |
| Descripción | El administrador/Usuario mira el historial. |
| Flujo básico | El administrador/Usuario revisa el historial . |
| Pre-condiciones | Tiene que haber dado de alta. |  
| Post-condiciones  | Mirar tu historial. |  
|  Requerimientos |  |
|  Notas |  |
| Autor  | _Wenhui Chen y Raul Gonzales_ |
|Fecha | _21/03/2022_ |

#### Añadir Producto

|  Caso de Uso	CU | Elegir Producto |
|---|---|
| Fuentes  | El caso de uso se sustenta en [este documento](https://github.com/Raulglezm/proyecto_ets/blob/imagen/proyectoCasoDeUso.png).  |
| Actor  |  Administrador |
| Descripción | El administrador añade el producto. |
| Flujo básico | El administrador realizara buscará préviamente un producto para añadirlo . |
| Pre-condiciones | El producto debe de existir y que esté disponible. |  
| Post-condiciones  | Buscar producto. |  
|  Requerimientos |  |
|  Notas |  |
| Autor  | _Wenhui Chen y Raul Gonzales_ |
|Fecha | _21/03/2022_ |

#### Eliminar Producto

|  Caso de Uso	CU | Eliminar Producto |
|---|---|
| Fuentes  | El caso de uso se sustenta en [este documento](https://github.com/Raulglezm/proyecto_ets/blob/imagen/proyectoCasoDeUso.png).  |
| Actor  |  Administrador |
| Descripción | El administrador elimina el producto. |
| Flujo básico | El administrador eliminará el producto. |
| Pre-condiciones | El producto debe de existir. |  
| Post-condiciones  | Existir producto. |  
|  Requerimientos |  |
|  Notas |  |
| Autor  | _Wenhui Chen y Raul Gonzales_ |
|Fecha | _21/03/2022_ |

#### Eliminar Producto

|  Caso de Uso	CU | Consultar Producto |
|---|---|
| Fuentes  | El caso de uso se sustenta en [este documento](https://github.com/Raulglezm/proyecto_ets/blob/imagen/proyectoCasoDeUso.png).  |
| Actor  |  Administrador/Usuario |
| Descripción | El administrador/Usuario consultará el producto. |
| Flujo básico | El administrador/Usuario consultará las características del producto. |
| Pre-condiciones | El producto debe de existir. |  
| Post-condiciones  | Existir producto. |  
|  Requerimientos |  |
|  Notas |  |
| Autor  | _Wenhui Chen y Raul Gonzales_ |
|Fecha | _21/03/2022_ |


#### Filtrar

|  Caso de Uso	CU | Filtrar |
|---|---|
| Fuentes  | El caso de uso se sustenta en [este documento](https://github.com/Raulglezm/proyecto_ets/blob/imagen/proyectoCasoDeUso.png).  |
| Actor  |  Usuario |
| Descripción | El Usuario filtrará el producto. |
| Flujo básico | El Usuario filtrará el producto que desee buscar. |
| Pre-condiciones | El producto debe de existir. |  
| Post-condiciones  | Existir producto. |  
|  Requerimientos |  |
|  Notas |  |
| Autor  | _Wenhui Chen y Raul Gonzales_ |
|Fecha | _21/03/2022_ |

#### Iniciar Sesión

|  Caso de Uso	CU | Iniciar Sesión |
|---|---|
| Fuentes  | El caso de uso se sustenta en [este documento](https://github.com/Raulglezm/proyecto_ets/blob/imagen/proyectoCasoDeUso.png).  |
| Actor  |  Usuario |
| Descripción | El Usuario iniciará sesión. |
| Flujo básico | El Usuario iniciará sesión. |
| Pre-condiciones | Tiene que ser una persona. |  
| Post-condiciones  |  |  
|  Requerimientos |  |
|  Notas |  |
| Autor  | _Wenhui Chen y Raul Gonzales_ |
|Fecha | _21/03/2022_ |

