## Diagrama de Contexto del Sistema

![DCS](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/DiagramaContextoSistema.PNG)

## Definición de Actores

El sistema tiene la intención de ser abierto y no tiene fines de administración, de manera ideal, el único actor que existe es **Alumno (para fines prácticos se le llama Usuario)**, aunque el sistema no valida la identidad de los usuarios, todas las métricas serán evaluadas sólo con los alumnos inscritos en la Unidad de Aprendizaje: Administración Financiera, con la Maestra Mendoza Macias Elba.

## Especificación de Casos de Uso
### Crear esquema de mayor

**Identificador** : CU01

**Actores** : Usuario

**Precondiciones** : Ninguna.

**Postcondiciones** : Se crea un esquema de mayor.

**Trigger** : Solicitud para crear un esquema de mayor.

**Curso Básico** :

1. El usuario selecciona la creación de un esquema de mayor en UI01 Pantalla inicial
2. El sistema despliega la UI02 Preferencias de Esquema de Mayor.
3. El usuario selecciona alguno de los tipos de registro de mercancías.
4. El sistema crea un esquema de mayor con las cuentas que pertenecen al tipo de registro de mercancía seleccionado.
5. El sistema despliega la UI03 Pantalla de cuentas.

**Extensiones** : Ninguna

![CU1](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/CU1.PNG)

### Crear cuenta de balance

**Identificador** : CU02

**Actores** : Usuario

**Precondiciones** : El sistema está en la UI03 Pantalla de cuentas.

**Postcondiciones** : Se crea una cuenta de balance.

**Trigger** : Una solicitud para crear una cuenta de balance

**Curso Básico** :

1. El usuario selecciona agregar una cuenta de balance.
2. El sistema despliega la UI04 Preferencias de cuenta de Balance.
3. El sistema verifica las cuentas existentes y sólo muestra las que no existen.
4. El usuario selecciona una de las cuentas disponibles.
5. El sistema crea una cuenta de balance y la agrega al esquema de mayor.
6. El sistema regresa a la UI03 Pantalla de movimientos.

**Extensiones** : Ninguna.

![CU2](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/CU2.PNG)

### Ver detalle de cuenta

**Identificador** : CU03

**Actores** : Usuario

**Precondiciones** : El usuario se encuentra en la UI03 Pantalla de cuentas.

**Postcondiciones** : Se despliegan los detalles de una cuenta seleccionada.

**Trigger** : Solicitud para ver detalles de cuenta.

**Curso Básico** :

1. El usuario selecciona una cuenta en la UI03 Pantalla de cuentas.
2. El sistema despliega la UI05 Detalle de cuenta.

**Extensiones** : Ninguna.

![CU3](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/CU3.PNG)

### Registrar movimiento

**Identificador** : CU04

**Actores** : Usuario

**Precondiciones** : El usuario se encuentra en la UI05 Detalle de cuenta.

**Postcondiciones** : Se registra un movimiento válido.

**Trigger** : El usuario solicita registrar el movimiento.

**Curso Básico** :

1. El usuario selecciona crear movimiento, ya sea en el lado izquierdo, o el derecho.
2. El sistema agrega un movimiento a la cuenta actual en la UI05A Detalle de cuenta agregando un movimiento.
3. El usuario ingresa el número y la cantidad del movimiento.
4. El Usuario selecciona guardar movimiento [Alternativa A: El usuario cancela el registro].
5. El sistema verifica que el movimiento sea válido [Alternativa B: El movimiento no es válido].
6. El sistema guarda el movimiento en la cuenta.
7. El sistema muestra la UI05 Detalle de cuenta

**Extensiones** :

**Alternativa A: El usuario cancela el registro**

4. El usuario presiona el botón de &quot;Cancelar registro&quot; para ser dirigido a la pantalla UI05C Detalle de cuenta con cancelación de registro.

5. El sistema despliega el mensaje &quot;Se ha cancelado el registro&quot;.

6. El usuario presiona el botón &quot;Aceptar&quot;.

7. El sistema regresa a la UI05 Detalle de cuenta.

**Alternativa B: El movimiento no es válido**

5. El sistema muestra la pantalla UI05B Movimiento no válido que contiene el mensaje &quot;El registro no es válido&quot;.

6. El usuario presiona el botón &quot;Regresar&quot;.

7. El sistema regresa a la UI05 Detalle de cuenta.

![CU4](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/CU4.PNG)

### Eliminar Movimiento

**Identificador** : CU05

**Actores** : Usuario

**Precondiciones** : El usuario se encuentra en la UI05 Detalle de cuenta, la cuenta tiene movimientos registrados.

**Postcondiciones** : Se elimina un movimiento.

**Trigger** : El usuario solicita eliminar un movimiento.

