# **Practica #3**

**Integrantes:**
* Erick Uyaguari (erick.uyaguari@ucuenca.edu.ec)
* Stephany Basantes (stephany.basantes@ucuenca.edu.ec)

**Resumen**

La práctica requiere desarrollar un script en bash que incluya un menú para listar usuarios, grupos, terminales y consultar detalles específicos sobre usuarios o grupos, verificando siempre su existencia. Adicionalmente, se debe cargar un archivo de registros (logs) en un servidor, con el fin de filtrar datos únicos como nombres de usuario, eventos e IPs, y elegir un usuario para extraer sus eventos junto con su marca de tiempo. Con esta información, se generará un archivo CSV con el nombre del usuario y la fecha actual, que posteriormente será transferido al equipo local y abierto en Excel para su validación.

**Introducción**

Para iniciar tomaremos en cuenta que está practica se enfoca en aplicar herramientas clave para la administración de sistemas y procesamiento de datos, combinando scripts en bash con la flexibilidad de AWK. Estas herramientas permiten automatizar tareas como listar usuarios, validar información y extraer datos de registros, optimizando la interacción con el sistema operativo. Además, integran procesos como la transferencia de archivos con SCP y la generación de archivos CSV, fomentando un enfoque práctico para resolver problemas reales.

**Objetivos**

**Objetivo General:**
Desarrollar script en bash dentro del entorno de Linux para la automatización de tareas de procesamiento de texto y extracción de información del sistema y extracción de información de un archivo CSV.

**Objetivos Específicos:**
Automatizar la extracción y visualización de información de texto mediante scripts.
Evaluar un correcto funcionamiento de scripts desarrollados en bash aplicando criterios de adaptabilidad a cambios futuros.
Trabajar con transferencias de archivos entre sistemas mediante SCP.

**Desarrollo**

**Script Bash**

Para crear el Script iniciamos con el editor de texto:
* **sudo nano practica_1.sh**

