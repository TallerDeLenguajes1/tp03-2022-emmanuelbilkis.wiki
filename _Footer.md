# Memoria dinámica y estática

Cuando reservamos memoria estática se hace en tiempo de compilación y esa memoria no se libera hasta que se termine de ejecutar el programa, tampoco puede seer modificada. En cambio la memoria dinámica se puede ir modificando durante la ejecución del programa. 

## Características memoria dinámica

. Se puede ir incrementando durante la ejecución del programa. Esto permite, por ejemplo, trabajar con arreglos dinámicos.
. Se reserva en tiempo de ejecución. Su tamaño puede variar durante la ejecución del programa y puede ser liberado mediante la función free.
. Es difícil de implementar en el desarrollo de un programa o aplicación.

## Características memoria estática

.  Se debe conocer con anticipación el tamaño de la estructura.
.  Se guardan en memorias adyacentes.
.  Vectores, matrices, cubos, registros,  archivos
.  La velocidad de acceso es alta.
·  Lógica simple