**Curso Básico** :

1. El usuario selecciona un movimiento por un clic largo.
2. El sistema muestra un mensaje confirmando la eliminación del movimiento.
3. El usuario confirma la eliminación del movimiento [Alternativa A: El usuario cancela la operación].
4. El sistema elimina el movimiento de la cuenta.
5. El sistema oculta el diálogo.

**Extensiones** :

**Alternativa A: El usuario cancela la operación**

3. El usuario presiona el botón de &quot;Cancelar operación&quot; para ser dirigido a la pantalla UI05C Detalle de cuenta con cancelación de registro.

4. El sistema despliega el mensaje &quot;Se ha cancelado la operación. No se ha eliminado ningún movimiento&quot;.

5. El usuario presiona el botón &quot;Aceptar&quot;.

6. El sistema regresa a la UI05 Detalle de cuenta.

![CU5](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/CU5.PNG)

### Eliminar Cuenta

**Identificador** : CU06

**Actores** : Usuario

**Precondiciones** : El usuario se encuentra en la UI05 Detalle de cuenta, la cuenta es de balance.

**Postcondiciones** : Se elimina una cuenta.

**Trigger** : El usuario solicita eliminar una cuenta.

**Curso Básico** :

1. El usuario selecciona eliminar cuenta.
2. El sistema muestra un mensaje confirmando la eliminación de la cuenta.
3. El usuario confirma la eliminación de la cuenta. [Alternativa A: El usuario cancela la operación]
4. El sistema elimina la cuenta del esquema de mayor.
5. El sistema oculta el diálogo.

**Extensiones** :

**Alternativa A: El usuario cancela la operación**

3. El usuario presiona el botón de &quot;Cancelar operación&quot; para ser dirigido a la pantalla UI05C Detalle de cuenta con cancelación de registro.

4. El sistema despliega el mensaje &quot;Se ha cancelado la operación. No se ha eliminado ninguna cuenta&quot;.

5. El usuario presiona el botón &quot;Aceptar&quot;.

6. El sistema regresa a la UI05A Detalle de cuenta.

![CU6](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/CU6.PNG)

### Mostrar Estado Financiero

**Identificador** : CU07

**Actores** : Usuario

**Precondiciones** : El sistema crea los estados financieros, el usuario se encuentra en la UI03 Pantalla de cuentas.

**Postcondiciones** : Se muestra un estado financiero.

**Trigger** : Una solicitud para mostrar un estado financiero (Balanza de Comprobación, Estado de Resultados o Balance General).

**Curso Básico** :

1. El usuario selecciona uno de los estados financieros (Balanza de Comprobación, Estado de Resultados o Balance General).
2. El sistema despliega la pantalla correspondiente: UIA1 Balanza de Comprobación, UIA2 Estado de Resultados o UI03 Balance General.

**Extensiones** : Ninguna.

![CU7](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/CU7.PNG)

### Descargar PDF

**Identificador** : CU08

**Actores** : Usuario

**Precondiciones** :El usuario se encuentra en UIA1 Balanza de Comprobación, UIA2 Estado de Resultados o UI03 Balance General.

**Postcondiciones** : Se genera un archivo PDF que contiene el reporte del estado financiero.

**Trigger** : El usuario solicitó la creación del reporte en PDF.

**Curso Básico** :

1. El usuario realiza la solicitud de la creación del reporte en PDF.

2. El sistema crea el archivo solicitado dependiendo del estado financiero (UIA1 Balanza de Comprobación, UIA2  Estado de Resultados, UIA3 Balance General). [Alternativa A: Surge un error en la creación del PDF].

**Extensiones:**

**Alternativa A: Surge un error en la creación del PDF**

2. El sistema muestra el mensaje &quot;Se generó un error en la creación del archivo PDF&quot;

![CU8](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/CU8.PNG)

## Diseño de Interfaz de Usuario

### UI01 Pantalla inicial
![UI01](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/UI01.PNG)
### UI02 Preferencias de Esquema de Mayor
![UI02](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/UI02.PNG)
### UI03 Pantalla de cuentas
![UI03](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/UI03.PNG)
### UI04 Preferencias de cuenta de Balance.
![UI04](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/UI04.PNG)
### UI05A Detalle de cuenta agregando un movimiento.
![UI05A](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/UI05A.PNG)
### UI05 Detalle de cuenta
![UI05](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/UI05.PNG)
### UIA1 Balanza de Comprobación
![UIA1](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/UIA1.PNG)
### UIA2 Estado de Resultados
![UIA2](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/UIA2.PNG)
### UI03 Balance General
![UIA3](https://raw.githubusercontent.com/EdmundoSanchezM/ADOM-F/master/Wiki/assets/UIA3.PNG)