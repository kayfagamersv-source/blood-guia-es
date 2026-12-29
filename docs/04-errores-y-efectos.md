# 04 · Errores y efectos

Blood separa dos ideas que en otros lenguajes se mezclan: los **fallos** (`fails { E }`) y los **servicios/efectos** (`needs { S }`). Los ejemplos de esta página están en [`ejemplos/guia/errores.blood`](../ejemplos/guia/errores.blood) y [`efectos.blood`](../ejemplos/guia/efectos.blood).

## Fallos: `fails`, `fail`, `?`, `??`

```blood
@derive(Copy, Eq, std.Show)
pub struct Limite { pub max: u64 }

pub fn validar_edad(edad: u64) -> u64 fails { Limite } {
    if edad > 120 {
        fail Limite { max: 120 }
    }
    edad
}
```

- `fails { E }` declara los tipos de error que la función puede lanzar. Un tipo de error es una `struct` o `enum` normal (con `Discard`, p. ej. `@derive(Copy)`); no vale `str`.
- `fail E { .. }` (o `fail .Variante`) lanza un fallo. Si el tipo es único en la firma, la variante se infiere.
- `?` propaga el fallo al llamador. Dentro de un `test`, `?` hace fallar el test con ese error.
- `??` sustituye **cualquier** fallo (o un `.None`) por un valor por defecto:

```blood
pub fn validar_edad_o(edad: u64, por_defecto: u64) -> u64 {
    validar_edad(edad) ?? por_defecto
}
```

- `fails` va **después** de `needs` y del retorno: `fn f(x: T) -> U needs { S } fails { E }`.

## `try` / `catch`

```blood
pub fn describir_edad(edad: u64) -> str {
    let valida = try {
        validar_edad(edad)?
    } catch {
        Limite { max } => {
            return "La edad no puede superar $max"
        }
    }
    "Edad registrada: $valida"
}
```

- `try { ... } catch { ... }` es una expresión. Cada brazo nombra un fallo o variante; `|` combina patrones.
- Hay que cubrir todos los fallos que el cuerpo pueda lanzar, o terminar con `_ => ?` (repropagar) o `_ => valor`.
- Las guardas en `catch` deben ser puras (sin mutar ni mover).
- `try f()` (sin `catch`) convierte el resultado en un `Result<T, E>`.
- Un `catch` que se traga un error sin usarlo (`_ => ()`, `_ => ""`) produce avisos `SilentCatch` / `EmptyCatchSwallow`.
- Un `main` que no captura un fallo imprime solo `blood failure:`; captura y muestra un mensaje propio para una mejor experiencia.

## `Option` y `Result`

```blood
pub fn dividir(a: u64, b: u64) -> Option<u64> {
    if b == 0 { .None } else { .Some(a / b) }
}

@derive(Copy, Eq, std.Show)
pub struct DivisionPorCero {}

pub fn dividir_resultado(a: u64, b: u64) -> Result<u64, DivisionPorCero> {
    if b == 0 {
        .Err(DivisionPorCero {})
    } else {
        .Ok(a / b)
    }
}
```

- `Option<T>`: `.Some(v)` / `.None`; se desarrolla con `if x is .Some(v)`, `let .Some(v) = x else { ... }`, `match`, o `?? valor`.
- `Result<T, E>`: `.Ok(v)` / `.Err(e)`; métodos útiles `.is_ok()`, `.is_err()`, `.ok()`, `.err()`; `?` sobre un `Result` en una función que devuelve `Result` hace *early return* con `.Err(e)`.
- `?` sobre un `Option` solo funciona en funciones que devuelven `Option`.
- En tests y funciones con `fails`, `?` sobre un fallo lo propaga; no hace falta declarar `fails` en un `test`.

## Servicios y `provide`

```blood
pub fn tamano_pagina() -> u64 needs { std.sys.Fs } {
    let texto = std.sys.Fs.read_text("pagina.txt") ?? ""
    std.num.parse_u64(texto.trim()) ?? 25
}
```

- Todo lo que está fuera del programa (sistema de archivos, reloj, red, entorno, stdio…) es un **servicio** que se declara en `needs { ... }`.
- En `main` o en un `test` se conecta la implementación real o simulada con `provide { Capa } { ... }`:

