# Sección incidentes

En esta sección tienes dos opciones: la primera es Sin Incidentes, que agregará una lista con un elemento indicando "No se reportan incidentes para este requerimiento"; la segunda es Con Incidentes, con la cual se creará una tabla en la que debes importar los incidentes reportados, eliminar los que sea necesario y luego utilizarlos en el informe.

## Sección incidentes en el informe

Ejemplo 1: se produce al presionar el botón "Sin Incidentes", y en el informe se verá el mensaje "No se reportan incidentes para este requerimiento".

![Informe de calidad sección incidentes](images/v0.1.0_v0.1.1/incidentes/informe_calidad_sin_incidentes.png)

Ejemplo 2: se produce cuando importas los incidentes de una hoja de cálculo ".xlsx" y luego presionas el botón "Utilizar Incidentes".

![Informe de calidad sección incidentes](images/v0.1.0_v0.1.1/incidentes/informe_calidad_incidentes.png)

# Sección incidentes en Seacinforme

## Inicio de la sección

![inicio sección](images/v0.2.0/incidentes/seccion_incidentes.png)

## Sin incidentes

Presiona el botón "Sin Incidentes".

![botón sin incidentes](images/v0.2.0/incidentes/seccion_incidentes_boton_sin_incidentes.png)

Aparecerá en la pantalla el mensaje indicando que no hay incidentes para el requerimiento.

![Presionar botón sin incidentes](images/v0.2.0/incidentes/seccion_incidentes_boton_presionar_sin_incidentes.png)

## Exportar formato

Presiona el botón "Exportar formato".

![Botón exportar](images/v0.2.0/incidentes/seccion_incidentes_boton_exportar.png)

Luego de presionar el botón "Exportar formato", verás la ventana de archivos de tu sistema operativo (ya sea Windows o Ubuntu). Se mostrará el nombre por defecto "incidentes.xlsx". Puedes guardarlo con ese nombre o el que prefieras, pero debe mantener la extensión ".xlsx".

![Ventana de archivos](images/v0.2.0/incidentes/seccion_incidentes_exportando.png)

Mensaje con la ruta, en la cual guardaste el archivo ".xlsx".

![ruta del archivo .xlsx](images/v0.2.0/incidentes/ruta_del_xlsx_exportado.png)

Al abrir el archivo exportado, verás cuatro columnas:

- ID
- Descripción
- Asignado
- Estado

No puedes modificar el nombre de la hoja de cálculos, y en la fila 1 deben permanecer los encabezados de las columnas.

![Archivo exportado](images/v0.2.0/incidentes/exportar_formato_xlsx.png)

La tabla puede ser rellenada con los datos que estimes conveniente. Te dejo una referencia para cada columna:

- ID: corresponde a los números o códigos que le asignaste a los casos de prueba
- Descripción: describes el incidente presentado
- Asignado: la persona encargada de entregar solución al incidente
- Estado: situación en la que se encuentra el incidente

## Importar incidentes

Presiona el botón "Importar Incidentes" para comenzar la búsqueda del archivo.

![Botón importar incidentes](images/v0.2.0/incidentes/seccion_incidentes_boton_importar.png)

Selecciona el archivo con la extensión ".xlsx", en el cual se encuentran los incidentes.

![Buscando el archivo .xlsx](images/v0.2.0/incidentes/seccion_incidentes_importando.png)

Así se visualizan los datos importados desde el archivo.

![Renderizado de la hoja de cálculos](images/v0.2.0/incidentes/seccion_incidentes_importados.png)

## Eliminar incidentes

Si necesitas eliminar incidentes, debes seleccionar el primero con un clic. Si necesitas agregar más, mantén presionada la tecla "Ctrl" y haz clic en el incidente que quieras agregar; al finalizar la selección, libera la tecla "Ctrl".

![Seleccionar incidentes](images/v0.2.0/incidentes/seccion_incidentes_seleccionando.png)

Cuando ya definiste todos los incidentes a eliminar, debes presionar el botón "Eliminar Incidentes".

![Eliminar incidentes](images/v0.2.0/incidentes/seccion_incidentes_seleccionar_eliminar.png)

Luego de presionar el botón "Eliminar Incidentes", se desplegará un mensaje con el ID de los incidentes a eliminar; si fueron seleccionados correctamente, presiona Aceptar. Si necesitas deseleccionar incidentes, presiona "Ctrl + clic" en el incidente.

![Mensaje con incidentes a eliminar](images/v0.2.0/incidentes/seccion_incidentes_eliminando.png)

Así verás los incidentes que no eliminaste y que utilizarás en el informe.

![Luego de eliminar](images/v0.2.0/incidentes/seccion_incidentes_despues_de_eliminar.png)

### Eliminar conjunto de incidentes

También puedes seleccionar un conjunto de incidentes, debes realizar clic en el incidente inicial y luego presionar la combinación "Shift + clic" en el incidente final. Revisemos el siguiente ejemplo: el ID=TC09 es el inicio del conjunto y el TC14 es el fin del conjunto.

![Seleccionar conjunto](images/v0.2.0/incidentes/seccion_incidentes_seleccionar_conjunto.png)

Con el conjunto de incidentes seleccionados, presiona el botón "Eliminar Incidentes".

![Botón eliminar conjunto](images/v0.2.0/incidentes/seccion_incidentes_boton_eliminar_conjunto.png)

Visualizarás el mensaje con los ID del conjunto de incidentes que seleccionaste.

![Mensaje eliminar conjunto](images/v0.2.0/incidentes/seccion_incidentes_eliminando_conjunto.png)

### Eliminar todos los incidentes

Si importaste un archivo que no corresponde a tu requerimiento, debes realizar clic en el incidente inicial y luego presionar la combinación "Shift + clic" en el incidente final. Elimínalos e importa el archivo correcto. Si luego de utilizar los incidentes te diste cuenta de que no era el archivo correcto, debes presionar el botón "Eliminar Incidentes" y volver a importar. Revisemos el siguiente ejemplo: el ID=TC01 es el inicio del conjunto y el TC15 es el fin del conjunto.

![Seleccionar todo](images/v0.2.0/incidentes/seccion_incidentes_seleccionar_todo.png)

Con el conjunto de incidentes seleccionados, presiona el botón "Eliminar Incidentes".

![Botón eliminar todo](images/v0.2.0/incidentes/seccion_incidentes_boton_eliminar_todo.png)

Visualizarás el mensaje con todos los ID de incidentes que importaste.

![Mensaje eliminar todo](images/v0.2.0/incidentes/seccion_incidentes_eliminando_todo_importado.png)

## Utilizar incidentes

Todos los incidentes que están cargados, descontando los eliminados, se agregarán al informe. No debes seleccionar nada, ya que por defecto se seleccionan todos.

![Botón utilizar](images/v0.2.0/incidentes/seccion_incidentes_utilizar_incidentes.png)

Se muestra el mensaje "Se agregaron todos los incidentes al informe". No se limpia la pantalla con los incidentes para que puedas verificarlos. Al realizar el cambio de sección, se eliminan todos los incidentes de la pantalla.

![Utilizando incidentes](images/v0.2.0/incidentes/seccion_incidentes_utilizando.png)


<table width="1000">
  <tr>
    <td width="500" align="left"><p>Figura</p></td>
    <td width="500" align="right"><p>Consideraciones generales</p></td>
  </tr>
  <tr>
    <td width="500" align="left">❮ <a href="Figura">Anterior</a></td>
    <td width="500" align="right"><a href="Consideraciones-generales">Siguiente</a> ❯</td>
  </tr>
</table>