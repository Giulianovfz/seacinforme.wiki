# Sección generar informe

En esta sección, el informe base (plantilla o template) se completa con todos los datos ingresados por el usuario.

## Inicio de sección

![Pantalla de inicio](images/v0.2.0/generar%20informe/seccion_generar.png)

## Guardar

Al hacer clic en el botón "Guardar Archivo", verás un cuadro de diálogo de búsqueda de archivos, esto te permite elegir la ruta que estimes conveniente para guardar el archivo generado por el programa.

![Botón guardar archivo](images/v0.2.0/generar%20informe/seccion_generar_boton_guardar.png)

Busca el directorio o carpeta en la que vas a guardar el archivo.

![Cuadro de diálogo de archivo](images/v0.2.0/generar%20informe/seccion_generar_ubicacion_guardar.png)

Se mostrará la ruta del directorio o carpeta en la cual guardaste el archivo.

![Mensaje indicando la ruta del archivo](images/v0.2.0/generar%20informe/seccion_generar_guardando.png)

La estructura del informe con los datos ingresados se muestra en el cuadro de texto en lenguaje HTML.

![Muestra el informe](images/v0.2.0/generar%20informe/seccion_generar_guardado.png)


## Abrir en el navegador

Al presionar el botón "Abrir en navegador", el archivo recién generado se abrirá en el navegador que el usuario tenga configurado por defecto en su computador.

![Botón abrir en navegador](images/v0.2.0/generar%20informe/seccion_generar_boton_abrir_navegador.png)

Al visualizar el informe en el navegador, puedes verificar que no existan errores en los datos ingresados; si existen, puedes modificarlos. No cierres el programa, ya que si lo cierras deberás ingresar todos los datos nuevamente.

![Visualizar archivo](images/v0.1.0_v0.1.1/generar%20informe/seccion_generar_visualizar_archivo_navegador.png)

## Copiar en portapapeles

Luego de visualizar y corroborar que todos los datos fueron ingresados correctamente, puedes copiar en el portapapeles todo el código HTML y enviarlo por correo.

![Botón copiar en portapapeles](images/v0.2.0/generar%20informe/seccion_generar_boton_copiar_portapapeles.png)

Una vez copiado se te mostrará un mensaje indicando que la acción se realizó correctamente.

![Mensaje copiar en portapapeles](images/v0.2.0/generar%20informe/seccion_generar_copiando.png)

## Configuraciones de informes

Las configuraciones de informes son archivos JSON que guardan los colores y textos para los informes de Seacinforme. En cada configuración, `colores_informe` define los colores del informe y `texto_informe` los textos de secciones, botones, columnas y pie de página.

### Acciones sobre las configuraciones

- **Nuevo archivo**: crea un archivo JSON con la estructura de configuración. Si el combobox está en estado "Selecciona una", se guarda con la estructura vacía y el nombre predeterminado `configurar_informe.json`; si hay una configuración seleccionada, como "predeterminada", se guarda una copia con sus valores.
- **Guardar**: guarda los cambios de la configuración seleccionada; si quedan campos vacíos, estos se completan con los valores de la configuración predeterminada.
- **Utilizar**: establece la configuración seleccionada para utilizarla en el informe.
- **Importar**: agrega a la lista de configuraciones un archivo JSON que ya esté configurado.
- **Exportar**: si no hay una configuración seleccionada, guarda la estructura vacía como un archivo nuevo; si hay una configuración seleccionada, guarda una copia con sus valores configurados.
- **Eliminar**: elimina la configuración seleccionada de la lista; la configuración "predeterminada" no se puede eliminar.

### Estructura del JSON

```json
{
    "colores_informe": {
        "bg_informe": "",
        "bg_titulo_div": "",
        "fg_titulo_div": "",
        "bg_div_seccion": "",
        "fg_subtitulo_div": "",
        "fg_vineta": "",
        "fg_texto": "",
        "fg_progreso": "",
        "bg_progreso": "",
        "fg_rechazado": "",
        "bg_rechazado": "",
        "fg_aprobado": "",
        "bg_aprobado": "",
        "fg_pie_figura": "",
        "bg_titulo_tabla": "",
        "fg_titulo_tabla": "",
        "bordes_titulo_tabla": "",
        "bordes_tabla": "",
        "fg_botones": "",
        "bg_botones": "",
        "bordes_botones": "",
        "fg_pie_pagina": "",
        "bg_gradiente": ""
    },
    "texto_informe": {
        "segunda_seccion": "",
        "tercera_seccion": "",
        "cuarta_seccion": "",
        "sin_incidentes": "",
        "columnas_tabla": [
            "TC",
            "Descripción",
            "Asignado",
            "Estado"
        ],
        "quinta_seccion": "",
        "sexta_seccion": "",
        "subtitulo1_sexta_seccion": "",
        "subtitulo2_sexta_seccion": "",
        "septima_seccion": "",
        "primer_boton": "",
        "segundo_boton": "",
        "pie_pagina": ""
    }
}
```

