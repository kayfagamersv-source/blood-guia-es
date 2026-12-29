# Guía Blood en Español

[![Verificar ejemplos](https://github.com/kayfagamersv-source/blood-guia-es/actions/workflows/verificar.yml/badge.svg)](https://github.com/kayfagamersv-source/blood-guia-es/actions/workflows/verificar.yml)
![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-blue)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-green)](LICENSE)
[![Sitio web](https://img.shields.io/badge/sitio%20web-leer%20en%20l%C3%ADnea-b3001b)](https://kayfagamersv-source.github.io/blood-guia-es/)

**La guía comunitaria de [Blood](https://github.com/anomalyco/blood) en español**: un recorrido propio, práctico y verificado para que los hispanohablantes tengan la opción de aprender Blood sin barrera de idioma, desde la instalación hasta un proyecto completo compilado.

📖 **Léela como sitio web:** <https://kayfagamersv-source.github.io/blood-guia-es/> — la misma guía con menú lateral, buscador y botón para copiar el código.

> **Proyecto de comunidad, no oficial.** Esta guía no pertenece a *anomalyco*. Blood es MIT y su documentación oficial manda: [README](https://github.com/anomalyco/blood#readme) · [web](https://blood-lang.org) · [changelog](https://blood-lang.org/changelog) · [guía oficial](https://github.com/anomalyco/blood/blob/dev/docs/guide/README.md).
>
> **Versión de referencia:** Blood `0.0.26` (diciembre de 2026), la última publicada. Blood está en **pre-alpha temprana**: no hay compatibilidad hacia atrás antes de 1.0 y algunas partes (cripto/TLS) no están auditadas. No lo uses en producción todavía.

> 🚪 **¿Primera vez aquí?** Sigue la **[Ruta de aprendizaje](RUTA.md)**: 7 etapas con tiempos, ejercicios y un mapa del repositorio, de la instalación a tu primer proyecto.
>
> 🛠️ **¿Quieres construir algo ya?** Ve al **[Proyecto práctico: CLI de tareas](docs/10-proyecto-tareas.md)**: una aplicación real con JSON, archivos y tests, explicada paso a paso.
>
> 📎 **¿Quieres compartir esta guía como anexo** en tu repo, curso o notas? Usa **[`ANEXO.md`](ANEXO.md)**: referencia rápida y bloque listo para copiar que enlaza de vuelta a este repositorio y al proyecto oficial.
>
> ⭐ **Ruta al proyecto original:** todo lo que aprendas aquí nace de **[anomalyco/blood](https://github.com/anomalyco/blood)**. Pasa por el repositorio oficial, dale una estrella y comparte tus hallazgos en sus issues.

---

## ¿Qué hace propia a esta guía?

- **Escrita desde cero en español**, no es una traducción literal: explica los conceptos con ejemplos propios y señala las trampas que encontramos al probar Blood en Windows.
- **Todo el código está probado:** cada fragmento de los capítulos 3 a 10 vive en paquetes Blood reales que pasan `blood check`, `blood test` y `blood lint` en local y en GitHub Actions.
- **Tiene itinerario y proyecto final:** una ruta de 7 etapas con ejercicios, un proyecto práctico completo (`tareas`) y una referencia rápida enlazable como anexo.
- **Sigue las novedades:** el capítulo 9 resume el changelog oficial y las APIs nuevas de la v0.0.26 (`NonEmptyVec`, `Option.cloned`, `Bytes.with_vec`, `f64`, `blood pkg search`…).
- **Es una opción, no un sustituto:** enlaza siempre a la documentación oficial y te anima a apoyar al creador de Blood.

## ¿Por qué Blood?

- **Rápido e incremental:** `blood check` reutiliza resultados anteriores y `blood test` se salta pruebas cuyo resultado no puede cambiar.
- **Seguridad de memoria sin garbage collector:** control de *ownership* en tiempo de compilación, sin parámetros de vida (*lifetimes*) ni GC.
- **Efectos explícitos y testeables:** las funciones declaran qué servicios usan (`needs { std.sys.Fs }`) y los tests los sustituyen por capas en memoria (`provide { std.sys.MemFs }`).
- **Testing de primera clase:** property-based testing con *shrinking*, *model checking* (`verify`) y concurrencia estructurada (`race`, `all`, `fork`).
- **Baterías incluidas:** HTTP, SQL (con SQLite propio en Blood), JSON/YAML/TOML, compresión, regex, UI nativa y de terminal, todo en el mismo repositorio.
- **Compila a nativo y WebAssembly**, con binarios y módulos pequeños.

## Inicio rápido (5 minutos)

```powershell
# 1) Instala Blood (en Windows, ver docs/01-instalacion.md)
#    En macOS/Linux: curl -fsSL https://blood-lang.org/install.sh | sh

# 2) Crea un proyecto
blood new hello
cd hello

# 3) Revisa, prueba y ejecuta
blood check
blood test
blood run

# 4) Compila un ejecutable nativo
blood build hello.main -o hello.exe
.\hello.exe
```

## Índice de la guía

| Página | Qué aprendes |
|---|---|
| [Ruta de aprendizaje](RUTA.md) | Itinerario de 7 etapas con tiempos, ejercicios y mapa del repositorio para quienes llegan por primera vez |
| [Anexo](ANEXO.md) | Referencia rápida y bloque listo para enlazar esta guía como anexo desde otros repositorios |
| [01 · Instalación](docs/01-instalacion.md) | Requisitos en Windows, macOS y Linux, herramienta LLVM, PATH, editor y *skill* para agentes |
| [02 · Primer proyecto](docs/02-primer-proyecto.md) | `blood new`, estructura de un paquete, `check`/`test`/`run`/`build`/`lint`, qué hace cada comando |
| [03 · El lenguaje](docs/03-lenguaje.md) | Variables, tipos, funciones, control de flujo, structs, enums, `match`, genéricos, closures, ownership y módulos |
| [04 · Errores y efectos](docs/04-errores-y-efectos.md) | `fails`, `?`, `??`, `try`/`catch`, `Option`/`Result`, `needs`/`provide`, `defer` |
| [05 · Datos y stdlib](docs/05-datos-y-stdlib.md) | `Vec`, `Map`, `Set`, texto, bytes, JSON con `@derive`, archivos, paquetes con `blood pkg` |
| [06 · Testing y concurrencia](docs/06-testing-y-concurrencia.md) | Tests, property testing, `provide` con `MemFs`, `race`/`all`, `verify`, `bench`/`profile` |
| [07 · Recetas](docs/07-recetas.md) | Patrones listos para copiar: CLI, JSON, archivos simulados, concurrencia, compilar y publicar |
| [08 · Trampas y recursos](docs/08-trampas-y-recursos.md) | Errores comunes, diferencias con otros lenguajes, límites actuales y enlaces útiles |
| [09 · Novedades y actualizaciones](docs/09-novedades.md) | Cómo leer el changelog oficial, novedades de la v0.0.26 con ejemplos, v0.0.25 y cómo migrar entre versiones |
| [10 · Proyecto práctico: CLI de tareas](docs/10-proyecto-tareas.md) | Construye paso a paso una CLI con JSON, persistencia, tests con `MemFs` y binario final |
| [11 · Glosario y FAQ](docs/11-glosario-y-faq.md) | Términos de Blood explicados y respuestas a las dudas más comunes |

## Ejemplos probados

Todo el código de la guía vive en tres paquetes Blood reales que se verifican en cada cambio:

```powershell
# 1) Paquete de ejemplos de la guía (19 tests)
cd ejemplos\guia
blood check     # ok: check
blood test      # 19 tests pasan (incluye property tests con 8 casos cada uno)
blood lint      # ok: 0 lint findings
blood run       # recorre todos los módulos e imprime una demo

# 2) Proyecto práctico: CLI de tareas (2 tests)
cd ..\tareas
blood check
blood test      # 2 tests pasan
blood lint
blood run -- agregar "comprar pan"

# 3) CLI de archivo o stdin (1 test)
cd ..\cli
blood check
blood test      # 1 test pasa
blood lint
```

### [`ejemplos/guia/`](ejemplos/guia/) — todo el código de los capítulos 3 a 9

| Archivo | Tema |
|---|---|
| [`basicos.blood`](ejemplos/guia/basicos.blood) | Structs, métodos, `let`, `loop`, closures, genéricos, interpolación |
| [`errores.blood`](ejemplos/guia/errores.blood) | `fails`, `fail`, `?`, `??`, `try`/`catch`, `Option`, `Result` |
| [`colecciones.blood`](ejemplos/guia/colecciones.blood) | `Vec`, `Map`, `Set`, `sort_by`, comprehensions |
| [`efectos.blood`](ejemplos/guia/efectos.blood) | `needs`, `provide`, `MemFs`, `Clock.Fixed`, texto y bytes |
| [`datos.blood`](ejemplos/guia/datos.blood) | `@derive(std.Json)`, `encode`/`decode`, `std.json.Cursor` |
| [`propiedades.blood`](ejemplos/guia/propiedades.blood) | Property tests con `(seed: u64, mut random: std.Tape)` |
| [`concurrencia.blood`](ejemplos/guia/concurrencia.blood) | `race` y `all` con `std.tasks.Tasks.Deterministic` |
| [`recetas.blood`](ejemplos/guia/recetas.blood) | Config JSON con valor por defecto y conteo de palabras |
| [`novedades.blood`](ejemplos/guia/novedades.blood) | `NonEmptyVec`, `Option.cloned`, `Bytes.with_vec`, `f64` (v0.0.26) |
| [`main.blood`](ejemplos/guia/main.blood) | Recorrido que conecta todos los módulos |

### [`ejemplos/tareas/`](ejemplos/tareas/) — proyecto final

CLI con `agregar`, `listar` y `hecha`, persistencia en `tareas.json` y tests con `MemFs` + `Stdio.Capture`. Explicado paso a paso en [10 · Proyecto práctico](docs/10-proyecto-tareas.md):

| Archivo | Responsabilidad |
|---|---|
| [`modelo.blood`](ejemplos/tareas/modelo.blood) | `Tarea`, `ListaTareas` y sus métodos |
| [`almacen.blood`](ejemplos/tareas/almacen.blood) | `cargar`/`guardar` JSON con `std.sys.Fs` |
| [`main.blood`](ejemplos/tareas/main.blood) | CLI, `main` con `Host` y 2 tests |

### [`ejemplos/cli/`](ejemplos/cli/main.blood) — receta 1

Paquete independiente con una CLI que lee un archivo o `stdin` (1 test).

Verificado con **Blood 0.0.26**, **LLVM 23.1.7**, **MSVC 14.44** y **Windows SDK 10.0.26100** en Windows 11 x64 (diciembre de 2026). El CI lo verifica en Ubuntu 24.04 con la última versión publicada.

## ¿Cómo apoyar al creador de Blood?

Si esta guía o el lenguaje te resultan útiles, la mejor forma de apoyar a *anomalyco* es:

1. **Dar una estrella** al repositorio oficial: <https://github.com/anomalyco/blood>.
2. **Compartir la guía** con quien esté aprendiendo lenguajes de sistemas.
3. **Reportar errores** con un caso mínimo en [issues](https://github.com/anomalyco/blood/issues) (el repositorio no acepta *pull requests* externos, pero sí reportes e ideas).
4. **Usar Blood** en proyectos pequeños, contar lo que funciona y lo que no, y citar la documentación oficial.

Esta guía es una contribución independiente para que más gente hispanohablante pueda probar Blood sin barrera de idioma.

## Contribuir a esta guía

¿Encontraste un error, una errata o un ejemplo que podría explicarse mejor? Abre un issue o un pull request en este repositorio. Antes de enviar cambios de código, ejecuta `blood check`, `blood test` y `blood lint` en los paquetes que toques. Más detalles en [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Licencia y créditos

- Guía y ejemplos: **MIT** (ver [`LICENSE`](LICENSE)).
- Blood, su marca y su documentación original pertenecen a sus autores (*anomalyco*); esta guía resume y traduce su documentación pública con fines educativos.
- Fuentes principales: [`README.md`](https://github.com/anomalyco/blood/blob/dev/README.md), [`skills/blood/SKILL.md`](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md), [`changelog`](https://blood-lang.org/changelog), `blood guide <tema>` y los ejemplos del repositorio oficial.
