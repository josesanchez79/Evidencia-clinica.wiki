Bienvenidos al Wiki de la evidencia 1

El programa está hecho para que solo los administradores puedan usarlo

El programa puede:

- Leer y archivar información en el archivo de texto de la clínica
- Dar de alta doctores
- Dar de alta pacientes
- Dar de alta administradores
- Crear citas
- Relacionar citas con doctores y pacientes
- Revisar citas agendadas

Instrucciones especiales:

Si el programa no encuentra el archivo de texto, el programa tiene un método para crearlo. \
Dentro del main está hardcodeado un administrador, esto para poder hacer uso inicial del programa. \
Una vez dado de alta otro admin, se puede comentar o eliminar la linea hardcodeada.


Diagramas de clase y flujo

![Evidencia Diagrama de flujo drawio (1)](https://github.com/josesanchez79/Evidencia/assets/134971885/5b281f7b-90e2-4dfe-9e00-ba7d4e15bf66)

![Diagrama de clases drawio (2)](https://github.com/josesanchez79/Evidencia/assets/134971885/f6d61518-3611-4829-bd8d-5528d35aa591)


Clases:

Clase Doctor

Sirve para inicializar el objeto Doctor, contiene:

- ID
- Nombre
- Especialidad

Tiene métodos Getters y Setters para cada atributo.

Clase Paciente

Sirve para inicializar el objeto Paciente, contiene:

- ID
- Nombre

Tiene métodos Getters y Setters para cada atributo

Clase Cita

Sirve para inicialiar el objeto Cita, contiene

- ID
- Día
- Hora
- Motivo
- Objeto Doctor
- Objeto Paciente

Tiene sus métodos Getters y Setters para cada atributo

Usa un método "toCSVString" para pasar la información en formato CSV.

Clase Clínica

Esta clase contiene la mayoría de la funcionalidad del programa

Contiene:

- String Archivo
- List Doctores
- List Pacientes
- List Citas
- HashMap Administradores

Tienen sus métodos Getters y Setters para todos los atributos

Los métodos para agregar Doctores, pacientes y citas agregan a las listas los objetos inicializados.
El método relacionar cita sirve cuando hay citas que no tienen doctor ni paciente, el sistema invalidará el método si no hay cita que se relaciones con el ID.

El método agregarAdmin agrega los valores de usuario y contraseña al HashMap de administradores
El método verificaAdmin comprueba si el usuario y contraseña usados corresponden con algún administrador existente.

Los métodos para buscar doctores, pacientes y citas usan un for each loop para recorrer las listas, después usa un if para checar si existe el ID introducido en el sistema.

cargarInfo se encarga de crear un archivo de texto "clinica_info.txt" si es que no existe, una vez verificado el archivo, el sistema usa un buffered reader para leer la información del archivo y comenzar a escribir separadores para categorizar a doctores, pacientes y citas.

Usando los separadores como casos en un switch, el sistema comienza a cargar la información a arreglos de string, esos arreglos después se convierten al objeto que le corresponde (doctor, paciente, cita, administradores).

El método guardarInfo usa un bufferedWriter para escribir al archivo de texto la información de todas las listas y mapas.

Se usan for each loops para recorrer las listas y escribir la información al archivo de texto.

El método checar-citas usa un condicional para verificar que existan citas creadas, en caso de existir el programa usa un for each loop para recorrer todas las citas e imprimirlas.

El repositorio cuenta con un folder llamado Jar dónde se encuentra el jar ejecutable para el programa.
Se puede usar el jar usando CMD, accediendo al directorio donde se encuentra y usando el comando java -jar Clinica.jar

En caso de querer generar el jar, usar IntelliJ para generar el Jar con ayuda de la función project structure.


Este programa fue diseñado y escrito por: José Luis Sánchez Ponce AL03053872