Los campos con valor vacío son los que se configuran. El campo `columnas_tabla` contiene los encabezados iniciales de la tabla de incidentes.

### Mapa completo del informe

![Mapa completo de claves del informe](images/v0.2.0/esquema-completo-informe.png)

### Campos de color (`colores_informe`)

En la tabla, `✅` indica que el campo admite ese formato y `❌` que no:

- Campos con `✅` en HEX y en linear-gradient: admiten color HEX (`#RRGGBB`) o una función CSS `linear-gradient(...)`.
- Campos con `✅` en HEX y `❌` en linear-gradient: admiten únicamente color HEX.

| Campo                 | HEX | linear-gradient |
| --------------------- | :-: | :-------------: |
| `bg_titulo_div`       | ✅  |       ✅        |
| `bg_progreso`         | ✅  |       ✅        |
| `bg_rechazado`        | ✅  |       ✅        |
| `bg_aprobado`         | ✅  |       ✅        |
| `bg_titulo_tabla`     | ✅  |       ✅        |
| `bg_botones`          | ✅  |       ✅        |
| `bg_gradiente`        | ✅  |       ✅        |
| `bg_informe`          | ✅  |       ❌        |
| `fg_titulo_div`       | ✅  |       ❌        |
| `bg_div_seccion`      | ✅  |       ❌        |
| `fg_subtitulo_div`    | ✅  |       ❌        |
| `fg_vineta`           | ✅  |       ❌        |
| `fg_texto`            | ✅  |       ❌        |
| `fg_progreso`         | ✅  |       ❌        |
| `fg_rechazado`        | ✅  |       ❌        |
| `fg_aprobado`         | ✅  |       ❌        |
| `fg_pie_figura`       | ✅  |       ❌        |
| `fg_titulo_tabla`     | ✅  |       ❌        |
| `bordes_titulo_tabla` | ✅  |       ❌        |
| `bordes_tabla`        | ✅  |       ❌        |
| `fg_botones`          | ✅  |       ❌        |
| `bordes_botones`      | ✅  |       ❌        |
| `fg_pie_pagina`       | ✅  |       ❌        |

Ejemplo de `linear-gradient`:

```css
linear-gradient(45deg, #131316, #52525B, #2B2B30)
```

## Configurar informe

Al posicionar el cursor sobre el botón "Configurar informe" se resalta.

![Botón configurar informe](images/v0.2.0/generar%20informe/seccion_generar_boton_configurar_informe.png)

Al presionarlo se muestra la ventana de configuración del informe con todos los campos vacíos y el combobox en estado "Selecciona una".

![Ventana configurar informe vacía](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe.png)

Al presionar el combobox "Configuración del informe" se muestra la lista de configuraciones disponibles.

![Lista de configuraciones](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_desplegable.png)

Al posicionar el cursor sobre "predeterminada" se resalta la opción.

![Hover sobre predeterminada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_desplegable_predeterminada.png)

Al seleccionar "predeterminada" se cargan todos los colores y textos en los campos.

![Ventana configurar informe con predeterminada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_predeterminada.png)

### Nuevo archivo

Al posicionar el cursor sobre la opción "Nuevo archivo" del menú se resalta.

![Menú nuevo archivo](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_menu_nuevo_archivo.png)

Cuando el combobox "Configuración del informe" está en estado "Selecciona una", al presionar "Nuevo archivo" se abre el diálogo para guardar el archivo con el nombre predeterminado "configurar_informe.json".

![Diálogo guardar configurar_informe.json](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_nuevo_archivo_dialogo.png)

Al presionar "Guardar" se muestra un mensaje indicando que la nueva configuración fue creada.

![Mensaje nueva configuración creada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_nuevo_archivo_mensaje.png)

Al presionar "Aceptar" la ventana mantiene todos los campos vacíos.

![Ventana con campos vacíos](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_nuevo_archivo_vacio.png)

Al desplegar el combobox se muestra el nuevo archivo "configurar_informe" junto a "predeterminada".

![Lista con configurar_informe](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_desplegable_configurar_informe.png)

Al posicionar el cursor sobre "configurar_informe" se resalta la opción.