```blood
test "leer un archivo simulado" {
    provide { std.sys.MemFs } {
        assert tamano_pagina() == 25
        guardar_pagina(50)?
        assert tamano_pagina() == 50
        assert std.sys.Fs.read_text("pagina.txt")? == "50\n"
    }
}

test "reloj fijo y entorno de prueba" {
    provide { std.sys.Clock.Fixed } {
        assert std.sys.Clock.now() == 0
    }
}
```

- `std.sys.MemFs` es un sistema de archivos en memoria, fresco en cada bloque `provide`.
- Capas útiles de prueba: `std.sys.Clock.Test` (avanza con `Clock.Test.advance(...)`), `std.sys.Clock.Fixed`, `std.sys.Env.Test`, `std.sys.Stdio.Capture` (`stdout_text()`, `feed_text(...)`), `std.sys.Stdio.Null`, `std.sys.Random.Fixed`.
- `provide { std.sys.Host }` conecta todos los servicios reales del anfitrión en un `main` (útil para prototipos); prefiere el servicio más concreto que necesites.
- El `provide` de raíz (`main`, tests) puede conectar capas del anfitrión; una función auxiliar que quiera usar `std.sys.Fs` debe declararlo en `needs`.
- Los servicios también son interfaces abiertas: puedes escribir tus propias capas (`layer MiServicio.Mock: MiServicio`) y sustituirlas en tests.

### Servicios más usados

| Servicio | Para qué | Capas de prueba |
|---|---|---|
| `std.sys.Fs` | Leer/escribir archivos, listar, directorios | `std.sys.MemFs`, `std.sys.Fs.Empty` |
| `std.sys.Stdio` | `write_out`, `eprintln`, `read_in` | `Stdio.Capture`, `Stdio.Null`, `Stdio.BrokenPipe`, `Stdio.Full` |
| `std.sys.Clock` | Hora y sueño | `Clock.Test`, `Clock.Fixed` |
| `std.sys.Env` | Variables de entorno y argumentos (`std.os.args()`) | `Env.Test` |
| `std.sys.Process` | Ejecutar procesos | `Process.Test`, `std.sys.spawn_io` |
| `std.sys.Random` | Números aleatorios | `Random.Fixed` |
| `std.tasks.Tasks` | Tareas, `all`, `race`, `par_for` | `Tasks.Deterministic` |

## `defer` y `errdefer`

- `defer acción` se ejecuta al salir del bloque (por caída normal, `return`, `?`, `fail`, `break`, `continue`), en orden inverso. Los *traps* no ejecutan `defer`.
- `errdefer acción` solo se ejecuta si se sale con un fallo. No puede fallar.
- Ejemplo típico con descriptores:

```blood
fn escribir(path: str, line: str) -> () needs { std.sys.Fs } fails { std.sys.IoError } {
    let fd = std.sys.Fs.open(path, std.sys.OpenHow.Truncate)?
    defer std.sys.Fs.close_quiet(move fd)
    std.sys.Fs.write_all(fd, line)?
}
```

- Si un `defer` usa `?` y la salida ya llevaba un fallo, gana el fallo original.

## Diagnósticos frecuentes

| Código | Significado | Arreglo |
|---|---|---|
| `unhandled_failure` | Llamas a algo que falla y no lo manejas | Añade `?` (y `fails`), `?? valor`, o `try`/`catch` |
| `convention_mismatch` | Pasas un préstamo a un parámetro `move`/`mut` | Escribe `move x` / `mut x` en la llamada, o `.clone()` |
| `linear_copy` | Intentas copiar un valor no `Copy` | Mueve, presta o `.clone()` explícitamente |
| `service_wiring` / `missing_provider` | Usas un servicio sin `needs` o sin `provide` | Declara `needs { S }` o añade la capa al `provide` |
| `untyped_literal` | Un literal numérico no tiene tipo por contexto | Anota la variable (`let n: u64 = 0`) o el sufijo (`1u64`) |
| `invalid_pattern_guard` | Una guarda muta, mueve o llama a algo con `needs` | Saca el efecto fuera de la guarda |
| `unreachable_catch_arm` | Un brazo de `catch` no puede coincidir | Revisa el tipo del error o bórralo |

## Siguiente paso

[05 · Datos y stdlib](05-datos-y-stdlib.md).
