## Requerimientos funcionales
**RF01** - El sistema crea esquemas de mayor con cuentas de resultados dado un método especificado: inventarios perpetuos o analíticos.  
**RF02** - El sistema crea cuentas de balance: cuentas de activo, pasivo o capital.  
**RF03** - El sistema registra movimientos financieros, en forma de datos numéricos con numeración.  
**RF04** - El sistema crea estados financieros: Balanza de Comprobación, Estado de Resultados y Balance General; a partir de un esquema de mayor.  
**RF05** - El sistema verifica que los datos numéricos que son recolectados sean correctos.  
**RF06** - El sistema crea un PDF a partir de un estado financiero: Balanza de Comprobación, Estado de Resultados y Balance General.  
## Requerimientos no funcionales
**RNF01** - El sistema se puede usar mediante navegadores web.  
**RNF02** - El sistema es accesible mediante Internet.  
| Identificador | Especificación |                                          Métrica                                          |
|:-------------:|:--------------:|:-----------------------------------------------------------------------------------------:|
|     RNF03     |    Intuitivo   | El usuario debe de poder completar un ejercicio (véase el anexo A) en menos de 15 minutos |

## Restricciones
* Para poder crear los estados financieros, el sistema verifica si el esquema de mayor está completo.
* Las cifras deberán ser menores o iguales a 100 millones (108).