# Detalle de la historia de usuario

## HU02: Determinar tendencia activo

| Nombre                         | Descripción                                                                                          |
| ------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Tendencia instrumento | Como usuario quiero que la aplicacion determine si un instrumento esta en tendencia, y de ser asi, en que tendencia para que se valide la ejecucion de una orden |
| Criterios de aceptación        | Un activo estara en tendencia alcista (bullish) si los 3 marcos de tiempo superiores del activo estan en tendencia alcista                  |
|                                | Un activo estara en tendencia bajista (bearish) si los 3 marcos de tiempo superiores del activo estan en tendencia bajista                          |
|                                |Si no se cumplen ninguna de las dos criterios anteriores el instrumento no tendra una tendencia (flat) |
|                                |La validacion de la tendencia de un instrumento se debe realizar con el cierre de cada vela del marco de tiempo superior al marco menor  |
