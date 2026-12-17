# Seacinforme v0.2.0 - Manual de uso

# ¿Qué es Seacinforme?
Seacinforme es un programa de escritorio que permite crear informes en HTML. La estructura del informe está fijada y no se puede modificar, pero, al tratarse de un archivo HTML, puedes editarlo con el editor de texto de tu preferencia.

Seacinforme es gratuito, pero de código cerrado. [Puedes leer la licencia](/LICENSE.es)

# Requisitos del sistema

- Windows 11 o posterior.
- Ubuntu 22.04 o posterior.

# Instalación

| Sistema | Enlace                                        |
| ------- | --------------------------------------------- |
| Windows | [Instalación en Windows](Instalacion-windows) |
| Ubuntu  | [Instalación en Ubuntu](Instalacion-ubuntu)   |

# Estructura del informe

```mermaid
---
title: Informe de calidad
config:
    theme: 'dark'
    treeView:
        rowIndent: 30
        paddingY: 12
        lineThickness: 2
        filenameIcons:
            html: 'logos:html'
    themeVariables:
        highlightBg:     rgba(7, 255, 127, 0.92)
        highlightStroke: '#050106'
        treeView:
            labelColor: '#FD7E14'
            lineColor: '#007BFF'
            labelFontSize: '20px'
    
---

treeView-beta
📝 informe_calidad.html/ :::highlight
├── Encabezado
│   ├── ID del requerimiento
│   ├── Nombre del requerimiento
│   ├── Fecha de inicio
│   ├── Fecha de término
│   └── Estado del requerimiento
├── Descripción del requerimiento
│   └── Texto
├── Resumen de la ejecución de las pruebas
│   ├── Enlace de la figura
│   └── Pie de la figura
├── Incidentes
│   ├── Sin incidentes
│   └── Tabla de incidentes
├── Consideraciones generales
│   ├── Sin consideraciones
│   └── Texto
├── Personas involucradas
│   ├── Responsables
│   └── Solicitantes
├── Planificación y evidencia
│   ├── Planificación
│   │   └── Enlace a la planificación
│   └── Evidencia
│       └── Enlace a la evidencia
└── Pie del informe
```

<br>

# Informe de calidad

Estos son ejmplos del informe que genera el programa Seacinforme.

Ejemplo 1

![Informe de calidad](images/v0.1.0_v0.1.1/informe_de_calidad_v1.png)

Ejemplo 2

![Informe de calidad](images/v0.1.0_v0.1.1/informe_de_calidad_v2.png)

<br>

# Uso de Seacinforme

## Pantalla de inicio

Haz clic en el ícono del programa y visualiza la primera ventana:

![Imagen de inicio](images/v0.2.0/seacinforme_inicio.png)

En la imagen, en el lado izquierdo encontrarás las secciones con las cuales vas a interactuar. Si colocas el cursor del ratón sobre los botones, estos cambian de color para indicar que son interactivos. Haz clic en el nombre para acceder a la sección.

Así se ve el cambio de color.

![Imagen de inicio](images/v0.2.0/boton_salir.png)

Si quieres salir del programa  tienes dos opciones: una es hacer clic en el botón Salir y la otra en la X de la ventana.

En los siguientes enlaces puedes acceder a las secciones.

- [Sección Encabezado](Encabezado)
- [Sección Descripción del requerimiento](Descripcion-requerimiento)
- [Sección Figura](Figura)
- [Sección Incidentes](Incidentes)
- [Sección Consideraciones generales](Consideraciones-generales)
- [Sección Responsables](Responsables)
- [Sección Solicitantes](Solicitantes)
- [Sección Planificación y evidencia](Planificacion-y-evidencia)
- [Sección Generar informe](Generar-informe)


<table width="1000">
  <tr>
    <td width="500" align="left"><p></p></td>
    <td width="500" align="right"><p>Encabezado</p></td>
  </tr>
  <tr>
    <td width="500" align="left"></td>
    <td width="500" align="right"><a href="Encabezado">Siguiente</a> ❯</td>
  </tr>
</table>