Welcome to the ISO2-2026-Grupo3B2.02-Testing-P2 wiki!

# Problema 2 · Tipología de Beca (`ISO2-2026-Grupo3B2.02-Testing-P2`)

- **Asignatura:** Ingeniería del Software II (curso 2026/27) — UCLM · Grupo `3B2.02`
- **Paso 1 (Implementación Maven en `develop` bajo principios SOLID):** Realizado por **Pareja 2** (Pedro de la Fuente Pintado y Pablo Sánchez Orozco).

## Decisiones de Diseño

- **D-01 (Encapsulación y validación en constructor):** Se validan los rangos de entrada en el constructor de `Estudiante` lanzando `IllegalArgumentException` ante datos imposibles (notas fuera de `[0, 10]`, rentas, distancias o hermanos negativos, o grado de discapacidad fuera de `[0, 100]`).
- **D-02 (Gestión de ambigüedades):** El enunciado establece que no puede haber ambigüedades en la asignación. Si un perfil cumple simultáneamente los requisitos de dos o más becas, `BecaServiceImpl` lanza `BecaAmbiguaException` (subclase de `IllegalStateException`) indicando el conflicto.
- **D-03 (Arquitectura SOLID):** Se desacopla el contrato (`IBecaService`) de su implementación (`BecaServiceImpl`) y de la salida por consola (`Main`) para facilitar el diseño de pruebas y la automatización posterior con JUnit y JaCoCo.

## Trazabilidad de pasos

- **Paso 1:** Completado en la rama `develop` por **Pareja 2** (07/12/2026).
- **Paso 2:** Completado por **Equipo 3** (Javier, Marcos e Inés): [PDF de casos de prueba](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/blob/main/docs/ISO2-2026-Grupo3B2.02-Testing-P2.pdf) y [tablas CSV](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/tree/main/docs/paso2).
- **Paso 3:** Completado por **Pareja 1** (Jorge y Carlos) en la rama [`hotfix`](https://github.com/PabloSanchezOr/ISO2-2026-Grupo3B2.02-Testing-P2/tree/hotfix) (08/12/2026): 490 tests JUnit en verde, con 97,9 % de instrucciones y 100 % de ramas en JaCoCo. Detalle en el **[Informe de pruebas](Informe-de-pruebas)**.
