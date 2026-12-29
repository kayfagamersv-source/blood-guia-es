# 08 · Trampas y recursos

## Diferencias que sorprenden al principio

| Si vienes de… | En Blood escribe | No escribas |
|---|---|---|
| Rust / Go | `let i: u64 = 0` (mutable por defecto) | `let mut i = 0` |
| Rust | `@derive(Copy)`, `linear struct` | `copy struct` |
| C++ / Java | `pub`/`priv` en ítems y campos | nombres con `_` para simular privado |
| Python | `continue(i + 1, acc)` para `loop` con estado | `recur(...)` |
| JS / Python | `"$nombre"`, `"${obj.campo + 1}"` | `"$obj.campo"`, `+` entre cadenas |
| C | `v.len()`, `s.len()`, `m.len()` | `s.len` (sin paréntesis) |
| Rust | `.Some(x)`, `.None`, `.Ok(x)`, `.Err(e)` | `Option.Some { value: x }` |
| Java | `std.u64.MAX`, `fail .BadInput` | `u64::MAX`, `fail MyError.BadInput` |
| Rust | `if x is .Some(v)`, `let .Some(v) = x else { ... }` | `match` de dos ramas para todo |
| Rust | `fn f(x: T) -> U needs { S } fails { E }` | `needs`/`fails` antes de `-> U` |
| JS | `'a'`, `'\n'`, `'\t'` | `10u8`, `13u8`, `b'x'` |
| C | `std.sys.Stdio.write_out(s)?` (con `needs { std.sys.Stdio }`) | `std.os.print` (FFI) |
| C | `pub fn main() -> u8` para código de salida | `std.os.exit(1)` (FFI) |
| Go | `std.os.args()[0]` es el primer argumento | `args[1]` como en C |
| Go | `v.get_cloned(i)` (`Option<T>`) o `v.get(i)` (falla `NotFound`) | confundir `get_view` con una copia |
| C | `std.mem.take`/`replace`, `defer`/`errdefer` | liberar a mano en cada `return` |

## Trampas frecuentes

### Variables y tipos

- **`let` es mutable por defecto** hasta que se presta. `let mut` es un error de sintaxis (`OldSyntax`).
- **Los literales numéricos sin contexto no tienen tipo** (`untyped_literal`): anota `let n: u64 = 0`, `2u64 + 2`, o deja que el tipo del parámetro/campo lo fije.
- **Un `if`/`match`/bloque es una expresión**: la última línea sin `;` (o con `;` opcional) es el valor. Un `{}` vacío es `()`.
- **Una sentencia por línea**; `;` es opcional. `//` y `///` son los únicos comentarios; `/* */` se rechaza.
- **Los `struct` no pueden contenerse a sí mismos en línea**; usa `Vec`, `Box<T>` u otra indirección. `Option` sola no rompe el ciclo.
- Los campos de un struct pueden tener valores por defecto y `..otro` copia el resto; los structs vacíos se escriben `struct Marca {}` y se construyen `Marca {}`.

### Cadenas, texto y bytes

- `str` se pasa como préstamo (`view str`). Para **guardar** uno en una colección necesitas `.clone()` o consumir el contenedor con `for p in move vector` (y que `vector` sea tuyo, p. ej. un parámetro `move` o un `let` local).
- `"$obj.campo"` no interpola el campo: escribe `"${obj.campo}"`.
- `s[a..b]` hace *trap* si `a` o `b` no caen en una frontera UTF-8 válida; usa `.chars()` o `std.text.decode_char` para recorrer texto.
- `str` no se concatena con `+`; usa interpolación, `std.text.join`, o `bytes.push_str`.
- `std.bytes.Bytes` crece y se convierte con `.to_str()` (que falla `Malformed` si no es UTF-8) o `Bytes.into_vec(move b)`.

### Ownership

- Los parámetros se **prestan**; si la función guarda o devuelve el valor, recíbelo por `move` o llama a `.clone()`.
- `mut` y `move` se escriben **en la llamada**: `bump(mut n)`, `procesar(move datos)`. En métodos como `v.push(x)` el receptor ya aporta su `mut`.
- `for x in move xs` exige que `xs` sea tuyo en esa función (un `let`, un parámetro `move` o un campo de uno). Si `xs` es un préstamo, itera sin `move` y clona lo que necesites conservar; o vacíalo con `std.mem.take(mut xs)`.
- `for x in mut xs` prohíbe usar `xs` dentro del cuerpo (aliasing).
- Los closures son de segunda clase: no capturan estado guardado; para tareas usa `fork`/`all`/`race` con las reglas de `Shareable`.
- `[T]` (slice prestado) no tiene `.to_vec()` en todas partes; `.to_owned()` es para vistas (`view T`) y `.clone()` para dueños. Si dudas, mira el diagnóstico: Blood sugiere la conversión exacta.

### Errores y efectos

- `fails` va **después** de `needs` y del tipo de retorno.
- Un tipo de error debe cumplir `Discard` (lo más simple: `@derive(Copy)`); `str` no es un tipo de error.
- `?` en un test falla el test con ese error; no hace falta declarar `fails` en tests.
- `??` se traga **todos** los fallos posibles de la expresión, no solo uno: si quieres distinguirlos, usa `try`/`catch`.
- Un `catch` debe cubrir todos los fallos o terminar con `_ => ?` / `_ => valor`; `SilentCatch` avisa si te tragas errores con `_ => ()`.
- Las guardas (`pat if cond`) deben ser puras: nada de mutar, mover, `fail` ni llamadas con `needs`.
- `defer` se ejecuta al salir ordenadamente (incluidos `?`, `fail`, `break`, `continue`), pero **no** ante un *trap*. `errdefer` solo en salida por fallo y no puede fallar.
- `provide { std.sys.Host }` solo se permite en el `main` del paquete raíz; una función normal declara `needs { std.sys.Fs }` etc. Si un helper usa un servicio, decláralo en su `needs` aunque el `main` lo provea.
- Los servicios de un `provide` se ordenan solos por dependencias y se destruyen en orden inverso.

