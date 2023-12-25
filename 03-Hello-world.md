# Estructura del "hello, world" en Go

``` go
// Declaración del paquete principal, siempre debe estar todo el cópigo dentro de un paquete
// El paquete main es especial, es el punto de entrada de la aplicación
package main

// Importación del paquete fmt para la entrada/salida de datos
import "fmt"

// Función principal del programa
func main() {
   // Declaración de la variable "name" de tipo string y asignación del valor "José Miguel"
   var name string = "José Miguel"

   // Impresión en consola del saludo seguido del valor de la variable "name"
   fmt.Println("Hola,", name)
}
```

