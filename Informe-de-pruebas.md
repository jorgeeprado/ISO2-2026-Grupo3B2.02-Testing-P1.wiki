# Informe de pruebas

**Problema 1 · Coste de un aparcamiento** · Paso 3: **Equipo 3 (Javier Gómez-Lobo Ramírez, Marcos Díaz-Pavón Romero e Inés Ballesteros Ontalba)**

| Paso | Equipo | Resultado |
| :--- | :--- | :--- |
| 1 · Implementación | Pareja 1: Jorge Prado Novillo y Carlos de la Dueña Marques | Rama `develop`, commit `a2fa129` |
| 2 · Diseño de casos | Pareja 2: Pedro de la Fuente Pintado y Pablo Sánchez Orozco | [ISO2-2026-Grupo3B2.02-Testing-P1.pdf](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/develop/docs/ISO2-2026-Grupo3B2.02-Testing-P1.pdf) (commit `2cd6147`) |
| 3 · Implementación de las pruebas | **Equipo 3** | Rama [`hotfix`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/tree/hotfix), commit [`0269d8f`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/commit/0269d8f) (11/12/2026) |

## Resumen

| | Resultado |
| :--- | :--- |
| Tests ejecutados | **538** (0 fallos, 0 errores, 0 omitidos) |
| Cobertura de instrucciones (JaCoCo) | **100 %**, 422 de 422 (mínimo exigido: 80 %) |
| Cobertura de ramas (JaCoCo) | **100 %**, 28 de 28 (mínimo exigido: 80 %) |
| Comando | `./mvnw -B clean verify site` (en Windows, `mvnw.cmd -B clean verify site`), con JDK 17 o superior |
| Código probado | `develop` (`2cd6147`) más el arreglo de la [issue #2](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/issues/2) |

El build termina con «All coverage checks have been met»: el `pom.xml` exige el 80 % de instrucciones y de ramas, y falla si no se llega.

## Tests por apartado del PDF

| Apartado | Clase de test | Casos del PDF | Tests | Resultado |
| :--- | :--- | :--- | ---: | :--- |
| 5 · Combinatoria | [`CombinatoriaTest`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/hotfix/src/test/java/es/uclm/esi/iso2/aparcamiento/dominio/CombinatoriaTest.java) | CB-001 … CB-437 | 437 | ✅ |
| 6 · Each use | [`EachUseTest`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/hotfix/src/test/java/es/uclm/esi/iso2/aparcamiento/dominio/EachUseTest.java) | EU-01 … EU-14 | 14 | ✅ |
| 7 · Pairwise | [`PairwiseTest`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/hotfix/src/test/java/es/uclm/esi/iso2/aparcamiento/dominio/PairwiseTest.java) | PW-01 … PW-41 | 41 | ✅ |
| 8 · Cobertura de decisiones | [`DecisionesTest`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/hotfix/src/test/java/es/uclm/esi/iso2/aparcamiento/dominio/DecisionesTest.java) | DC-01 … DC-10 | 10 | ✅ |
| 9 · MC/DC | [`McdcTest`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/hotfix/src/test/java/es/uclm/esi/iso2/aparcamiento/dominio/McdcTest.java) | MC-01 … MC-04 | 4 | ✅ |
| Anexo A.1 · Conversor de fecha | [`ConversorFechaHoraTest`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/hotfix/src/test/java/es/uclm/esi/iso2/aparcamiento/ui/ConversorFechaHoraTest.java) | CV-01 … CV-16 | 16 | ✅ |
| Anexo A.2 · Diálogo por consola | [`AplicacionAparcamientoTest`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/hotfix/src/test/java/es/uclm/esi/iso2/aparcamiento/ui/AplicacionAparcamientoTest.java) | UI-01 … UI-08 | 9 | ✅ |
| Anexo A.3 · Conjetura de errores | [`ExtraTest`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/hotfix/src/test/java/es/uclm/esi/iso2/aparcamiento/dominio/ExtraTest.java) | X-01 … X-03 | 3 | ✅ |
| Anexo A.3 · Calculadora | [`CalculadoraAparcamientoTest`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/hotfix/src/test/java/es/uclm/esi/iso2/aparcamiento/dominio/CalculadoraAparcamientoTest.java) | X-04 | 3 | ✅ |
| Arranque (no sale del PDF) | [`MainTest`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/hotfix/src/test/java/es/uclm/esi/iso2/aparcamiento/MainTest.java) | — | 1 | ✅ |
| **Total** | | | **538** | ✅ |

**Cómo están hechos.** Las clases de los apartados 5 a 9 y del conversor leen sus casos con `@CsvFileSource` de `src/test/resources`, con las columnas `caso,entrada,salida,esperado,ticket`. La comprobación común está en [`CasosCoste`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/hotfix/src/test/java/es/uclm/esi/iso2/aparcamiento/dominio/CasosCoste.java):

- si el esperado es un importe, se compara con `compareTo` (porque `equals` distingue 20,0 de 20,00) y se comprueba que lleva dos decimales;
- si es una excepción, se usa `assertThrows` con la clase que da el PDF y, en `FechaNulaException`, se comprueba también con `getTicket()` qué ticket falta.

Cada test se llama como en el PDF (`CB-001`, `EU-01`…), así que el informe de Surefire se lee como sus tablas. Los diálogos de consola (UI) usan una entrada preparada con `Charset.defaultCharset()`, como avisa el apartado 10.3 del PDF, para que la «í» de UI-08 funcione en Windows.

### De dónde salen los casos

- **EU, PW, DC y MC:** se copiaron de las tablas del PDF sin cambiar ninguna fila.
- **CB:** el PDF solo muestra 9 de los 437 casos. Los 432 válidos se generan recorriendo las variables A, N, M y S en el orden del documento, y se añaden los 5 inválidos (CB-433 a CB-437). Los 9 ejemplos que da el PDF coinciden con los generados.
- **Comprobación de los importes:** el script [`generar_casos.py`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/hotfix/docs/paso3/generar_casos.py) calcula el importe de los 506 casos con un modelo hecho a partir del enunciado y de las decisiones D1 a D3, sin usar el código Java. Coincide con todos los importes del PDF.

## Cobertura por clase

| Paquete | Clase | Instrucciones | Ramas |
| :--- | :--- | ---: | ---: |
| aparcamiento | Main | 100 % | — |
| aparcamiento.dominio | CalculadoraAparcamiento | 100 % | — |
| aparcamiento.dominio | Estancia | 100 % | 100 % |
| aparcamiento.dominio | TarifaEstandar | 100 % | 100 % |
| aparcamiento.dominio | FechaNulaException, SalidaAnteriorAEntradaException y EstanciaInvalidaException | 100 % | — |
| aparcamiento.ui | AplicacionAparcamiento | 100 % | 100 % |
| aparcamiento.ui | Consola | 100 % | 100 % |
| aparcamiento.ui | ConversorFechaHora | 100 % | 100 % |
| aparcamiento.ui | EntradaFinalizadaException y FormatoFechaInvalidoException | 100 % | — |
| **Total** | | **100 %** | **100 %** |

Los métodos críticos de la lógica de negocio (`Estancia` y `TarifaEstandar`) están al 100 % de instrucciones y de ramas.

**Los tests detectan errores.** Para comprobarlo se rompió el código a propósito de cuatro maneras, y cada una hizo fallar tests: 31 minutos gratis en lugar de 30 (79 fallos), tolerar una salida 1 s anterior (7 tests), no cobrar el minuto empezado (173 fallos) y descontar los 30 minutos gratis también en los días siguientes (240 fallos). Después se restauró el código.

## Capturas

**Surefire** (`target/site/surefire-report.html`): 538 tests, 100 % de éxito, con el identificador de cada caso.

![Informe de Surefire del Paso 3: 538 tests en verde](imagenes/informe-surefire.png)

**JaCoCo** (`target/site/jacoco/`): cobertura por paquete.

![Informe de JaCoCo del Paso 3: 100 % de instrucciones y de ramas](imagenes/informe-jacoco.png)

## Informes completos

- Surefire: [`target/site/surefire-report.html`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/hotfix/target/site/surefire-report.html), y los XML por clase en [`target/surefire-reports/`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/tree/hotfix/target/surefire-reports)
- JaCoCo: [`target/site/jacoco/`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/tree/hotfix/target/site/jacoco), con `index.html`, `jacoco.csv` y `jacoco.xml`
- Sitio de Maven: [`target/site/index.html`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/hotfix/target/site/index.html)

Están versionados en la rama `hotfix`. GitHub muestra el código HTML de los informes. Para verlos como página, descargad la carpeta o ejecutad `./mvnw clean verify site` en local.

## Fallos encontrados

| Caso | Entrada | Esperado (PDF) | Obtenido en `develop` (`2cd6147`) | Issue | Corrección |
| :--- | :--- | :--- | :--- | :--- | :--- |
| X-01 | `LocalDateTime.MIN` y `LocalDateTime.MAX` | Termina en un tiempo razonable | No termina: el test se corta a los 10 s | [#2](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/issues/2) | Commit [`7cbe12f`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/commit/7cbe12f) en `hotfix` |

**Causa:** `TarifaEstandar.calcularCoste` sumaba el precio día a día con un bucle. Entre las fechas más lejanas que admite `LocalDateTime` son unos 7 × 10^11 vueltas.

**Quién lo encontró:** la Pareja 2, en el Paso 2 (apartado 10.3 y caso X-01 del PDF). El Equipo 3 abrió la [issue #2](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/issues/2) en el Paso 3 al confirmar que el test fallaba.

**Corrección:** un día completo siempre llega al tope de 20 € (con o sin minutos gratis), así que el bucle se sustituye por `TOPE_DIARIO × díasCompletos`. Es un cambio de 2 líneas en `TarifaEstandar`. No cambia ningún otro resultado: los 535 casos restantes pasan igual antes y después.

No hemos encontrado más fallos: el resto de casos del PDF pasan con el código de la Pareja 1.

## Decisiones y suposiciones

- **El resultado esperado sale del PDF, no del código.** No ha hecho falta aclarar ningún caso con la Pareja 2.
- **Las excepciones se comprueban por la clase que da el PDF**, y en `FechaNulaException` también el ticket que falta.
- **Los importes se comparan con `compareTo`**, como pide el PDF, y además se exige que lleven dos decimales.
- **X-01 usa `assertTimeoutPreemptively` con 10 s**, y comprueba además el importe con una fórmula directa (20 € por día completo más el precio del resto).
- **Tests que no salen del PDF:** `MainTest` (`Main` solo conecta las piezas, pero JaCoCo cuenta la clase), una prueba de la calculadora con una tarifa simulada, que sugiere el apartado 10.3 del PDF, y la comprobación de la descripción de la tarifa. Sin ellos la cobertura sería menor, pero seguiría por encima del 80 %.
- **Configuración de Surefire:** usa `usePhrasedTestCaseMethodName` para que el informe muestre el nombre de cada caso en lugar de `calcularCoste(...)[n]`.
- **`target/` está versionado solo en `hotfix`**, como pide el enunciado. En `main` y `develop` sigue ignorado.

## Uso de IA

Se usó una herramienta de IA como apoyo para preparar este Paso 3. Los resultados esperados no los decide la IA: son los del PDF de la Pareja 2 y se comprueban con un modelo aparte.

**Para qué se usó:**
- Preparar el `pom.xml` (Surefire, JaCoCo con el mínimo del 80 % y `mvn site`) y las clases de test a partir del PDF.
- Extraer los casos de las tablas del PDF a CSV y generar la combinatoria con un script.
- Ejecutar `mvnw clean verify site`, romper el código a propósito para comprobar que los tests lo detectan, y sacar las capturas.
- Redactar el borrador de esta página.

**Qué hizo el Equipo 3:** revisar el resultado, decidir cómo pasar los casos a JUnit, abrir la issue del fallo y responder del contenido.
