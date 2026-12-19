# TurnoClase

TurnoClase facilita a los profesores organizar la resolución de preguntas durante una clase permitiendo que los
alumnos pidan su turno y sean atendidos de uno en uno.

## Estructura

Cada sub-repositorio es un repositorio Git independiente:

| Directorio  | Descripción                                           | Stack principal                          |
|-------------|-----------------------------------------------------|------------------------------------------|
| `backend/`  | Firebase Cloud Functions (API)                        | Node.js 22, Firestore, Sqids             |
| `web/`      | Sitio web estático (página principal + privacidad)    | Jekyll, Firebase Hosting                 |
| `android/`  | Apps alumno y profesor para Android                   | Kotlin, Jetpack Compose, Material 3      |
| `ios/`      | Apps alumno y profesor para iOS                       | Swift, SwiftUI, MVVM                     |
| `vue/`      | Apps web del alumno y del profesor                    | Vue 3, TypeScript, Vite, Pinia, Bootstrap 5 |
| `shared/`   | Recursos gráficos y diagramas compartidos             | Solo assets, sin código ejecutable       |
| `specs/`    | Store de especificaciones (OpenSpec)                  | OpenSpec, spec-driven                    |
| `private/`  | Credenciales, certificados y material sensible        | ⚠️ Solo lectura                          |

## Fuente de verdad: el store `turnoclase-specs`

Los requisitos funcionales del proyecto viven en el [store standalone `turnoclase-specs`](./specs)
(`openspec show "<capability>" --type spec --store turnoclase-specs`). Cada sub-repositorio mantiene su propio
`AGENTS.md` (stack, comandos, estructura) que referencia los specs de los que depende.

## Infraestructura común

- **Firebase** es la plataforma de backend para todas las apps: Auth, Firestore, App Check, Cloud Functions y Hosting.
- **Proyecto Firebase de producción:** `turnoclase-eu` (región `europe-west1`).
