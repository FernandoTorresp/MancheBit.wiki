
Primero, se ha realizado el mvn site:site y, posteriormente se ha observado en la ruta target/site/index.html el código de testing del proyecto. 

Aquí se encuentran los enlaces para ver los resultados del Surefire y JaCoCo respectivamente:
- Surefire versión Testing: https://drive.google.com/file/d/1QGZlCKmJKGV33xacMG7f8kA7K2AQSELL/view
- Surefire versión Original: https://drive.google.com/file/d/1F4XQ1h4_RYmsaI8weh_OdEMzYPD0WCQc/view?usp=sharing

Como puede apreciarse, en la versión con nuestros test se han diseñado 43 test que han sido superados satisfactoriamente (Success rate 100%).
De los totales, 13 se deben a la clase TestDebido, 8 a TestCuenta, 6 a TestCredito, 6 a TestCuentaN, entre otros (ver _imagen 1_).
En la versión original, sin embargo, solo se han realizado 14 test. 


- JaCoCo general versión Testing: https://drive.google.com/file/d/13oR78ST_XH5J6-_uEVjlPxmQrBvt4dqj/view
- JaCoCo capas model versión Testing: https://drive.google.com/file/d/1FAQ04Sd1TQFU8BxTQBzmprrzyWg3Eayx/view
- Jacoco general versión Original: https://drive.google.com/file/d/1mnF_wrZNJBcaLCg62OObCaRX82jjRwul/view?usp=sharing
- JaCoCo capas model versión Original: https://drive.google.com/file/d/19yMi2tvwf_MSF27eRVVQ3kNsD9SU3iux/view?usp=sharing

Además, atendiendo al informe de cobertura Jacoco se observa que hemos alcanzado un nivel de cobertura del 83%, cubriendo un 85% el paquete capas.model. 

⇢ edu.uclm.esi.iso2.banco20193capas.model: https://drive.google.com/file/d/1Ey6buhXKS5M-GWR98e5aAs9k2rhz6z9x/view?usp=sharing


Para la realización del Testing, cada integrante del equipo ha realizado las pruebas sobre una clase diferente, creando una clase específica para ello en una rama propia sin modificar nada externo. Cada integrante ha seguido la estrategia que
ha considerado oportuna:
- TestCliente.java: https://drive.google.com/file/d/1YrnVvTy94SoaUfbzXehKx9P-Ti5DBVf4/view?usp=sharing
- TestCredito.java: https://drive.google.com/file/d/1PuguM24D2uIFChqJIbMqgFmm5_tlCXf7/view?usp=sharing
- TestDebido.java: https://drive.google.com/file/d/1Ag5YR8BmzMOH8OvF3vyVyvRDxTpo29_8/view?usp=sharing
- TestCuentaN.java: https://drive.google.com/file/d/1ZUnDv6mJ1C-0oWhewCP2SgQzEfWLqh1o/view?usp=sharing



***


imagen1: https://drive.google.com/file/d/1pV9zIPAli6cO--Gyxxo4ePGN-Qg1O-3R/view?usp=sharing
