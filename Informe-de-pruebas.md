# Informe de pruebas

**Problema 2 · Tipología de beca** · Paso 3: **Pareja 1 (Jorge Prado Novillo y Carlos de la Dueña Marques)**

| Paso | Equipo | Resultado |
| :--- | :--- | :--- |
| 1 · Implementación | Pareja 2: Pedro de la Fuente Pintado y Pablo Sánchez Orozco | Rama `develop`, commit `9dbd429` |
| 2 · Diseño de casos | Equipo 3: Javier Gómez-Lobo Ramírez, Marcos Díaz-Pavón Romero e Inés Ballesteros Ontalba | [ISO2-2026-Grupo3B2.02-Testing-P2.pdf](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/blob/develop/docs/ISO2-2026-Grupo3B2.02-Testing-P2.pdf) y [CSV](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/tree/develop/docs/paso2) (commit `e8b1761`) |
| 3 · Implementación de las pruebas | **Pareja 1** | Rama [`hotfix`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/tree/hotfix), commit [`c9ecca9`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/commit/c9ecca9) (08/12/2026) |

## Resumen

| | Resultado |
| :--- | :--- |
| Tests ejecutados | **490** (0 fallos, 0 errores, 0 omitidos) |
| Cobertura de instrucciones (JaCoCo) | **97,9 %**, 276 de 282 (mínimo exigido: 80 %) |
| Cobertura de ramas (JaCoCo) | **100 %**, 48 de 48 (mínimo exigido: 80 %) |
| Comando | `./mvnw clean verify site` (en Windows, `mvnw.cmd clean verify site`), con JDK 17 o superior |
| Código probado | `develop` (`9dbd429`) más el arreglo de NaN de la [PR #4](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/4) |

El build termina con «All coverage checks have been met»: el `pom.xml` exige el 80 % de instrucciones y de ramas, y falla si no se llega.

## Tests por apartado del PDF

| Apartado | Clase de test | Casos del PDF | Tests | Resultado |
| :--- | :--- | :--- | ---: | :--- |
| 5 · Combinatoria (conjunto de trabajo) | [`CombinatoriaTest`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/blob/hotfix/src/test/java/es/uclm/esi/iso2/becas/CombinatoriaTest.java) | CB-001 … CB-288 | 288 | ✅ |
| 6 · Each use | [`EachUseTest`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/blob/hotfix/src/test/java/es/uclm/esi/iso2/becas/EachUseTest.java) | EU-01 … EU-24 | 24 | ✅ |
| 7 · Pairwise (AETG) | [`PairwiseTest`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/blob/hotfix/src/test/java/es/uclm/esi/iso2/becas/PairwiseTest.java) | PW-001 … PW-133 | 133 | ✅ |
| 8 · Cobertura de decisiones | [`DecisionesTest`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/blob/hotfix/src/test/java/es/uclm/esi/iso2/becas/DecisionesTest.java) | CD-01 … CD-12 | 12 | ✅ |
| 9 · MC/DC | [`McdcTest`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/blob/hotfix/src/test/java/es/uclm/esi/iso2/becas/McdcTest.java) | MC-01 … MC-32 | 32 | ✅ |
| Consola (no sale del PDF) | [`MainTest`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/blob/hotfix/src/test/java/es/uclm/esi/iso2/becas/MainTest.java) | — | 1 | ✅ |
| **Total** | | | **490** | ✅ |

**Cómo están hechos.** Cada clase lee con `@CsvFileSource` el CSV de su apartado, copiado sin cambios de `docs/paso2` a `src/test/resources`. La comprobación es común a todas y está en [`ComprobarBeca`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/blob/hotfix/src/test/java/es/uclm/esi/iso2/becas/ComprobarBeca.java):

- si el resultado esperado es una beca, compara el `TipoBeca` devuelto con `assertEquals`;
- si es una excepción, crea el `Estudiante` dentro de `assertThrows`, porque la validación está en el constructor, y comprueba que se lanza la del PDF: `IllegalArgumentException` o `BecaAmbiguaException`.

Los casos de estudiante nulo (EU-24, CD-01 y MC-01) no están en los CSV. Cada uno es un `@Test` aparte que llama a `determinarBeca(null)` y espera `NullPointerException`.

Cada test se llama como en el PDF, por ejemplo `CB-001: nota=4.99, renta=14999.99, distancia=50, discapacidad=32.99, hermanos=2 -> SIN_BECA`. Así, el informe de Surefire se lee como las tablas del PDF.

### Cómo se ha tratado la combinatoria

La combinatoria completa de los valores del apartado 4 son **98.281 casos** (15 × 13 × 8 × 9 × 7, más el estudiante nulo); solo con los valores válidos siguen siendo 28.512. El PDF no los enumera y casi todos son redundantes, porque un dato no válido hace que el constructor lance la excepción sin mirar los demás.

Por eso implementamos el **conjunto de trabajo del PDF**: los valores a ambos lados de cada límite, 6 × 6 × 2 × 2 × 2 = **288 casos**.

| Variable | Valores |
| :--- | :--- |
| `notaMedia` | 4.99 · 5.0 · 6.5 · 8.4 · 8.45 · 8.5 |
| `rentaFamiliar` | 14999.99 · 15000 · 19999.99 · 20000 · 29999.99 · 30000 |
| `distanciaKm` | 50 · 50.01 |
| `gradoDiscapacidad` | 32.99 · 33 |
| `numeroHermanos` | 2 · 3 |

Reparto de resultados esperados: SIN_BECA 130, INCLUSION 82, BecaAmbiguaException 42, EXCELENCIA 18, RESIDENCIA 10 y FAMILIA_NUMEROSA 6.

Los valores no válidos se prueban de uno en uno en each use (apartado 6). Los 288 casos se ejecutan en menos de medio segundo.

## Cobertura por clase

| Paquete | Clase | Instrucciones | Ramas | Líneas |
| :--- | :--- | ---: | ---: | ---: |
| es.uclm.esi.iso2.becas | BecaAmbiguaException | 76,9 % | — | 75,0 % |
| es.uclm.esi.iso2.becas | Estudiante | 100,0 % | 100,0 % | 100,0 % |
| es.uclm.esi.iso2.becas | TipoBeca | 100,0 % | — | 100,0 % |
| es.uclm.esi.iso2.becas | BecaServiceImpl | 100,0 % | 100,0 % | 100,0 % |
| es.uclm.esi.iso2.becas | Main | 87,5 % | — | 80,0 % |
| **Total** | | **97,9 %** | **100,0 %** | **96,5 %** |

Solo quedan **6 instrucciones sin cubrir**, y ninguna es lógica de negocio:

- `BecaAmbiguaException.getBecasEnConflicto()` (3 instrucciones): el PDF espera la excepción, pero ningún caso pide la lista de becas en conflicto.
- El constructor implícito de `Main` (3 instrucciones): `Main` solo tiene el método estático `main` y nunca se instancia.

`Estudiante` y `BecaServiceImpl` están al 100 % de instrucciones y de ramas. No hemos añadido tests fuera del PDF solo para llegar al 100 %.

## Capturas

**Surefire** (`target/site/surefire-report.html`): 490 tests, 100 % de éxito, con el identificador de cada caso.

![Informe de Surefire del Paso 3: 490 tests en verde](imagenes/informe-surefire.png)

**JaCoCo** (`target/site/jacoco/`): cobertura por clase.

![Informe de JaCoCo del Paso 3: 97 % de instrucciones y 100 % de ramas](imagenes/informe-jacoco.png)

## Informes completos

- Surefire: [`target/site/surefire-report.html`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/blob/hotfix/target/site/surefire-report.html), y los XML por clase en [`target/surefire-reports/`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/tree/hotfix/target/surefire-reports)
- JaCoCo: [`target/site/jacoco/`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/tree/hotfix/target/site/jacoco), con `index.html`, `jacoco.csv` y `jacoco.xml`
- Sitio de Maven: [`target/site/index.html`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/blob/hotfix/target/site/index.html)

Están versionados en la rama `hotfix` (commit `a7accdc`). GitHub muestra el código HTML de los informes. Para verlos como página, descargad la carpeta o ejecutad `./mvnw clean verify site` en local.

## Fallos encontrados

| Caso | Entrada (nota, renta, distancia, discapacidad, hermanos) | Esperado (PDF) | Obtenido en `9dbd429` | Issue | Corrección |
| :--- | :--- | :--- | :--- | :--- | :--- |
| EU-15 | **NaN**, 45000, 20, 0, 0 | `IllegalArgumentException` | No lanza nada y devuelve `SIN_BECA` | [#2](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/issues/2) | [PR #4](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/4) |
| EU-17 | 7.0, **NaN**, 20, 0, 0 | `IllegalArgumentException` | No lanza nada y devuelve `SIN_BECA` | [#2](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/issues/2) | [PR #4](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/4) |
| EU-19 | 7.0, 45000, **NaN**, 0, 0 | `IllegalArgumentException` | No lanza nada y devuelve `SIN_BECA` | [#2](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/issues/2) | [PR #4](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/4) |
| EU-22 | 7.0, 45000, 20, **NaN**, 0 | `IllegalArgumentException` | No lanza nada y devuelve `SIN_BECA` | [#2](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/issues/2) | [PR #4](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/4) |

**Causa:** cualquier comparación con `NaN` es falsa, así que `nota < 0.0 || nota > 10.0` no detecta el dato y se crea el `Estudiante`.

**Quién lo encontró:** el Equipo 3, en el Paso 2, por conjetura de errores. Marcos abrió la [issue #2](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/issues/2) y la [PR #4](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/pull/4), que añade `Double.isNaN(...)` a las cuatro comprobaciones del constructor. Carlos la fusionó en `hotfix` el 08/12 (commit `700d1f3`).

**Comprobación en el Paso 3:**
- Con el código de `develop` sin el arreglo, fallan exactamente esos 4 tests de 490: `Expected java.lang.IllegalArgumentException to be thrown, but nothing was thrown`.
- Con `hotfix` pasan los 490.

No hemos encontrado más fallos: el resto de casos del PDF pasan con el código de la Pareja 2.

## Decisiones y suposiciones

- **El resultado esperado sale del PDF, no del código.** Los CSV se usan tal cual los dejó el Equipo 3 en el commit `e8b1761`: no se ha reescrito ni cambiado ninguna fila. No ha hecho falta aclarar ningún caso con ellos.
- **Las excepciones se comprueban por la clase que da el PDF.** `BecaAmbiguaException` hereda de `IllegalStateException`, y el test exige `BecaAmbiguaException`: no basta con una `IllegalStateException` cualquiera.
- **`MainTest` no sale del PDF.** Comprueba que la consola escribe «Resultado: …» con el estudiante de ejemplo de `Main`, para que JaCoCo no marque la clase de consola en rojo.
- **Configuración de Surefire.** Usa `usePhrasedTestCaseMethodName` para que el informe muestre el nombre de cada caso (`CB-001`, `EU-01`…) en lugar de `casoDelPdf(…)[n]`.
- **Observación fuera del PDF.** El constructor sigue aceptando valores infinitos en la renta y en la distancia, que no tienen límite superior: por ejemplo, `distanciaKm = Double.POSITIVE_INFINITY`. El PDF no da un resultado esperado para ese dato, así que no lo hemos convertido en test. Lo dejamos anotado por si la Pareja 2 quiere tratarlo como el NaN.

## Uso de IA

**Herramienta:** Claude Code, con el modelo Claude Opus 5.5 de Anthropic, usado desde el ordenador de Jorge. Es un modelo en la nube, no uno local, así que no hay cuantización que indicar.

**Para qué se usó:**
- Preparar el `pom.xml` (Surefire, JaCoCo con el mínimo del 80 % y `mvn site`), el Maven Wrapper y la clase común `ComprobarBeca`.
- Generar las clases de test de cada apartado a partir de una plantilla y copiar los CSV del Equipo 3.
- Ejecutar `mvnw clean verify site` y comprobar que los casos de NaN fallan sin el arreglo.
- Sacar la tabla de cobertura y las capturas, y redactar el borrador de esta página.

**Qué no hizo la IA:** decidir ningún resultado esperado. Todos son los del PDF del Equipo 3.

**Qué hizo la Pareja 1:** Jorge decidió cómo pasar los casos a JUnit: leer los CSV del Equipo 3 sin cambiarlos, una clase por apartado y los casos nulos aparte. También revisó los resultados del build antes de subirlos. Carlos fusionó en `hotfix` el arreglo del fallo de NaN.
