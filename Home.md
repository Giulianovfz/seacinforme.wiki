# Seacinforme v0.1.0 - Manual de uso

# ¿Qué es Seacinforme?
Seacinforme es un software de escritorio que permite crear informes en **HTML**. La estructura del informe está establecida. Esta no puede ser cambiada, pero al tener el informe en **HTML** puedes editarlo con el editor de texto de tu preferencia.

La licencia permite que el usuario pueda crear informes de forma gratuita. Es de código cerrado. [Puedes leer la licencia](/LICENSE.es)

# Requisitos del sistema

- Windows 11 o superior
- Ubuntu 22.04 o superior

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
        highlightBg: 	rgba(7, 255, 127, 0.92)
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
│   ├── Fecha de termino
│   └── Estado del requerimiento
├── Descripción del requerimiento
│   └── Texto
├── Resumen de la ejecución de las Pruebas
│   ├── Enlace de la Figura
│   └── Pie de la Figura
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
<br>

# Uso de Seacinforme

Haz clic en el ícono de la aplicación y visualiza la primera ventana:

![Imagen de inicio](images/seacinforme_inicio.png)

En la imagen, en el sector izquierdo, encontrarás las secciones con las cuales vas a interactuar. Si posicionas el mouse sobre los botones, estos cambiarán de color para indicar que estás en esa región. Haz clic en el nombre para ingresar a la sección.

Así se ve el cambio de color.

![Imagen de inicio](images/boton_salir.png)

Si quieres salir de la aplicación tienes dos opciones: una es presionar el botón salir y la otra es presionar la "x" de la ventana.

En los siguientes enlaces podrás visualizar las secciones.

  - [Sección Encabezado](Encabezado)
  - [Sección Descripción del requerimiento](Descripcion-requerimiento)
  - [Sección Figura](Figura)
  - [Sección Incidentes](Incidentes)
  - [Sección Consideraciones generales](Consideraciones-generales)
  - [Sección Responsables](Responsables)
  - [Sección Solicitantes](Solicitantes)
  - [Sección Planificación y evidencia](Planificacion-y-evidencia)
  - [Sección Generar informe](Generar-informe)


<br>
<br>

# Este es el informe

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//ES" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">

<head>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    <title>informe de aseguramiento de calidad</title>
</head>

