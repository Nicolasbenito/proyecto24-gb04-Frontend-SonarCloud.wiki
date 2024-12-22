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

Para ello vamos al lugar que nos indican en el código y vamos a borrar la siguiente línea de código (La 406) :

![image](https://github.com/user-attachments/assets/436ad33b-7b45-4395-aefe-58bb779d239b)

Una vez borrado ya estaría solucionado.

**2ª Incidencia **

![image](https://github.com/user-attachments/assets/459121b4-2468-45b0-ab4c-405e2252a28e)

La incidencia reportada se refiere al uso inadecuado de operadores para comparar cadenas de texto (Strings) o tipos envolventes (Boxed types), donde se debe emplear el método equals() en lugar del operador ==.

En Java (y en muchos lenguajes similares), el operador == compara referencias de memoria cuando se usa con objetos, incluidos Strings y tipos envolventes como Integer, Boolean, etc. Esto puede llevar a resultados inesperados, especialmente si las referencias apuntan a diferentes objetos que contienen valores equivalentes.

El método equals(), en cambio, compara el contenido de los objetos, lo que garantiza una comparación lógica y precisa.

Por ello vamos a cambiar la siguiente línea de código: 

![image](https://github.com/user-attachments/assets/e20f5934-36fe-4a4f-8c51-95fdb11940ed)

Por esto : 

![image](https://github.com/user-attachments/assets/1897157a-e113-4cd9-a849-2521e1d3b8e5)

Y ya estaría.

**3ª Incidencia **

![image](https://github.com/user-attachments/assets/a797d244-9608-476d-b00e-ebf1999a0595)

La incidencia hace referencia a una mala gestión de la clase Random en Java. Específicamente, SonarCloud indica que la instancia de Random debería ser creada y reutilizada en lugar de generarla repetidamente.

La clase Random se utiliza para generar números aleatorios. Si se crean múltiples instancias de Random dentro de un período de tiempo muy corto (especialmente en bucles), pueden producirse problemas, como la generación de valores redundantes o poco aleatorios debido a que comparten la misma semilla inicial basada en el tiempo del sistema. Esto afecta la confiabilidad del programa.
Por tanto debemos cambiar aquí lo siguiente : 

![image](https://github.com/user-attachments/assets/c170f26b-e99c-4227-aa30-31e657f3d18b)

Por esto : 

![image](https://github.com/user-attachments/assets/2e0a6742-28fa-44d5-bbf1-1f0221950086)

Al hacer esto creamos una única instancia de Random para generar números aleatorios, que luego reutilizamos en el bucle. Esto mejora la eficiencia al evitar la creación de múltiples instancias y garantiza números más variados, evitando problemas de repetición o poca aleatoriedad.

**4ª Incidencia **

![image](https://github.com/user-attachments/assets/93d15de0-5aca-4347-a6fd-c1cb6ed1a148)

Esta incidencia sugiere un cambio menor para hacer que el código sea más legible y consistente con las normas de nomenclatura definidas. Se debería renombrar el campo video_user a algo como videoUser para cumplir con el formato esperado por la expresión regular ^[a-z][a-zA-Z0-9]*$. Esto facilita la mantenibilidad del código a largo plazo.

Para ello en este caso solo nos bastaría con quitar el guión bajo del nombre y estaría la incidencia solucionada.

![image](https://github.com/user-attachments/assets/a30f9f04-df4d-4bfa-bfa3-5f6768f0d270)

**5ª Incidencia **

![image](https://github.com/user-attachments/assets/dc0cd25c-d4db-438d-92e1-c4f9c3abb794)

Este problema sugiere limpiar el código eliminando una declaración vacía que no tiene ningún propósito funcional. Esto ayuda a mantener el código más claro y a evitar confusiones futuras. La corrección implica revisar y eliminar el statement vacío en la línea 13, verificando si fue un descuido o si requiere reemplazo por un bloque válido.

![image](https://github.com/user-attachments/assets/20e7a958-d795-48c6-a402-c9a02c9c3168)

En este caso nos pedía que borraramos un simple punto y coma que se nos habría pasado a la hora del desarrollo.

Una vez realizados los cambios,Sonar se actualiza y nos muestra lo siguiente : 

![image](https://github.com/user-attachments/assets/77ac45e1-9e88-4b00-be52-82cdf144abc6)

Mejoras:
1. Duplicación de Código:

* Antes: 5.9% de duplicación en 5.3k líneas.
* Ahora: 10.8% de duplicación en 2.6k líneas.
* Aunque el porcentaje aumentó, se redujo el número total de líneas analizadas, lo que implica una mejor segmentación del código.

2. Fiabilidad:

* Antes: 13 problemas abiertos (calificación D).
* Ahora: 8 problemas abiertos (calificación D).
* Se ha resuelto un total de 5 problemas, mejorando ligeramente este aspecto.
* Aspectos que se mantienen:

3. Seguridad:

* Se mantienen 6 problemas abiertos con una calificación C.

4. Mantenibilidad:

* Los problemas abiertos pasaron de 161 a 151, pero sigue manteniendo una calificación A.

