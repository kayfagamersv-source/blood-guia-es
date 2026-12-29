# Ruta de aprendizaje

¿Llegaste aquí buscando Blood en español? Esta es la ruta recomendada, de cero a un proyecto propio compilado. Cada etapa enlaza el capítulo de la guía y el ejemplo que puedes ejecutar para comprobar que todo funciona.

📖 También puedes leer la ruta como sitio web: <https://kayfagamersv-source.github.io/blood-guia-es/#/RUTA>.

> Tiempo total estimado: **3 a 4 horas**. Puedes hacer las etapas en orden o saltar a la que necesites. Si ya programas, ve directo a la [Etapa 2](#etapa-2--el-lenguaje-sintaxis-errores-y-efectos-1-h).

## Etapa 0 · Instala Blood (15 min)

1. Sigue [01 · Instalación](docs/01-instalacion.md).
2. Comprueba que funciona:

```powershell
blood --version     # debe mostrar 0.0.26 o superior
clang --version     # necesario para compilar nativo
```

3. Lee `blood guide overview` y `blood guide std` para ver la documentación integrada.

**Listo cuando:** `blood new prueba && cd prueba && blood test` pasa en verde.

## Etapa 1 · Tu primer proyecto (20 min)

1. Lee [02 · Primer proyecto](docs/02-primer-proyecto.md).
2. Crea `hello`, ejecuta `blood check`, `blood test`, `blood run` y `blood build hello.main -o hello.exe`.
3. Prueba el paquete de ejemplos completo:

```powershell
cd ejemplos\guia
blood check
blood test          # 19 tests
blood run
```

**Listo cuando:** entiendes la diferencia entre `check`, `test`, `run`, `build` y `lint`, y sabes qué es un `namespace`.

## Etapa 2 · El lenguaje: sintaxis, errores y efectos (1 h)

1. Lee [03 · El lenguaje](docs/03-lenguaje.md) con [`ejemplos/guia/basicos.blood`](ejemplos/guia/basicos.blood) y [`colecciones.blood`](ejemplos/guia/colecciones.blood) abiertos.
2. Lee [04 · Errores y efectos](docs/04-errores-y-efectos.md) con [`errores.blood`](ejemplos/guia/errores.blood) y [`efectos.blood`](ejemplos/guia/efectos.blood).
3. Edita `ejemplos/guia/basicos.blood` (por ejemplo, añade una función `potencia(base, exp)`) y ejecuta `blood test` para ver el ciclo editar → probar.

**Listo cuando:** sabes cuándo usar `?`, `??`, `try`/`catch`, `needs { ... }` y `provide { ... }`, y por qué `let` no necesita `mut`.

## Etapa 3 · Datos, testing y concurrencia (1 h)

1. Lee [05 · Datos y stdlib](docs/05-datos-y-stdlib.md) con [`datos.blood`](ejemplos/guia/datos.blood) y [`recetas.blood`](ejemplos/guia/recetas.blood).
2. Lee [06 · Testing y concurrencia](docs/06-testing-y-concurrencia.md) con [`propiedades.blood`](ejemplos/guia/propiedades.blood) y [`concurrencia.blood`](ejemplos/guia/concurrencia.blood).
3. Rompe a propósito la propiedad de `propiedades.blood` (cambia `(filas + 24) / 25` por `filas / 25`) y ejecuta `blood test` para ver cómo encoge el fallo y propone `--replay`. Luego deshaz el cambio.

**Listo cuando:** sabes escribir un test con `provide { std.sys.MemFs }`, un property test con `(seed: u64, mut random: std.Tape)` y un `race`.

## Etapa 4 · Recetas y compilación (30 min)

1. Lee [07 · Recetas](docs/07-recetas.md).
2. Ejecuta el ejemplo CLI:

```powershell
cd ejemplos\cli
blood run -- package.blood
blood build cli_ejemplo.main -o cli.exe
.\cli.exe package.blood
```

3. Compila el paquete de la guía en modo release:

```powershell
cd ejemplos\guia
blood build guia.main -o guia.exe --release
```

**Listo cuando:** tienes un `.exe` propio funcionando y sabes añadir una dependencia con `blood pkg add --dry-run`.

## Etapa 5 · Proyecto final: CLI de tareas + novedades (1 h)

1. Sigue [10 · Proyecto práctico: CLI de tareas](docs/10-proyecto-tareas.md) y construye (o copia) [`ejemplos/tareas/`](ejemplos/tareas/).
2. Ejecútala de verdad:

```powershell
cd ejemplos\tareas
blood test
blood run -- agregar "comprar pan"
blood run -- agregar "regar plantas"
blood run -- listar
blood run -- hecha 1
blood run -- listar
blood build tareas.main -o tareas.exe
.\tareas.exe listar
```

3. Lee [09 · Novedades y actualizaciones](docs/09-novedades.md) y prueba el módulo [`novedades.blood`](ejemplos/guia/novedades.blood): `NonEmptyVec`, `Option.cloned`, `Bytes.with_vec`, `f64` y `blood pkg search`.
4. Amplía la CLI con uno de los ejercicios del capítulo 10 (`deshacer`, `borrar`, `--json`…) y añade su test.

**Listo cuando:** la CLI de tareas funciona, sus 2 tests pasan y sabes cómo leer el changelog y actualizar un proyecto.

## Etapa 6 · Trampas, glosario y vuelta al repositorio oficial (20 min)

1. Lee [08 · Trampas y recursos](docs/08-trampas-y-recursos.md).
2. Consulta el [11 · Glosario y preguntas frecuentes](docs/11-glosario-y-faq.md) cuando tengas dudas de terminología.
3. Guarda la referencia rápida de [`ANEXO.md`](ANEXO.md).
4. Vuelve al proyecto original y apóyalo:
   - Repositorio oficial: <https://github.com/anomalyco/blood>
   - Dale una **estrella**, comparte esta guía y reporta fallos con un caso mínimo en <https://github.com/anomalyco/blood/issues>.
   - Consulta el [changelog oficial](https://blood-lang.org/changelog) de vez en cuando.

## Ejercicios para practicar

| Nivel | Ejercicio | Dónde |
|---|---|---|
| Fácil | Añade `potencia(base: u64, exp: u64) -> u64` con un `loop` con estado | `basicos.blood` |
| Fácil | Añade un test que lea `config.json` ausente y devuelva 25 | `recetas.blood` |
| Fácil | Añade el comando `deshacer <id>` a la CLI de tareas | `tareas/modelo.blood` + `main.blood` |
| Medio | Escribe `es_palindromo(s: str) -> bool` y pruébalo con `assert` | `efectos.blood` |
| Medio | Añade `@derive(std.Json)` a `Punto` y comprueba `encode`/`decode` | `basicos.blood` + `datos.blood` |
| Medio | Escribe un property test de que `contar_palabras` nunca devuelve más entradas que palabras | `recetas.blood` |
| Medio | Añade `borrar <id>` y la salida `--json` con `std.json.format_pretty` | `tareas/` |
| Avanzado | Cambia `race` por `race_ok` y añade un brazo que falle | `concurrencia.blood` |
| Avanzado | Añade `NonEmptyVec` a una función tuya para que el tipo impida listas vacías | `novedades.blood` |

Para cada ejercicio: edita, ejecuta `blood test` y termina con `blood check` y `blood lint`.

## Mapa del repositorio

```text
blood-guia-es/
  README.md              ← portada e índice
  RUTA.md                ← esta ruta de aprendizaje
  ANEXO.md               ← referencia rápida para enlazar desde otros repos
  CONTRIBUTING.md        ← cómo contribuir a la guía
  docs/                  ← capítulos 01 a 11
  ejemplos/guia/         ← paquete Blood con 19 tests (todo el código de los capítulos)
  ejemplos/tareas/       ← proyecto final: CLI de tareas con JSON (2 tests)
  ejemplos/cli/          ← CLI de archivo o stdin (1 test)
  LICENSE                ← MIT
```

## ¿Te sirvió? Vuelve al repositorio oficial

Esta guía es independiente y de comunidad. Si te sirvió para aprender Blood, la mejor forma de apoyar al creador es usar el lenguaje y pasar por:

👉 **<https://github.com/anomalyco/blood>** — dale una estrella, abre issues con tus hallazgos y consulta la documentación oficial.

También puedes enlazar esta guía desde tus notas, cursos o repositorios usando el [ANEXO](ANEXO.md).