<body>
<table align="center" border="0" cellpadding="0" cellspacing="0" width="600" style="border-collapse:collapse; font-family:Arial,sans-serif">
        <tbody><tr>
            <td style="font-size:14px; vertical-align: center; background-color: #E0C9D2; background-repeat:no-repeat; background-size:100%; padding:1.5em 1.1em 1.5em 1.1em; border-radius: 16px 16px 0 0">
                <div style="padding: 15px 10px 8px 10px; color:#fff; background: linear-gradient(45deg, #740b2f, #ad1448, #8b0d38); border-radius:6px">
                    <p style="font-size: 14px;margin: 4.8px; font-size: 12px; font-weight: 300; font-style:italic">SEACINFORME-UBUNTU-003</p>
                    <p style="font-size: 14px;margin: 4.8px; font-size: 20px; font-weight: bold">Crear un informe de la ejecución de un requerimiento, con estructura HTML para enviar por correo electrónic</p>
                    <p style="font-size: 14px;margin: 4.8px; font-size: 12px; font-style: italic"><img src="https://img.icons8.com/?size=100&id=39007&format=png&color=ffffff" width="14px" alt="calendar-plus"> 24/07/2026 - 24/07/2026</p>
                    <div style="margin-left: 10px; margin-top: 5px"><p style="color: #000000; border-radius:4px; width:200px; text-align:center; font-size:12px; font-weight:600; padding:5px; background: #FD7E14"><b>En progreso</b></p>
                    </div>
                </div>
                <div style="margin-top: 20px; background-color: #fff; border-radius:6px">
                    <div style="margin-top: 0px; background-color: #8b0d38; border-radius: 6px 6px 0 0; border-top: 8px">
                        <h3 style="color: #ffffff; margin-left: 20px; padding: 5px 0 5px 0"><b>Descripción del requerimiento</b></h3>
                    </div>
                    <div style="margin: 0 20px 0 20px; padding: 5px 0 10px 0">
                        <p style="font-size:14px; color: #2D1540;">Se solicita realizar un informe en lenguaje de marcado (HTML), el cual será enviado por correo electrónico; contiene el proceso realizado para llevar a cabo el requerimiento solicitado, detallando resultados, incidentes, consideraciones, responsables, solicitantes, planificación y evidencia. Puedes ingresar listas con enlaces si es necesario como se muestra a continuación:</p></br>
                        <ul>
                            <li style="color: #ed1e79; margin-bottom:10px">
                                <span style="color: #2d1540; font-size:14px">Presentamos el primer nivel de la lista, no se incorpora enlace</span>
                            </li>
                            <ul>
                                <li style="color: #ed1e79;margin-bottom:10px">
                                    <span style="color :#2d1540; font-size:14px">Segúndo nivel de la lista, ingresa <a href="https://github.com/Giulianovfz" target="_blank">Perfil de Github</a></span>
                                </li>
                                <li style="color: #ed1e79;margin-bottom:10px">
                                    <span style="color :#2d1540; font-size:14px">Continuamos el segundo nivel</span>
                                </li>
                                <ul>
                                    <li style="color: #ed1e79;margin-bottom:10px">
                                        <span style="color :#2d1540; font-size:14px">Creamos un tercer nivel y último nivel</span>
                                    </li>
                                    <li style="color: #ed1e79;margin-bottom:10px">
                                        <span style="color :#2d1540; font-size:14px">Ver página web <a href="www.python.org" target="_blank">Python</a></span>
                                    </li>
                                </ul>
                                <li style="color: #ed1e79;margin-bottom:10px">
                                    <span style="color :#2d1540; font-size:14px">Siempre el nivel es un signo "-" más un espacio</span>
                                </li>
                            </ul>
                        </ul>
                        <ul>
                            <li style="color: #ed1e79; margin-bottom:10px">
                                <span style="color: #2d1540; font-size:14px">El primer nivel no debe contener sangría</span>
                            </li>
                        </ul>
                    </div>
                </div>
                <div style="margin-top: 20px; background-color: #fff; border-radius:6px">
                    <div style="margin-top: 0px; background-color: #8b0d38; border-radius: 6px 6px 0 0;border-top:8px">
                        <h3 style="color: #ffffff; margin-left: 20px; padding: 5px 0 5px 0"><b>Resumen de la ejecución de pruebas</b></h3>
                    </div>
                    <div style="padding:20px 20px 20px 20px">
                        <table cellpadding="0" cellspacing="0" width="100%" style="border-collapse: collapse; text-align:center; table-layout: fixed;">
                            <tr style="font-size: 14px;">
                                <td style="font-size: 14px; color: #5C6376; vertical-align:center;">
                                    <img style="width: 520px; border-radius: 6px 6px 6px 6px;" alt="Figuras" src="https://www.canva.com/design/DAFIFt_7Rz4/5GfYRLatIvH5eRKWAtj_2A/screen">
                                    <p style="font-size:13px; font-weight: bold;">Figura 1. Casos de pruebas previos a la puesta en marcha</p>
                                </td>
                            </tr>
                            <tr style="font-size: 14px;">
                                <td style="font-size: 14px; color: #5C6376; vertical-align:center;">
                                    <img style="width: 520px; border-radius: 6px 6px 6px 6px;" alt="Figuras" src="https://www.canva.com/design/DAHJzAPM_5g/LE2fpWHr9g18dL9cN1dVXw/screen">
                                    <p style="font-size:13px; font-weight: bold;">Figura 2. Casos de pruebas retorno a estado anterior a la pre-puesta en marcha</p>
                                </td>
                            </tr></table>
                        <p style="color:#2d1540;font-size:14px"><b>Nota:</b> Los estados de los casos de prueba se interpretan de la siguiente manera:</p>
                        <ul>
                            <li style="color:#ed1e79;margin-bottom:10px">
                                <span style="color: #2d1540; font-size:14px"><b>Aprobada:</b> Caso de prueba ejecutado correctamente, cumpliendo el resultado esperado.</span>
                            </li>
                            <li style="color:#ed1e79;margin-bottom:10px">
                                <span style="color: #2d1540; font-size:14px"><b>Pendiente:</b> Caso de prueba en espera de ejecución.</span>
                            </li>
                            <li style="color:#ed1e79;margin-bottom:10px">
                                <span style="color: #2d1540; font-size:14px"><b>Fallida:</b> Caso de prueba ejecutado cuyo resultado difiere del esperado. Los errores detectados se describen en la sección de incidentes.</span>
                            </li>
                            <li style="color: #ed1e79; margin-bottom:10px">
                                <span style="color: #2d1540; font-size:14px"><b>Bloqueada:</b> Caso de prueba que no puede ejecutarse debido a la existencia de uno o más incidentes, restricciones técnicas o falta de recursos necesarios.</span>
                            </li>
                            <li style="color: #ed1e79; margin-bottom:10px">
                                <span style="color: #2d1540; font-size:14px"><b>No Aplica:</b> Caso de prueba cuya ejecución no corresponde a validaciones a nivel de usuario, ya que se relaciona con historias técnicas, configuraciones o requisitos no funcionales.</span>
                            </li>
                        </ul>
                    </div>
                </div> 
                <div style="margin-top: 20px; background-color: #fff; border-radius: 6px">
                    <div style="margin-top: 0px; background-color: #8b0d38; border-radius:6px 6px 0 0; border-top:8px">
                        <h3 style="color: #ffffff; margin-left: 20px; padding: 5px 0 5px 0"><b>Incidentes</b></h3>
                    </div>
                    <div style="margin-top: 20px;">
                        <div style="padding: 10px 8px 20px 8px">
                        <table cellspacing="0" cellpadding="0" width="100%" style="border-collapse: collapse; border-spacing: 0; overflow: hidden">
                            <tbody>
                                <tr width="100%" style="background: #E0C9D2; border-top:2px solid #ad1448; border-bottom:2px solid #ad1448" height="32">
                                    <td width="10%" style="font-size: 14px; vertical-align: center; text-align: center; color: #2d1540" height="32">
                                        <p style="font-size:14px; font-size:12px; line-height:12px">TC</p>
                                    </td>
                                    <td width="60%" style="font-size: 14px; vertical-align: center; text-align: center; color: #2d1540" height="32">
                                        <p style="font-size:14px; font-size:12px; line-height:12px">Descripción</p>
                                    </td>
                                    <td width="20%" style="font-size: 14px; vertical-align: center; text-align: center; color: #2d1540" height="32">
                                        <p style="font-size:14px; font-size:12px; line-height:12px">Asignado</p>
                                    </td>
                                    <td width="10%" style="font-size: 14px; vertical-align: center; text-align: center; color: #2d1540" height="32">
                                        <p style="font-size: 14px; font-size: 12px;line-height: 12px">Estado</p>
                                    </td>
                                </tr>
                                <tr width="100%" height="32">
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">TC01</p>
                                    </td>
                                    <td width="60%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px; text-align: left; padding: 0 6px 0 6px;">Error con ventanas nativas de “-–file-selection” de Zenity 4.0.1 en Ubuntu 24.04</p>
                                    </td>
                                    <td style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Giuliano Viacava</p>
                                    </td>
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Abierto</p>
                                    </td>
                                </tr>
                                <tr width="100%" height="32">
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">TC02</p>
                                    </td>
                                    <td width="60%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px; text-align: left; padding: 0 6px 0 6px;">Error al incorporar icono al .exe de Windows 11</p>
                                    </td>
                                    <td style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Giuliano Viacava</p>
                                    </td>
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Abierto</p>
                                    </td>
                                </tr>
                                <tr width="100%" height="32">
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">TC03</p>
                                    </td>
                                    <td width="60%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px; text-align: left; padding: 0 6px 0 6px;">Error en la instalación de .deb en versiones distintas a Ubuntu 25.10</p>
                                    </td>
                                    <td style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Giuliano Viacava</p>
                                    </td>
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Cerrado</p>
                                    </td>
                                </tr>
                                <tr width="100%" height="32">
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">TC04</p>
                                    </td>
                                    <td width="60%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px; text-align: left; padding: 0 6px 0 6px;">Error con los mensajes en pantalla, mostrar las opciones de pregunta “—question” de zenity en Ubuntu 20.04, 24.04 y 26.04</p>
                                    </td>
                                    <td style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Giuliano Viacava</p>
                                    </td>
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Cerrado</p>
                                    </td>
                                </tr>
                                <tr width="100%" height="32">
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">TC05</p>
                                    </td>
                                    <td width="60%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px; text-align: left; padding: 0 6px 0 6px;">Error con los mensajes en pantalla, mostrar las opciones de advertencia “--warning” de zenity en Ubuntu 20.04, 24.04 y 26.04</p>
                                    </td>
                                    <td style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Giuliano Viacava</p>
                                    </td>
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Cerrado</p>
                                    </td>
                                </tr>
                                <tr width="100%" height="32">
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">TC06</p>
                                    </td>
                                    <td width="60%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px; text-align: left; padding: 0 6px 0 6px;">Error con los mensajes en pantalla, mostrar las opciones de información “--info” de zenity en Ubuntu 20.04, 24.04 y 26.04</p>
                                    </td>
                                    <td style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Giuliano Viacava</p>
                                    </td>
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Cerrado</p>
                                    </td>
                                </tr>
                                <tr width="100%" height="32">
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">TC07</p>
                                    </td>
                                    <td width="60%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px; text-align: left; padding: 0 6px 0 6px;">Error con los mensajes en pantalla, mostrar las opciones de error “--error” de zenity en Ubuntu 20.04, 24.04 y 26.04</p>
                                    </td>
                                    <td style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Giuliano Viacava</p>
                                    </td>
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Cerrado</p>
                                    </td>
                                </tr>
                                <tr width="100%" height="32">
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">TC08</p>
                                    </td>
                                    <td width="60%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px; text-align: left; padding: 0 6px 0 6px;">Error con fuentes en Ubuntu 25.10, versión de tkinter instalada 9.0</p>
                                    </td>
                                    <td style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Giuliano Viacava</p>
                                    </td>
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Cerrado</p>
                                    </td>
                                </tr>
                                <tr width="100%" height="32">
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">TC09</p>
                                    </td>
                                    <td width="60%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px; text-align: left; padding: 0 6px 0 6px;">Error en posición dinámica de la ventana emergente de estructura de formato en Windows</p>
                                    </td>
                                    <td style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Giuliano Viacava</p>
                                    </td>
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Abierto</p>
                                    </td>
                                </tr>
                                <tr width="100%" height="32">
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">TC11</p>
                                    </td>
                                    <td width="60%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px; text-align: left; padding: 0 6px 0 6px;">Error al incorporar icono a las ventana ventana emergente estructura de formato en Windows</p>
                                    </td>
                                    <td style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Giuliano Viacava</p>
                                    </td>
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Abierto</p>
                                    </td>
                                </tr>
                                <tr width="100%" height="32">
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">TC12</p>
                                    </td>
                                    <td width="60%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px; text-align: left; padding: 0 6px 0 6px;">Error al incorporar icono a las ventana ventana emergente agregar personas en Windows</p>
                                    </td>
                                    <td style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Giuliano Viacava</p>
                                    </td>
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Abierto</p>
                                    </td>
                                </tr>
                                <tr width="100%" height="32">
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">TC13</p>
                                    </td>
                                    <td width="60%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px; text-align: left; padding: 0 6px 0 6px;">Error con fuentes en Windows 11, versión de tkinter instalada 8.5</p>
                                    </td>
                                    <td style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Giuliano Viacava</p>
                                    </td>
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Cerrado</p>
                                    </td>
                                </tr>
                                <tr width="100%" height="32">
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">TC14</p>
                                    </td>
                                    <td width="60%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px; text-align: left; padding: 0 6px 0 6px;">Error al guardar archivo en Windows, problemas con el directorio</p>
                                    </td>
                                    <td style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540; border-right: 1px solid #ad1448;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Giuliano Viacava</p>
                                    </td>
                                    <td width="10%" style="font-size: 14px; color: #5C6376; vertical-align: center; text-align: center; color: #2D1540;" height="32">
                                        <p style="font-size: 14px; font-size: 12px; line-height: 12px;">Cerrado</p>
                                    </td>
                                </tr></tbody>
                        </table>
                        </div>
                    </div>
                </div>
                <div style="margin-top:20px; background-color: #fff; border-radius:6px">
                    <div style="margin-top:0px; background-color: #8b0d38; border-radius:6px 6px 0 0; border-top:8px">
                        <h3 style="color: #ffffff; margin-left:20px; padding:5px 0 5px 0"><b>Consideraciones generales</b></h3>
                    </div>
                    <div style="margin: 0 20px 0 20px; padding: 5px 0 10px 0">
                        
                        <ul>
                            <li style="color: #ed1e79; margin-bottom:10px">
                                <span style="color: #2d1540; font-size:14px">Permite que usuario reduzca el tiempo en la creación del informe, versus la edición manual del HTML</span>
                            </li>
                        </ul>
                        <ul>
                            <li style="color: #ed1e79; margin-bottom:10px">
                                <span style="color: #2d1540; font-size:14px">En la sección Figura, el enlace ingresado fue pensado para un flujo de trabajo con la plataforma Canva, por tanto para lograr transformar ese enlace en una imagen se reemplaza la palabra view por screen, por tanto si utilizas otra plataforma y tu enlace incorpora esta palabra sera reemplazada debes tener esto en consideración</span>
                            </li>
                            <ul>
                                <li style="color: #ed1e79;margin-bottom:10px">
                                    <span style="color :#2d1540; font-size:14px">enlace original "https://www.canva.com/design/DAFIFt_7Rz4/5GfYRLatIvH5eRKWAtj_2A/view"</span>
                                </li>
                                <li style="color: #ed1e79;margin-bottom:10px">
                                    <span style="color :#2d1540; font-size:14px">enlace modificado "https://www.canva.com/design/DAFIFt_7Rz4/5GfYRLatIvH5eRKWAtj_2A/screen"</span>
                                </li>
                            </ul>
                        </ul>
                        <ul>
                            <li style="color: #ed1e79; margin-bottom:10px">
                                <span style="color: #2d1540; font-size:14px">Al archivo de incidentes le puedes asignar el nombre que quieras, pero a la hoja no le debes modificar el nombre ni los encabezados de las columnas, puedes editar el tamaño de las columnas y filas, el tipo de fuente, alineación vertical y horizontal</span>
                            </li>
                        </ul>
                        <ul>
                            <li style="color: #ed1e79; margin-bottom:10px">
                                <span style="color: #2d1540; font-size:14px">Responsables y solicitantes incorporan una tabla en una base de datos, por tanto nombres ingresados permanecen registrados</span>
                            </li>
                        </ul>
                        <ul>
                            <li style="color: #ed1e79; margin-bottom:10px">
                                <span style="color: #2d1540; font-size:14px">En Planificación y evidencia puedes ingresar cualquier tipo de enlace</span>
                            </li>
                        </ul>
                    </div>
                </div>
                <div style="margin-top:20px; background-color: #fff; border-radius:6px">
                    <div style="margin-top:0px; background-color: #8b0d38; border-radius:6px 6px 0 0; border-top:8px">
                        <h3 style="color: #ffffff; margin-left:20px; padding:5px 0 5px 0">Personas involucradas</h3>
                    </div>
                    <div style="padding:0 20px 0 20px">
                        <h3 style="color: #491966; padding:5px 0 5px 0"><b>Responsables</b>
                        </h3>
                        <div>
                            <ul>
                                <li style="color: #ED1E79; margin-bottom: 10px;">
                                    <span style="color: #2D1540; font-size: 14px;">Giuliano Viacava</span>
                                </li>
                                <li style="color: #ED1E79; margin-bottom: 10px;">
                                    <span style="color: #2D1540; font-size: 14px;">Pablo Neruda</span>
                                </li>
                                <li style="color: #ED1E79; margin-bottom: 10px;">
                                    <span style="color: #2D1540; font-size: 14px;">Victor Jara</span>
                                </li>
                            </ul>
                        </div>
                    </div>
                    <div style="padding: 1px 20px 10px 20px">
                        <h3 style="color: #491966; padding:5px 0 5px 0"><b>Solicitantes</b></h3>
                        <div>    
                            <ul>
                                <li style="color: #ED1E79; margin-bottom: 10px;">
                                    <span style="color:#2D1540; font-size: 14px;">Gabriela Mistral</span>
                                </li>
                                <li style="color: #ED1E79; margin-bottom: 10px;">
                                    <span style="color:#2D1540; font-size: 14px;">Violeta Parra</span>
                                </li>
                            </ul>
                        </div>
                    </div>
                </div>
                <div style="margin-top: 20px; background-color: #fff; border-radius:6px">
                    <div style="margin-top:0px; background-color: #8b0d38; border-radius:6px 6px 0 0; border-top:8px">
                        <h3 style="color: #ffffff; padding:5px 0 5px 20px"><b>Planificación y evidencia</b></h3>
                    </div>
                    <div style="padding:20px">
                        <table cellpadding="0" cellspacing="0" width="100%" style="border-collapse:collapse">
                            <tbody>
                                <tr>
                                <td style="font-size: 14px; vertical-align:middle" align="center">
                                    <div style="border:1px solid #8b0d38; padding:5px; font-size:14px; font-weight:bold; width:200px; margin-bottom:15px; border-radius: 10px; text-align: center; background: #E0C9D2">
                                        <a href="https://docs.google.com/spreadsheets/d/e/2PACX-1vRdoN31AbkTXRl5dvp_sUFKKYPgl8bcZJreO30SO-Ad7hsXZ48TMMgvaked5RGend-SQ3rX90H1GBug/pubhtml" style="color: #8b0d38" target="_blank">Planificación</a><img src="https://img.icons8.com/?size=100&id=zWS3SNRj7odb&format=png&color=8b0d38" alt="external-link" style="width: 14px; height: 14px; margin-left: 5px">
                                    </div>
                                    <div style="border:1px solid #8b0d38; padding:5px; font-size:14px; font-weight:bold; width:200px; margin-bottom:15px; border-radius: 10px; text-align: center; background: #E0C9D2">
                                        <a href="https://docs.google.com/spreadsheets/d/e/2PACX-1vRdoN31AbkTXRl5dvp_sUFKKYPgl8bcZJreO30SO-Ad7hsXZ48TMMgvaked5RGend-SQ3rX90H1GBug/pubhtml" style="color: #8b0d38" target="_blank">Evidencias</a><img src="https://img.icons8.com/?size=100&id=zWS3SNRj7odb&format=png&color=8b0d38" alt="external-link" style="width: 14px; height: 14px; margin-left: 5px">
                                    </div> 
                                </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>    
            </div>
            </td>
        </tr>
        <tr>
            <td style="background: linear-gradient(45deg, #740b2f, #ad1448, #8b0d38); font-size:14px; color: #ffffff; vertical-align: center;border-radius: 0 0 16px 16px">
                <div style="text-align: center; padding: 2px">
                    <h2>Informe de calidad del requerimiento</h2>
                </div>
            </td>
        </tr>
        </tbody>
    </table>
</body>

</html>