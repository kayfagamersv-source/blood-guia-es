# Blood — Guía práctica en español

Guía de uso de **[Blood](https://github.com/anomalyco/blood)**, el lenguaje de programación compilado de *anomalyco* («A stupidly fast language for building anything»), escrita en español y pensada para que empieces a escribir, probar y compilar programas reales en pocos minutos.

> **Proyecto de comunidad, no oficial.** Esta guía no pertenece a *anomalyco*. Blood es MIT y su documentación oficial manda: [README](https://github.com/anomalyco/blood#readme) · [web](https://blood-lang.org) · [guía oficial](https://github.com/anomalyco/blood/blob/dev/docs/guide/README.md).
>
> **Versión de referencia:** Blood `0.0.26` (diciembre de 2026). Blood está en **pre-alpha temprana**: no hay compatibilidad hacia atrás antes de 1.0 y algunas partes (cripto/TLS) no están auditadas. No lo uses en producción todavía.

> 🚪 **¿Primera vez aquí?** Sigue la **[Ruta de aprendizaje](RUTA.md)**: te lleva de la instalación a tu primer ejecutable en 5 etapas, con ejercicios y un mapa del repositorio.
>
> 📎 **¿Quieres compartir esta guía como anexo** en tu repo, curso o notas? Usa **[`ANEXO.md`](ANEXO.md)**: referencia rápida y bloque listo para copiar que enlaza de vuelta a este repositorio y al proyecto oficial.
>
> ⭐ **Ruta al proyecto original:** todo lo que aprendas aquí nace de **[anomalyco/blood](https://github.com/anomalyco/blood)**. Pasa por el repositorio oficial, dale una estrella y comparte tus hallazgos en sus issues.

---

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

La guía completa está en [`docs/`](docs/):

| Página | Qué aprendes |
|---|---|
| [Ruta de aprendizaje](RUTA.md) | Itinerario de 5 etapas con tiempos, ejercicios y mapa del repositorio para quienes llegan por primera vez |
| [Anexo](ANEXO.md) | Referencia rápida y bloque listo para enlazar esta guía como anexo desde otros repositorios |
| [01 · Instalación](docs/01-instalacion.md) | Requisitos en Windows, macOS y Linux, herramienta LLVM, PATH, editor y *skill* para agentes |
| [02 · Primer proyecto](docs/02-primer-proyecto.md) | `blood new`, estructura de un paquete, `check`/`test`/`run`/`build`/`lint`, qué hace cada comando |
| [03 · El lenguaje](docs/03-lenguaje.md) | Variables, tipos, funciones, control de flujo, structs, enums, `match`, genéricos, closures, ownership y módulos |
| [04 · Errores y efectos](docs/04-errores-y-efectos.md) | `fails`, `?`, `??`, `try`/`catch`, `Option`/`Result`, `needs`/`provide`, `defer` |
| [05 · Datos y stdlib](docs/05-datos-y-stdlib.md) | `Vec`, `Map`, `Set`, texto, bytes, JSON con `@derive`, archivos, paquetes con `blood pkg` |
| [06 · Testing y concurrencia](docs/06-testing-y-concurrencia.md) | Tests, property testing, `provide` con `MemFs`, `race`/`all`, `verify`, `bench`/`profile` |
| [07 · Recetas](docs/07-recetas.md) | Patrones listos para copiar: CLI, JSON, archivos simulados, concurrencia, compilar y publicar |
| [08 · Trampas y recursos](docs/08-trampas-y-recursos.md) | Errores comunes, diferencias con otros lenguajes, límites actuales y enlaces útiles |

## Ejemplos probados

Todo el código de los capítulos 3 a 7 vive en [`ejemplos/guia/`](ejemplos/guia/), un paquete Blood real que se verifica en cada cambio:

```powershell
cd ejemplos\guia
blood check     # ok: check
blood test      # 18 tests pasan (incluye property tests con 8 casos cada uno)
blood lint      # ok: 0 lint findings
blood run       # recorre todos los módulos e imprime una demo
```

Archivos del paquete de ejemplos:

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
| [`main.blood`](ejemplos/guia/main.blood) | Recorrido que conecta todos los módulos |

Además, [`ejemplos/cli/`](ejemplos/cli/main.blood) es un paquete independiente con una CLI que lee un archivo o `stdin` (receta 1).

Verificado con **Blood 0.0.26**, **LLVM 23.1.7**, **MSVC 14.44** y **Windows SDK 10.0.26100** en Windows 11 x64 (diciembre de 2026).

## ¿Cómo apoyar al creador de Blood?

Si esta guía o el lenguaje te resultan útiles, la mejor forma de apoyar a *anomalyco* es:

1. **Dar una estrella** al repositorio oficial: <https://github.com/anomalyco/blood>.
2. **Compartir la guía** con quien esté aprendiendo lenguajes de sistemas.
3. **Reportar errores** con un caso mínimo en [issues](https://github.com/anomalyco/blood/issues) (el repositorio no acepta *pull requests* externos, pero sí reportes e ideas).
4. **Usar Blood** en proyectos pequeños, contar lo que funciona y lo que no, y citar la documentación oficial.

Esta guía es una contribución independiente para que más gente hispanohablante pueda probar Blood sin barrera de idioma.

## Licencia y créditos

- Guía y ejemplos: **MIT** (ver [`LICENSE`](LICENSE)).
- Blood, su marca y su documentación original pertenecen a sus autores (*anomalyco*); esta guía resume y traduce su documentación pública con fines educativos.
- Fuentes principales: [`README.md`](https://github.com/anomalyco/blood/blob/dev/README.md), [`skills/blood/SKILL.md`](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md), `blood guide <tema>` y los ejemplos del repositorio oficial.
