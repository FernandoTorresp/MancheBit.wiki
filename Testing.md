
Primero, se ha realizado el mvn site:site y, posteriormente se ha observado en la ruta target/site/index.html el código de testing del proyecto. 

Aquí se encuentran los enlaces para ver los resultados del Surefire y JaCoCo respectivamente:
- Surefire versión Testing: https://drive.google.com/file/d/1QGZlCKmJKGV33xacMG7f8kA7K2AQSELL/view
- Surefire versión Original: https://drive.google.com/file/d/1F4XQ1h4_RYmsaI8weh_OdEMzYPD0WCQc/view?usp=sharing

Como puede apreciarse, en la versión con nuestros test se han diseñado 43 test que han sido superados satisfactoriamente (Success rate 100%).
De los totales, 13 se deben a la clase TestDebido, 8 a TestCuenta, 6 a TestCredito, 6 a TestCuentaN, entre otros (ver _[imagen 1]_).
En la versión original, sin embargo, solo hay realizado 14 test. 


- JaCoCo general versión Testing: https://drive.google.com/file/d/13oR78ST_XH5J6-_uEVjlPxmQrBvt4dqj/view
- JaCoCo capas model versión Testing: https://drive.google.com/file/d/1FAQ04Sd1TQFU8BxTQBzmprrzyWg3Eayx/view
- Jacoco general versión Original: https://drive.google.com/file/d/1mnF_wrZNJBcaLCg62OObCaRX82jjRwul/view?usp=sharing
- JaCoCo capas model versión Original: https://drive.google.com/file/d/19yMi2tvwf_MSF27eRVVQ3kNsD9SU3iux/view?usp=sharing

Además, atendiendo al informe de cobertura Jacoco se observa que hemos alcanzado un nivel de cobertura del 83%, cubriendo un 85% el paquete capas.model. 

Para la realización del Testing, cada integrante del equipo ha realizado las pruebas sobre una clase diferente, creando una clase específica para ello en una rama propia sin modificar nada externo. Cada integrante ha seguido la estrategia que
ha considerado oportuna:
- TestCliente.java: https://drive.google.com/file/d/1YrnVvTy94SoaUfbzXehKx9P-Ti5DBVf4/view?usp=sharing
- TestCredito.java: https://drive.google.com/file/d/1PuguM24D2uIFChqJIbMqgFmm5_tlCXf7/view?usp=sharing
- TestDebido.java: https://drive.google.com/file/d/1Ag5YR8BmzMOH8OvF3vyVyvRDxTpo29_8/view?usp=sharing
- TestCuentaN.java: https://drive.google.com/file/d/1ZUnDv6mJ1C-0oWhewCP2SgQzEfWLqh1o/view?usp=sharing

A continuación se procederá a especificar los test que fallaron en el proyecto Original y la solución propuesta en la versión Testing de forma detallada:

⇢**TarjetaDebito.java:**
- TarjetaBloqueadaException: Solucionado con el método testBloqueoDeTarjeta()
- TokenInvalidoException: Solucionado con el método testTokenInvalido()
- SaldoInsuficienteException: Solucionado con los métodos testCompraConTDSaldoInsuficiente(),
  testSacarDineroConTDSaldoInsuficiente(), testRetiradaDebitoSinSaldo()
- ImporteInvalidoException: Solucionado con los métodos  testCompraConTDImporteIncorrecto(), 
  testSacarDineroConTDImporteIncorrecto() y testRetiradaDebitoSaldoIncorrecto()
- PinInvalidoException: Solucionado con los métodos testCompraConTDPinIncorrecto(), testSacarDineroConTDPinIncorrecto(), 
  testBloqueoDeTarjeta(), testCambiarPinInvalido() y testRetiradaDebitoPinInvalido()

⇢**TarjetaCredito.java:**
- ImporteInvalidoException: Solucionado con el método testFalloImporte()
- PinInvalidoException: Solucionado con el método PinInvalido()
- SaldoInsuficienteException: Solucionado con el método testCreditomenorImporte()
- TarjetaBloqueadaException: Solucionado con el método testBloqueoDeTarjeta()
- TokenInvalidoException: Solucionado con el método TestTokenInvalido()

⇢**Cuenta.java:**
- ClienteNoAutorizadoException: Solucionado con los métodos testClienteNoAutorizado(), testClienteNoAutorizado2(), testClienteNoAutorizado3() y testClienteNoAutorizado4()
- ClienteNoEncontradoException: Solucionado con el método testClienteInexistente(), testClienteInexistente2()

⇢**Cliente.java:**
- Comprobación de los getters y setters: Realizada por los métodos testSetClientePairWise1(), estSetClientePairWise2(), estSetClientePairWise3() y getNombreApellidos()
		

***

[imagen1]: https://drive.google.com/file/d/1pV9zIPAli6cO--Gyxxo4ePGN-Qg1O-3R/view?usp=sharing

***