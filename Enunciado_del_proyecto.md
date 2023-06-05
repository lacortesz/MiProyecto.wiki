Como inversionista quiero tener una aplicación que ejecute  de manera automática el testeo del comportamiento de 17 símbolos de futuros para la ejecución de compra o venta (se denominará orden) por un numero de lotes que corresponda a un valor máximo de pérdida del 1% (Este valor debe ser configurable) del balance actual de la cuenta  cuando se den las siguientes condiciones:
* Se encuentre en el horario configurado para la ejecución de órdenes.
* No se cuenten con eventos económicos dentro de los 20 minutos próximos o hayan pasado menos de 20 minutos desde el ultimo evento.
* Los tres marcos de tiempo superiores estén alineados en el mismo sentido de la tendencia.
* Se encuentre un patrón de entrada correspondiente a la tendencia alineada en el marco de tiempo en el que se ejecutara la transacción.
* El RSI calculado por con 14 sesiones se encuentre entre 30 y 70 para evitar sobre compra o sobre venta del activo.
* No se cuente con una orden activa para un símbolo relacionado.
* En caso de presentarse las condiciones de entrada para dos o mas símbolos relacionados se ejecutará para el que tenga el RSI más cercano a 50.
* La creación de la orden se hara bajo los siguientes parametros:
>* El precio del stop loss se configurará así:
>>*	En tendencia alcista, en el valor mínimo de la vela que representa el pívot del patrón de entrada.
>>*	En tendencia bajista, el valor máximo de la vela que representa el pívot del patrón de entrada. 
>* El número de contratos a comprar se calcula de la siguiente manera:
>*	El valor del take profit será:
>>*	En tendencia alcista, precio de entrada + (2 x (precio entrada – stop los))
>>*	En tendencia bajista, precio de entrada - (2 x (stop loss - Precio entrada))
*  Durante la ejecución de una orden el comportamiento debe ser el siguiente:
>*	En caso de alcanzarse el 1% del valor de la cuenta de ganancia en la transacción, el valor del parámetro de stop loss debe ajustarse al valor de entrada de la transacción. Esto se conoce como Break even.
>*	En caso de alcanzarse el 2% del valor de la cuenta de ganancia en la transacción (Este valor se conoce como take profit), la transacción debe cerrarse.
>* En caso de alcanzarse el 2% del valor de la cuenta de ganancia en la transacción, la transacción debe cerrarse por la mitad de su valor. Cada incremento en la ganancia del 1% del valor total de la cuenta, se debe cerrar la transacción por la mitad de su valor actual y ajustar el parámetro del stop loss aumentando en valor en un 1% del valor total de la cuenta.
* Las ordenes se cerrarán 10 minutos (valor parametrizable) antes de que finalice el horario de transacciones.
* No deben permitirse mas de una orden para un símbolo.
