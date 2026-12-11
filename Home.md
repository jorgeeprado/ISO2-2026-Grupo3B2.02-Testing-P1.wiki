# ISO2-2026-Grupo3B2.02-Testing-P1 · Coste de un aparcamiento

Wiki del Problema 1 de la **Parte Testing** del grupo **3B2.02** (Ingeniería del Software II, UCLM, curso 2026/27). Está enlazada desde la wiki [Parte Testing](https://github.com/jorgeeprado/2026-ISO2-3B2.02/wiki/Parte-Testing) del [repositorio principal](https://github.com/jorgeeprado/2026-ISO2-3B2.02).

## Quién hace cada paso

| Paso | Qué es | Equipo | Resultado |
| :--- | :--- | :--- | :--- |
| **1** | Implementar el programa (Maven, SOLID) | **Pareja 1:** Jorge Prado Novillo (@jorgeeprado) y Carlos de la Dueña Marques (@carldm011) | Código en la rama [`develop`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/tree/develop) · ✅ 05/12/2026 |
| **2** | Diseñar los casos de prueba (ET.02.01) | **Pareja 2:** Pedro de la Fuente Pintado (@pedrodlafuente) y Pablo Sánchez Orozco (@PabloSanchezOr) | [`ISO2-2026-Grupo3B2.02-Testing-P1.pdf`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/develop/docs/ISO2-2026-Grupo3B2.02-Testing-P1.pdf) · ✅ 10/12/2026 |
| **3** | Implementar los casos en JUnit, con Surefire y JaCoCo ≥ 80 % | **Equipo 3:** Javier Gómez-Lobo Ramírez (@javiglr), Marcos Díaz-Pavón Romero (@marcoss66) e Inés Ballesteros Ontalba (@Neesii) | Rama [`hotfix`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/tree/hotfix) y [Informe de pruebas](Informe-de-pruebas) · ✅ 11/12/2026: 538 tests, 100 % de instrucciones y de ramas |

## Documentos

- **Enunciado:** [`docs/enunciado/T2_ESP_2026-27v1.1.pdf`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/main/docs/enunciado/T2_ESP_2026-27v1.1.pdf), apartado ET.02.02.
- **Decisiones de diseño y cómo ejecutarlo:** [README de `develop`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/develop/README.md).
- **Diseño de casos de prueba (Paso 2):** [`ISO2-2026-Grupo3B2.02-Testing-P1.pdf`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/blob/develop/docs/ISO2-2026-Grupo3B2.02-Testing-P1.pdf), en `docs/` de la rama `develop`. Lo han hecho Pedro de la Fuente Pintado (@pedrodlafuente) y Pablo Sánchez Orozco (@PabloSanchezOr), de la Pareja 2. Responde a los 10 apartados de ET.02.01 y cada caso lleva un identificador (CB, EU, PW, DC, MC, CV y UI) y su resultado esperado, para que el Equipo 3 lo pase a JUnit.
- **Informe de pruebas (Paso 3):** [Informe de pruebas](Informe-de-pruebas). Lo ha hecho el Equipo 3: 538 tests en la rama [`hotfix`](https://github.com/jorgeeprado/ISO2-2026-Grupo3B2.02-Testing-P1/tree/hotfix), con Surefire y JaCoCo.
