**Documentación Frontend-SonarCloud**

SonarCloud es una plataforma en la nube para la gestión de la calidad del código y la detección de problemas de seguridad en proyectos de software. Proporciona análisis estático de código para identificar errores, vulnerabilidades, código duplicado, mala cobertura de pruebas y otros problemas que afectan la mantenibilidad y la robustez de una aplicación. 

Cuando introducimos nuestro código en Sonar nos da lo siguiente : 

![image](https://github.com/user-attachments/assets/c7dd0859-2fc5-4302-b3e7-82552892c527)

Este informe incluye métricas clave sobre la calidad del código, destacando problemas que afectan aspectos como seguridad, confiabilidad y mantenibilidad.

Resumen de resultados de SonarCloud:

**Seguridad (Security):**

* 6 problemas abiertos con una calificación de C.

* Estos problemas pueden implicar vulnerabilidades que podrían ser explotadas en el sistema. Es esencial abordar al menos algunos de estos problemas, priorizando los de mayor severidad.

**Confiabilidad (Reliability):**

* 13 problemas abiertos con una calificación de D.

* Esto indica que hay defectos en el código que podrían causar fallos durante su ejecución. Resolver al menos parte de estas incidencias mejorará la estabilidad del software.

**Mantenibilidad (Maintainability):**

* 161 problemas abiertos, pero con una calificación de A.

* Aunque hay muchas incidencias relacionadas con mantenibilidad, estas son de menor prioridad en comparación con seguridad y confiabilidad. Resolver problemas aquí mejora la claridad y el mantenimiento a largo plazo del código.

**Duplicación (Duplications):**

* Hay un 5.9% de duplicación en 5.3k líneas de código.

* Reducir las duplicaciones es importante para evitar redundancias que compliquen el mantenimiento y aumenten el riesgo de errores.

**Cobertura (Coverage):**

* No se encuentra configurada la cobertura de pruebas.

* Esto significa que no se está midiendo cuánto del código está siendo cubierto por pruebas automatizadas. Configurar esto es crucial para garantizar la calidad.

Ahora vamos a proceder a corregir las incidencias que hemos seleccionado 

**1ª Incidencia **

![Imagen de WhatsApp 2024-12-21 a las 13 16 33_51df48ec](https://github.com/user-attachments/assets/3e40e3e6-c567-412a-8f65-9441ab72b8ae)

La incidencia que se muestra en la imagen hace referencia a un bloque de líneas de código que están comentadas y que SonarCloud sugiere eliminar.

SonarCloud detecta este tipo de problemas porque el código comentado afecta la mantenibilidad del proyecto. Aunque comentar código puede ser útil durante el desarrollo, mantener bloques de código comentado en el repositorio puede generar confusión entre los desarrolladores, dificultar la lectura y provocar que partes obsoletas del código queden almacenadas innecesariamente.

Para ello vamos al lugar que nos indican en el código y vamos a borrar (explicamos lo que hemos hecho)

**2ª Incidencia **

![image](https://github.com/user-attachments/assets/459121b4-2468-45b0-ab4c-405e2252a28e)

La incidencia reportada se refiere al uso inadecuado de operadores para comparar cadenas de texto (Strings) o tipos envolventes (Boxed types), donde se debe emplear el método equals() en lugar del operador ==.

En Java (y en muchos lenguajes similares), el operador == compara referencias de memoria cuando se usa con objetos, incluidos Strings y tipos envolventes como Integer, Boolean, etc. Esto puede llevar a resultados inesperados, especialmente si las referencias apuntan a diferentes objetos que contienen valores equivalentes.

El método equals(), en cambio, compara el contenido de los objetos, lo que garantiza una comparación lógica y precisa. (Explicamos lo que hemos hecho)

**3ª Incidencia **

![image](https://github.com/user-attachments/assets/a797d244-9608-476d-b00e-ebf1999a0595)

La incidencia hace referencia a una mala gestión de la clase Random en Java. Específicamente, SonarCloud indica que la instancia de Random debería ser creada y reutilizada en lugar de generarla repetidamente.

La clase Random se utiliza para generar números aleatorios. Si se crean múltiples instancias de Random dentro de un período de tiempo muy corto (especialmente en bucles), pueden producirse problemas, como la generación de valores redundantes o poco aleatorios debido a que comparten la misma semilla inicial basada en el tiempo del sistema. Esto afecta la confiabilidad del programa. (Explicamos lo que hemos hecho)

**4ª Incidencia **

![image](https://github.com/user-attachments/assets/93d15de0-5aca-4347-a6fd-c1cb6ed1a148)

Esta incidencia sugiere un cambio menor para hacer que el código sea más legible y consistente con las normas de nomenclatura definidas. Se debería renombrar el campo video_user a algo como videoUser para cumplir con el formato esperado por la expresión regular ^[a-z][a-zA-Z0-9]*$. Esto facilita la mantenibilidad del código a largo plazo.

**5ª Incidencia **

![image](https://github.com/user-attachments/assets/dc0cd25c-d4db-438d-92e1-c4f9c3abb794)

Este problema sugiere limpiar el código eliminando una declaración vacía que no tiene ningún propósito funcional. Esto ayuda a mantener el código más claro y a evitar confusiones futuras. La corrección implica revisar y eliminar el statement vacío en la línea 13, verificando si fue un descuido o si requiere reemplazo por un bloque válido.