![Hover sobre configurar_informe](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_desplegable_hover_configurar_informe.png)

Al seleccionar "configurar_informe" se muestra su nombre en el combobox y los campos permanecen vacíos, porque es un archivo en blanco.

![configurar_informe seleccionado](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_configurar_informe_seleccionado.png)

Si se selecciona "predeterminada" y se presiona nuevamente "Nuevo archivo", se abre el diálogo con el nombre "predeterminada.json"; al cambiarlo por "prueba_configuracion.json" se crea una copia de la configuración predeterminada.

![Menú nuevo archivo con predeterminada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_menu_nuevo_archivo_predeterminada.png)

![Diálogo guardar prueba_configuracion.json](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_nuevo_archivo_dialogo_predeterminada.png)

![Mensaje nueva configuración en base a predeterminada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_nuevo_archivo_mensaje_predeterminada.png)

Al presionar "Aceptar" se limpia el formulario.

![Ventana vacía después de crear prueba_configuracion](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_nuevo_archivo_vacio_predeterminada.png)

El nuevo archivo aparece en la lista de configuraciones.

![Lista con prueba_configuracion](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_desplegable_prueba_configuracion.png)

Al posicionar el cursor sobre "prueba_configuracion" se resalta la opción.

![Hover sobre prueba_configuracion](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_desplegable_hover_prueba_configuracion.png)

Al seleccionar "prueba_configuracion" se cargan todos los datos en los campos, ya que fue creado a partir de la configuración predeterminada.

![prueba_configuracion seleccionado](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_prueba_configuracion_seleccionado.png)

### Guardar

Con el combobox en estado "Selecciona una" y los campos vacíos, al posicionar el cursor sobre "Guardar" se resalta la opción.

![Hover sobre guardar](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_menu_guardar.png)

Al presionarlo se muestra un mensaje indicando que se debe seleccionar una configuración.

![Mensaje seleccionar una configuración](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_guardar_sin_seleccion_mensaje.png)

Al aceptar, se selecciona "prueba_configuracion" en el combobox y se cargan sus datos.

![prueba_configuracion seleccionado](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_prueba_configuracion_seleccionado.png)

Al posicionar el cursor sobre el botón "..." de bg_informe se resalta.

![Hover botón bg_informe](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_bg_informe_boton_hover.png)

Al presionarlo se muestra el selector de color.

![Selector de color](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_bg_informe_selector_color.png)

En la sección "Personalizada" se presiona el botón "+" y se ingresa el valor #C9DDE0.

![Color personalizado](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_bg_informe_color_personalizado.png)

Al presionar "Seleccionar" el campo bg_informe queda con el nuevo color.

![bg_informe modificado](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_bg_informe_cambiado.png)

Luego se edita el campo bg_titulo_div ingresando #0D768B.

![Colores modificados](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_colores_modificados.png)

Al presionar "Guardar" se muestra un mensaje de guardado exitoso.

![Mensaje configuración guardada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_guardar_mensaje.png)

Al aceptar se limpian los campos.

![Ventana vacía](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe.png)

Al seleccionar nuevamente "prueba_configuracion" se muestran los cambios guardados.

![prueba_configuracion con cambios guardados](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_prueba_configuracion_cambios_guardados.png)

Ahora se selecciona "configurar_informe", que al ser un archivo en blanco no carga datos.

![configurar_informe seleccionado](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_configurar_informe_seleccionado.png)

Se ingresan los valores bg_informe: #C9DDE0, bg_titulo_div: #0D768B, fg_vineta: #1EDFED y fg_pie_figura: #5C6376.

![Datos ingresados en configurar_informe](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_configurar_informe_datos_ingresados.png)

Al presionar "Guardar" se muestra un mensaje indicando que los campos vacíos serán rellenados con la configuración predeterminada.

![Mensaje campos vacíos](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_configurar_informe_campos_vacios_mensaje.png)

Al aceptar se muestra el mensaje de guardado exitoso.

![Mensaje configuración guardada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_configurar_informe_guardado_mensaje.png)

Al aceptar se limpian los datos de la ventana.

![Ventana vacía](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe.png)

Al seleccionar nuevamente "configurar_informe" se muestran todos los campos con datos.

![configurar_informe con datos cargados](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_configurar_informe_datos_cargados.png)

### Utilizar

Al posicionar el cursor sobre "Utilizar" se resalta la opción.

![Hover sobre utilizar](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_menu_utilizar.png)

Si se presiona sin una configuración seleccionada se muestra un mensaje de error.

