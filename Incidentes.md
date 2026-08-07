# Sección Incidentes

En esta sección tienes dos procesos: el primero es Sin incidentes, que agregará una lista con un elemento indicando "No se reportan incidentes para este requerimiento"; el segundo es Con incidentes, con el cual se creará una tabla a la que debes importar, eliminar si es necesario y luego utilizar los incidentes reportados.

## Sección Incidentes en el informe

Ejemplo 1: se produce al presionar el botón sin incidentes, y en el informe se verá el mensaje "No se reportan incidentes para este requerimiento".

![Informe de calidad sección incidentes](images/incidentes/informe_calidad_sin_incidentes.png)

Ejemplo 2: se produce cuando importas los incidentes de una hoja de cálculo .xlsx y luego presionas el botón utilizar incidentes.

![Informe de calidad sección incidentes](images/incidentes/informe_calidad_incidentes.png)

# Sección Incidentes en Seacinforme

## Inicio de la sección

![inicio sección](images/incidentes/seccion_incidentes.png)

## Sin incidentes

Si presionas el botón sin incidentes.

![botón sin incidentes](images/incidentes/seccion_incidentes_boton_sin_incidentes.png)

Aparecerá en la pantalla el mensaje indicando que no hay incidentes para el requerimiento.

![Presionar botón sin incidentes](images/incidentes/seccion_incidentes_boton_presionar_sin_incidentes.png)

## Exportar formato

Presiona el botón exportar formato.
![Botón exportar](images/incidentes/seccion_incidentes_boton_exportar.png)

Luego de presionar el botón exportar verás la ventana de archivos de tú sistema operativo ya sea Windows o Ubuntu, se mostrár el nombre por defecto "incidentes.xlsx" lo puedes guardar con ese nombre o el que tú prefieras pero debe mantener la extensión ".xlsx".

![Ventana de archivos](images/incidentes/seccion_incidentes_exportando.png)

Mensaje con la ruta, en la cual guardaste el archivo .xlsx.

![ruta del archivo .xlsx](images/incidentes/ruta_del_xlsx_exportado.png)

Al abrir el archivo exportado, verás 4 columnas:

- ID
- Descripción
- Asignado
- Estado

No puedes modificar el nombre de la hoja de cálculos, y en la fila uno deben permanecer los encabezados de las columnas
![Archivo exportado](images/incidentes/exportar_formato_xlsx.png)

La tabla puede ser rellenada con los datos que tu estimes conveniente, te dejo una referencia para cada columna

- ID: corresponde los números o códigos que le asignaste a los casos de pruebas
- Descripción: Describes el incidentes presentado
- Asignado: La persona encargada de entregar solución al incidente
- Estado: Situación en la que se encuentra el incidentes

## Importar Incidentes

Presiona el botón exportar incidentes, para comenzar la búsqueda del archivo.

![Botón importar incidentes](images/incidentes/seccion_incidentes_boton_importar.png)

Selecciona el archivo con la extensión .xlsx, en el cuál tiene los incidentes
![Buscando el archivo .xlsx](images/incidentes/seccion_incidentes_importando.png)

Así se visualizan los datos importados desde el archivo.

![Renderizado de la hoja de cálculos](images/incidentes/seccion_incidentes_importados.png)

## Eliminar incidentes

Si necesitas eliminar incidentes debes seleccionar el primero realizando clic, y luego si necesitas más debes mantener presionada la tecla "Ctrl + clic" en el incidentes que quieres agregar, si finalizaste la selección libera la tecla "Ctrl".

![Seleccionar incidentes](images/incidentes/seccion_incidentes_seleccionando.png)

Cuando ya definiste todos los incidentes a eliminar, debes presionar el botón eliminar incidentes.

![Eliminar incidentes](images/incidentes/seccion_incidentes_seleccionar_eliminar.png)

Luego de presionar el botón eliminar, se desplegara el mensaje con el ID de los incidentes a eliminar, fueron seleccionados correctamente presiona aceptar, si necesitas deseleccionar incidentes presiona "Ctrl + clic" en incidente.

![Mensaje con incidentes a eliminar](images/incidentes/seccion_incidentes_eliminando.png)

Así verás los incidentes sin eliminar y que utilizaras en el informe.

![Luego de eliminar](images/incidentes/seccion_incidentes_despues_de_eliminar.png)

### Eliminar conjunto de incidentes

También puedes seleccionar un conjunto de incidentes, debes realizar clic en el incidente inicial y luego presionar la combinación "Shift + clic" en el incidente final. Revisemos el siguiente ejemplo: El ID=TC09 es el inicio del conjunto y el TC14 es el fin del conjunto.

![Seleccionar conjunto](images/incidentes/seccion_incidentes_seleccionar_conjunto.png)

Con el conjunto de incidentes seleccionados, presiona el botón eliminar.

![Botón eliminar conjunto](images/incidentes/seccion_incidentes_boton_eliminar_conjunto.png)

Visualizarás el mensaje con los ID del conjunto de incidentes que seleccionaste.

![Mensaje eliminar conjunto](images/incidentes/seccion_incidentes_eliminando_conjunto.png)

### Eliminar todos los incidentes

Al importar el archivo, seleccionaste un archivo que no corresponde a tú requerimiento, debes realizar clic en el incidente inicial y luego presionar la combinación "Shift + clic" en el incidente final, elimínalose importa el archivo correcto. Si luego de utilizar los incidentes te diste cuenta que no era el archivo correcto, debes presionar el botón eliminar incidentes y volver a importar. Revisemos el siguiente ejemplo: El ID=TC01 es el inicio del conjunto y el TC15 es el fin del conjunto.

![Seleccionar todo](images/incidentes/seccion_incidentes_seleccionar_todo.png)

Con el conjunto de incidentes seleccionados, presiona el botón eliminar.

![Botón eliminar todo](images/incidentes/seccion_incidentes_boton_eliminar_todo.png)

Visualizarás el mensaje con todos los ID de incidentes que importaste
![Mensaje eliminar todo](images/incidentes/seccion_incidentes_eliminando_todo_importado.png)

## Utilizar incidentes

Todos los incidentes que están cargados, descontando los eliminados se agregarán al informe, no debes seleccionar nada, por defecto selecciona todos los incidentes.

![Botón utilizar](images/incidentes/seccion_incidentes_utilizar_incidentes.png)

Se muestra el mensaje "Se agregaron todos los incidentes al informe", no se limpia la pantalla con los incidentes para que los puedas verificar, al realizar el cambio de sección se eliminan todos los incidentes de la pantalla.

![Utilizando incidentes](images/incidentes/seccion_incidentes_utilizando.png)

