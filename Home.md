**Documentación Frontend-SonarCloud**

SonarCloud es una plataforma en la nube para la gestión de la calidad del código y la detección de problemas de seguridad en proyectos de software. Proporciona análisis estático de código para identificar errores, vulnerabilidades, código duplicado, mala cobertura de pruebas y otros problemas que afectan la mantenibilidad y la robustez de una aplicación. 

Ahora vamos a proceder a corregir las incidencias que hemos seleccionado 

1ª Incidencia 

![Imagen de WhatsApp 2024-12-21 a las 13 16 33_51df48ec](https://github.com/user-attachments/assets/3e40e3e6-c567-412a-8f65-9441ab72b8ae)

La incidencia que se muestra en la imagen hace referencia a un bloque de líneas de código que están comentadas y que SonarCloud sugiere eliminar.

SonarCloud detecta este tipo de problemas porque el código comentado afecta la mantenibilidad del proyecto. Aunque comentar código puede ser útil durante el desarrollo, mantener bloques de código comentado en el repositorio puede generar confusión entre los desarrolladores, dificultar la lectura y provocar que partes obsoletas del código queden almacenadas innecesariamente.

Para ello vamos al lugar que nos indican en el código y vamos a borrar