### Tests

- Si `blood test` no encuentra ningún test, sale con código **2** (no es un 0 silencioso).
- Los tests de archivos que no han cambiado pueden marcarse `cached`; usa `--dev`/`--release` o edita el archivo para forzar.
- `blood test --update` puede modificar fuentes; no lo uses por accidente.
- Los property tests con `(seed: u64, mut random: std.Tape)` corren por defecto en VM con las semillas 0–7; `--engine native` no soporta todas las funciones de VM (fibras, `--fuzz`, `--trace`).
- `blood test` y `blood check` **no** editan tus archivos (salvo `--fix` en lint y `--update` en test).

### Lint y compilación

- `blood lint` avisa de exports públicos que solo usan los tests (`unwired_export`): conéctalos desde `main` o márcalos `priv`.
- `@derive(Copy)` en structs que solo contienen valores copiables evita el aviso `unmarked_copy`; si quieres que sean *move-only*, usa `linear struct` o una entrada en `blood-lint.json`.
- Sin Clang/`lld-link`, `blood build`, `blood run` y `blood test` nativo fallan al enlazar; `blood test --engine vm` sí funciona.
- `dbg(expr)` imprime a stderr en builds nativos de desarrollo, pero se elimina en `--release` y en Wasm; en dependencias externas está prohibido (usa `std.Log`).

## Límites actuales (v0.0.26)

- **Pre-alpha:** sin compatibilidad hacia atrás antes de 1.0. Cada versión puede romper firmas, enums y comportamiento (revisa `UPGRADE.md` y `api-diff.txt` de cada release; `blood rewrite --to X.Y.Z` ayuda a migrar en macOS/Linux).
- **Cripto y TLS sin auditar** (`std.crypto`, `pkg/tls`, `pkg/jwt`, `pkg/kzg`, etc.): no usar en producción.
- **El chequeador de ownership tiene huecos conocidos** documentados en `.github/SECURITY.md` del repositorio oficial.
- **Windows es experimental** en 0.x: el compilador, `std` y la CLI funcionan, pero la UI de escritorio (`pkg/ui`) y las suites completas no se han vuelto a probar desde la reescritura del store. Windows on ARM64 solo compila de forma cruzada.
- **No hay traits objects** (`dyn`); usa enums o genéricos. Los closures almacenados (`fn(..)`) no capturan.
- **`Map`/`Set` no son HashDoS-safe**; usa `std.SecureMap` con claves no confiables.
- **El repositorio no acepta pull requests externos**, pero sí reportes de errores e ideas en issues.
- En Windows, `blood toolchain install/default` y `blood update` aún no descargan versiones; hay que ejecutar el instalador.

## Recursos oficiales

| Recurso | Enlace |
|---|---|
| Repositorio | <https://github.com/anomalyco/blood> |
| Web | <https://blood-lang.org> |
| Changelog y descargas | <https://blood-lang.org/changelog> · [GitHub Releases](https://github.com/anomalyco/blood/releases) |
| Guía oficial | [`docs/guide/README.md`](https://github.com/anomalyco/blood/blob/dev/docs/guide/README.md) |
| Ejemplos oficiales | [`examples/README.md`](https://github.com/anomalyco/blood/blob/dev/examples/README.md) |
| Skill para agentes | [`skills/blood/SKILL.md`](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md) |
| Referencia del lenguaje | [`skills/blood/references/language.md`](https://github.com/anomalyco/blood/blob/dev/skills/blood/references/language.md) |
| Errores y trampas | [`references/errors.md`](https://github.com/anomalyco/blood/blob/dev/skills/blood/references/errors.md), [`references/traps.md`](https://github.com/anomalyco/blood/blob/dev/skills/blood/references/traps.md) |
| Paquetes oficiales | [`pkg/`](https://github.com/anomalyco/blood/tree/dev/pkg) y [`references/packages.md`](https://github.com/anomalyco/blood/blob/dev/skills/blood/references/packages.md) |
| Guía de Windows | [`docs/windows-bootstrap.md`](https://github.com/anomalyco/blood/blob/dev/docs/windows-bootstrap.md) |
| Issues | <https://github.com/anomalyco/blood/issues> |
| Seguridad | [`.github/SECURITY.md`](https://github.com/anomalyco/blood/blob/dev/.github/SECURITY.md) |

En español tienes el resumen del changelog y las novedades de la v0.0.26 en [09 · Novedades y actualizaciones](09-novedades.md), y un proyecto completo en [10 · Proyecto práctico](10-proyecto-tareas.md).

## Comandos integrados de ayuda

```powershell
blood guide list
blood guide overview
blood guide language
blood guide effects
blood guide ownership
blood guide testing
blood guide packages
blood guide concurrency
blood guide std
blood guide traps
blood show <símbolo> --docs
blood map --sig 'std.*<algo>*'
```

## Cómo seguir apoyando al proyecto

1. Dale una **estrella** a <https://github.com/anomalyco/blood>.
2. Comparte esta guía y el lenguaje con tu comunidad.
3. Si encuentras un fallo, reduce un caso mínimo y ábrelo en issues con tu versión (`blood --version`) y tu sistema.
4. Prueba Blood en herramientas pequeñas y cuenta tu experiencia: es la mejor forma de ayudar a un proyecto pre-alpha a madurar.
