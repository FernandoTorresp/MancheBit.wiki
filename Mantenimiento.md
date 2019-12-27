En este apartado se ha llevado a cabo la fase de mantenimiento del proyecto utilizado en la fase de Testing (repositorio del banco). Para ello, se han añadido varios informes sobre mantenimiento a través de plugins en el archivo pom.xml, que son: PMD, Checkstyle, Javadoc, Findbugs, JXR.

Los resultados de los informes iniciales son:

* PMD: https://drive.google.com/open?id=1E1wKoHIfZ7elojWvWTdlsOnwMgqRbXJh

* Findbugs: https://drive.google.com/open?id=1dFt1k3lgG84u_XLqR-1szvNhAXOJ3kaC

* CheckStyle: https://drive.google.com/open?id=19aHwHVoyQgkjGYpTMgqIQlACz_wKJ08D

     - Tipos de errores CheckStyle: https://drive.google.com/open?id=1-N9xJuien0XYIo-wXz2jLTRxRytxXWpD

El resto de informes no han obtenido errores.

El plan de mantenimiento que se ha seguido es:

- El tipo de mantenimiento es correctivo.

- Los errores que se deben corregir son los obtenidos en los informes, sin embargo solo se han corregido los considerados oportunos.

- El mantenimiento se realizará en una rama nueva que surja de Testing. Aquí se realizarán los cambios generales (archivo pom.xml) para el mantenimiento. Los cambios correctivos se realizarán en ramas propias de los integrantes del grupo.

- Los cambios a realizar no deben alterar el buen funcionamiento del programa.

- Se priorizarán errores que afecten al buen funcionamiento del programa antes que errores de estilo de código y otros similares.

Teniendo en cuenta este plan, se realizó una división del trabajo de mantenimiento por clases entre los integrantes, para no producir conflictos. Sin embargo, debido a la gran cantidad de fallos a corregir, se ha optado por utilizar herramientas automáticas que se debían aplicar a nivel de proyecto, por lo que finalmente el mantenimiento se ha realizado en una sola rama ("MantenimientoJavier") en la que han colaborado todos por igual (a través de reuniones).

Como todos los errores presentados por los informes se basan en el estilo de código y no afectan a las funcionalidades del programa, se ha determinado que todos tendrán la misma prioridad.

Entre las herramientas automáticas utilizadas para los errores del informe Checkstyle están:

- Descarga y utilización de un formateador de código que sigue las normas de CheckStyle: https://drive.google.com/open?id=10EVxyyP0tqj6tSByyO3NV3Tj9PX3eID-

- Configuración "Save Actions" del Editor de Java de Eclipse (Windows->Preferences->Java->Editor->Save Actions).

- Uso del plugin JAutoDoc para autodocumentar el proyecto entero: http://jautodoc.sourceforge.net/update/

Una vez realizado el mantenimiento, los resultado del informe final son:

* PMD: https://drive.google.com/open?id=1OsTef2OfI6-Toxko-5MuQNeWIpM9atJa

* Findbugs: https://drive.google.com/open?id=1PkEKpZF9pQaw3W01AWNIz6zTX6SZvjQs

* CheckStyle: https://drive.google.com/open?id=1Tvxz-cYHKxRrTgeJi-AApNAxQk1Y3aEt

     - Tipos de errores CheckStyle: https://drive.google.com/open?id=1nDHBd9euWfE2H7U_sgo-9nJXqgDBwejD