![Mensaje sin configuración seleccionada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_utilizar_sin_seleccion_mensaje.png)

Al seleccionar "prueba_configuracion" en el combobox se cargan sus datos.

![prueba_configuracion seleccionado](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_prueba_configuracion_seleccionado.png)

Al presionar "Utilizar" se muestra un mensaje indicando que la configuración está lista para utilizarse en el informe.

![Mensaje configuración de informe a utilizar](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_utilizar_mensaje.png)

Al aceptar se limpian el combobox y los campos.

![Ventana vacía](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe.png)

### Importar

Al posicionar el cursor sobre "Importar" se resalta la opción.

![Hover sobre importar](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_menu_importar.png)

Al presionarlo se abre el diálogo para seleccionar el archivo de configuración; en el Escritorio se selecciona `seac_complementario.json`.

![Diálogo seleccionar archivo de configuración](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_importar_dialogo.png)

Al abrir el archivo se muestra un mensaje indicando que la configuración fue importada.

![Mensaje configuración importada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_importar_mensaje.png)

Al aceptar se agrega la configuración importada a la lista del combobox.

![Lista con configuración importada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_desplegable_seac_complementario.png)

Al seleccionar "seac_complementario" se cargan sus datos en la ventana.

![seac_complementario seleccionado](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_seac_complementario_seleccionado.png)

### Exportar

Al posicionar el cursor sobre "Exportar" se resalta la opción.

![Hover sobre exportar](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_menu_exportar.png)

Si se presiona sin una configuración seleccionada se muestra un aviso indicando que se exportará el archivo sin configuración.

![Mensaje exportar sin configuración](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_exportar_sin_seleccion_mensaje.png)

Luego se abre el diálogo para guardar el archivo con el nombre "configurar_informe.json".

![Diálogo guardar configurar_informe.json](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_exportar_sin_seleccion_dialogo.png)

Al guardar se muestra un mensaje indicando la ruta del archivo exportado.

![Mensaje configuración exportada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_exportar_sin_seleccion_mensaje_guardado.png)

Si se selecciona una configuración, como "prueba_configuracion", y se presiona "Exportar", se abre el diálogo para guardar una copia del perfil.

![prueba_configuracion seleccionado](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_prueba_configuracion_seleccionado.png)

![Diálogo guardar prueba_configuracion.json](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_exportar_dialogo.png)

Al guardar se muestra el mensaje con la ruta del archivo exportado y luego se limpia la ventana.

![Mensaje configuración exportada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_exportar_mensaje.png)

### Eliminar

Al posicionar el cursor sobre "Eliminar" se resalta la opción.

![Hover sobre eliminar](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_menu_eliminar.png)

Si se presiona sin una configuración seleccionada se muestra un mensaje de error.

![Mensaje sin configuración seleccionada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_eliminar_sin_seleccion_mensaje.png)

Si se selecciona "predeterminada" y se presiona "Eliminar" se muestra un mensaje indicando que no puede eliminarse.

![predeterminada seleccionado](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_predeterminada.png)

![Mensaje no se puede eliminar predeterminada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_eliminar_predeterminada_mensaje.png)

Al aceptar se limpian el combobox y los campos.

![Ventana vacía](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe.png)

Si se selecciona una configuración eliminable, como "configuracion_eliminar", se cargan sus datos.

![configuracion_eliminar seleccionado](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_eliminar_configuracion_seleccionada.png)

Al presionar "Eliminar" se muestra un mensaje de confirmación.

![Mensaje confirmar eliminación](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_eliminar_confirmacion_mensaje.png)

Si se cancela, la configuración se mantiene seleccionada.

![Eliminación cancelada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_eliminar_cancelado.png)

Si se acepta, la configuración se elimina y ya no aparece en la lista desplegable.

![Lista sin la configuración eliminada](images/v0.2.0/generar%20informe/seccion_generar_configurar_informe_desplegable_sin_configuracion_eliminar.png)

## Registro de informe

Esta funcionalidad se encuentra en desarrollo, por tanto al presionar el botón mostrara un mensaje con esa información

![Botón registro de informes](images/v0.2.0/generar%20informe/seccion_generar_boton_registro_informes.png)

Mensaje que se muestra en pantalla

![Mensaje registro de informes](images/v0.2.0/generar%20informe/seccion_generar_registro_informes_mensaje.png)

<table width="1000">
  <tr>
    <td width="500" align="left"><p>Planificación y evidencia</p></td>
  </tr>
  <tr>
    <td width="500" align="left">❮ <a href="Planificacion-y-evidencia">Anterior</a></td>
  </tr>
</table>