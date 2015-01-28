# Promidocs
Proceso de minado de documentos.

## REQUERIMIENTO
* Habilidad para transferir imágenes escaneadas a un servicio que lea e intuya diferentes campos dentro del pedimiento.
* Debe tomar en cuenta diferentes formatos y leer campos específicos.
* Debe entregar un archivo que contenga información relevante para los nuevos sistemas de pedimentos digitales.
* Debe proveer un procedimiento para digitalizar aquellos pedimentos que no pudieron ser leídos automáticamente.
* Debe proveer un procedimiento de validación para los pedimentos que fueron leídos.

## PROPUESTA DE DIGITALIZACIÓN DE PEDIMENTOS

* El cliente escanea los documentos con características específicas para facilitar su lectura.
* El cliente graba las imágenes escaneadas en un lugar específico de su sistema de archivos.
* Inspiracode levanta las imágenes e intenta leerlas
* Todo lo que los componentes de Inspiracode puedan leer lo entregan digitalizado en el formato requerido
* Todo lo que los componentes de Inspiracode NO puedan leer lo entregan para su captura en un programa que facilite al usuario realizar esta operación (solo aquellos campos que los componentes automáticos no pudieron leer)

## COMPONENTES QUE INFLUYEN EN LA SOLUCIÓN

* **Zona de despegue del cliente**: Carpeta que contiene las imagenes escaneadas.
* **Impulsor de documentos**: Elemento que carga los documentos del cliente en el ambiente de digitalización
* **Zona de aterrizaje del cliente**: Carpeta que recibe los archivos de texto con los datos leídos de las imágenes procesadas.
* **Zona de aterrizaje de PROMIDOCS**: Carpeta que recibe las imagenes escaneadas del cliente.
* **Zona de despegue de PROMIDOCS**: Carpeta que contiene los archivos de texto con los datos leídos de las imágenes procesadas.
* **OCRator**: Elemento que se encarga de recoger las imágenes de la zona de aterrizaje de PROMIDOCS y enviarlas a los diferentes proveedores de OCR.
* **Oráculo**: Elemento que se encarga de validar la lectura contra los requerimientos de los campos de datos. El Oráculo puede devolver los documentos al OCRator para un segundo intento de lectura, puede entregar los documentos a la Zona de despegue de PROMIDOCS o los puede asignar para captura manual en la aplicación MANDator.
* **MANDator**: Aplicación de captura manual, recibe imágenes para ser capturadas por usuarios por fallas en la lectura realizada por OCRator o como muestréo de auditoría de calidad.
* **Proveedores de OCR**: PROMIDOCS puede conectarse a uno o más proveedores de servicio de OCR sobre imágenes escaneadas para su lectura.