![nano](https://github.com/user-attachments/assets/04b9af68-bd48-4112-9572-350885f2c92c)

Por consiguiente, creamos el menú y lo que hará, dentro del editor de texto que acabamos de crear:

![image](https://github.com/user-attachments/assets/08de44a8-9f49-45e2-ab2d-a43de8f9c504)

En el que incluiremos un menú que nos de ingreso a las siguientes funciones: 
* Listar los usuarios existentes en el sistema
* Listar todos los grupos existen en el sistema
* Listar las terminales disponibles en el sistema
* Elija un usuario o ingrese el nombre de usuarios y muestre a que grupos pertenece
* Elija un grupo o ingrese el nombre de grupo y muestre los usuarios de ese grupo
* Mostrar todo la informacion disponible respecto a un usuario
Grupos
Terminal
Permisos
Contraseña
* Salir 

![image](https://github.com/user-attachments/assets/1127eee8-786b-45da-921f-368c224cc722)

![image](https://github.com/user-attachments/assets/bdff58d1-d86f-425b-b826-2fe407a64cfd)

**Como ejecutarlo:**
Luego, de haber guardado el script le damos los permisos de ejecución:

![image](https://github.com/user-attachments/assets/9cd7c87d-27cf-4b08-9692-d3660acce678)

Para continuar, ejecutamos el script:

![image](https://github.com/user-attachments/assets/ec93e61b-1d8b-4c96-95ea-b0c6fcc22ef6)

**Menú del script:**

![image](https://github.com/user-attachments/assets/da3547d2-6415-4f2a-acbe-f1edde92b877)

**Comprobación:**

![image](https://github.com/user-attachments/assets/93468842-a039-45ea-8b73-54e6303bd3c8)

**Transferir el archivo CSV fuera del servidor:**
Para transferir el archivo CSV generado fuera del servidor tenemos dos opciones usar protocolo SCP o MobaXterm.

**Por MobaXterm:**

Maquina Local:

* Conectar con el servidor, ingresamos la IP, Usuario y el Puerto.
* Localizamos el archivo y se hace la transferencia.

![image](https://github.com/user-attachments/assets/ba41317f-7a38-4081-85d6-44db7decc49d)

Confirmamos la transferencia:

![image](https://github.com/user-attachments/assets/25658fb9-ff7e-4e60-ab08-196ad6de1630)

**Filtro para obtener:**
* Nombre de usuario completo
* Nombre de evento
* Dirección ip

**awk -F ',' '{print , , }' ~/logs_2025.csv | sort | uniq | sed 's/"//g'**

![image](https://github.com/user-attachments/assets/088e710f-f13a-4b1d-8978-40a71e07ec07)

**Creación de un script, ingresando el nombre obtendremos:**
* Nombre del evento
* Tiempo - (fecha y hora)
Crearemos un archivo:  
**nano busqueda_USUARIO.sh**

**awk -F ',' -v user="$user" ' ~ user {OFS=" - "; gsub(/"/, "", ); print , }' ~/logs_2025.csv | sort | uniq | sed 's/"//g'**

Daremos permiso al usuario para ejecutar el archivo:
  
**chmod +x busqueda_USUARIO.sh**

Ejecutamos con:  

**./busqueda_USUARIO.sh**


![image](https://github.com/user-attachments/assets/50479e7e-3c20-40ab-bd5e-5c96e8a7d235)

**Comprobación:**

![image](https://github.com/user-attachments/assets/3a91c02e-dd2a-4dfc-aa35-3c4aad96e792)

De la selección de usuario anterior, realizaremos una copia del archivo csv. Principal, usando awk para obtener los siguientes datos en un nuevo archivo .csv:
* Nombre del evento
* Tiempo(fecha y hora)

**awk -F ',' ' ~ /ERICK SEBASTIAN UYAGUARI CHUYA/ {gsub(/"/, ""); print  " ; "}' logs_2025.csv > ERICK_SEBASTIAN_UYAGUARI_CHUYA_10_01_2025.csv**

**awk -F ',' ' ~ /STEPHANY PAOLA BASANTES CHUISACA/ {gsub(/"/, ""); print  " ; "}' logs_2025.csv > STEPHANY_PAOLA_BASANTES_CHUISACA_10_01_2025.csv**

**Comprobación con NANO**:
 
 
![image](https://github.com/user-attachments/assets/a0f56625-5f3b-4468-8ad4-ee869bbe55c2)

![image](https://github.com/user-attachments/assets/db412540-8f87-403e-b55c-e95bfe451d80)

 **Comprobación con EXCEL:**

Transferimos los nuevos archivos .csv a Windows usando el mismo software: MobaXterm.
Ejecutamos los archivos ya presentes en Windows.
Luego seguiremos los siguientes pasos :
Datos → De texto/CSV → Seleccionamos el archivo del usuario “USUARIO.csv.”

![image](https://github.com/user-attachments/assets/8f30f2f2-7bd5-4c6d-a2a6-8606db428920)

**Después, seleccionaremos el delimitador: “PUNTO Y COMA”**

![image](https://github.com/user-attachments/assets/a3084efc-05c9-4ef1-a34b-94ffb28b95ea)

Le daremos en cargar, y obtendremos este resultado.
* Nombre de evento
* Fecha y hora
Y el usuario se especifica en la parte inferior.
* Usuario : Erick Sebastian Uyaguari Chuya.

![image](https://github.com/user-attachments/assets/64df8611-2db0-42d7-801c-c89890a2a55d)

* Usuario : Stephany Paola Basantes Chuisaca.

![image](https://github.com/user-attachments/assets/99e9c041-fccb-435c-a055-9b4b3f77af98)

**Conclusiones**

En conclusión, la práctica integra el uso de bash y herramientas avanzadas como AWK para abordar tareas clave de administración de sistemas, como la gestión de usuarios, grupos y terminales, validando su existencia mediante un menú interactivo. Además, fomenta el procesamiento eficiente de datos mediante el filtrado y análisis de registros, la creación de archivos CSV y la transferencia de archivos a otros entornos utilizando SCP u opciones similares. Esta actividad fortalece habilidades prácticas en automatización, manipulación de datos y administración de sistemas, proporcionando una base sólida para resolver problemas del mundo real en entornos operativos.

**Recomendaciones**

Se recomienda organizar el script en funciones para facilitar su mantenimiento, implementar validaciones sólidas para usuarios y grupos, y aprovechar AWK para filtrar registros y generar archivos CSV compatibles con Excel. Es crucial realizar pruebas exhaustivas, documentar el código, proteger datos sensibles mediante permisos adecuados y manejar errores en la transferencia de archivos. Además, el menú debe ser intuitivo, con opciones claras para navegar o salir.

**Referencias**

* De Oriol, V. T. L. E. (2022, 14 octubre). Scripting en Linux (IV): Bash. Como Crear y Ejecutar tu Primer Script. ComputerNewAge. https://computernewage.com/2019/01/13/scripting-linux-bash-crear-ejecutar-script/#:~:text=Para%20crear%20un%20script%20en,Un%20editor%20de%20texto%20gr%C3%A1fico.

* Transferir archivos con SCP por SSH. (s. f.). DesarrolloWeb.com. https://desarrolloweb.com/articulos/transferir-archivos-scp-ssh.html

* López, P. (2020, 28 junio). ¿Qué es un archivo CSV y para qué sirve? GEEKNETIC. https://www.geeknetic.es/Archivo-CSV/que-es-y-para-que-sirve

