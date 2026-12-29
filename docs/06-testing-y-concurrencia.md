# 06 · Testing y concurrencia

Ejemplos verificados en [`ejemplos/guia/propiedades.blood`](../ejemplos/guia/propiedades.blood) y [`concurrencia.blood`](../ejemplos/guia/concurrencia.blood).

## Tests básicos

```blood
test "suma" {
    assert 2 + 2 == 4
}
```

- Un `test "nombre" { ... }` vive en el mismo archivo que el código o en un archivo hermano (`*_tests.blood`, `*_spec.blood`, `tests.blood`).
- `assert condición` falla el test si es falsa y muestra los valores cuando puede.
- Dentro de un test se pueden usar `?`, `provide`, `defer` y cualquier función del paquete; los tests **no necesitan declarar `fails`**.
- `blood test -k texto` filtra por nombre; `--list` solo lista; `--tag` / `--skip-tag` filtran por etiquetas.
- Atributos útiles: `@tag("lenta")`, `@skip("motivo")`, `@timeout(ms: 500)`, `@target(os: "windows")` (también `linux`, `macos`, `wasm`).
- Si ningún test coincide, `blood test` termina con código `2`.

Ejemplo del paquete `hello`:

```blood
test "greets" {
    assert greet() == "hello from hello\n"
}
```

## Tests con servicios simulados

```blood
test "leer un archivo simulado" {
    provide { std.sys.MemFs } {
        assert tamano_pagina() == 25
        guardar_pagina(50)?
        assert tamano_pagina() == 50
        assert std.sys.Fs.read_text("pagina.txt")? == "50\n"
    }
}
```

- Cada `provide` crea estado nuevo (el `MemFs` empieza vacío).
- `std.sys.Stdio.Capture` captura la salida: `Stdio.Capture.stdout_text()?`; `Clock.Test` empieza en 0 y se controla con `Clock.Test.advance(...)`; `Env.Test.set("MODE", "test")`.
- `std.test.TempDir.with_prefix("x")?` crea un directorio temporal real cuando necesitas el sistema de archivos de verdad; ciérralo con `defer std.test.TempDir.close_quiet(move t)`.

## Property-based testing

Un test con parámetros `(seed: u64, mut random: std.Tape)` se ejecuta con varias semillas (por defecto 0–7) y recibe un generador `random`:

```blood
pub fn paginas(filas: u64) -> u64 {
    (filas + 24) / 25
}

test "todas las filas caben en las páginas" (seed: u64, mut random: std.Tape) {
    let filas = random.pick(1000)
    assert paginas(filas) * 25 >= filas
}
```

- `random.pick(n)` devuelve un `u64` en `0..n`; también hay `t.draw<T>()`, `t.uint_span(lo, hi)`, `t.vec(max, elem)` (según `verify` / `std.Tape`).
- Si el test falla, Blood **encoge** (*shrink*) la entrada a un ejemplo mínimo e imprime un token `--replay` para reproducirlo:

```powershell
blood test --replay bt1_...
blood test --fuzz 100          # búsqueda de fallos con N candidatos (motor VM)
blood test --seeds 0:100       # barrido de semillas
blood test --seed 3            # una semilla concreta
```

- En el paquete `verify` (oficial) hay `verify.property(seed:, trials:) { mut t => ... }`, `verify.check`, `verify.compare` (diferencial con shrinking) y `Model<S, A>` para *model checking* de sistemas con estado (`explore`, `liveness`, `conform`, `linearizable`). Añádelo con `blood pkg add verify --test` (o como `test_deps`) y consulta `blood guide testing`.

## `blood test` en detalle

| Flag | Efecto |
|---|---|
| `TARGET...` | Ejecuta tests de un archivo/símbolo; sin objetivo, todo el workspace |
| `-k TEXTO` | Filtra por texto del nombre |
| `--list` | Lista sin ejecutar |
| `--engine vm \| native` | Intérprete BIR o código nativo (por defecto nativo) |
| `--dev` / `--release` | `-O0` (por defecto) o `-O3` |
| `--asan`, `--tsan`, `--ubsan`, `--guard` | Comprobaciones de memoria/hilos/límites extra |
| `--seeds START:COUNT`, `--seed N` | Barrido o semilla concreta para tests con `seed` |
| `--fuzz N\|Ns` | Búsqueda aleatoria de fallos (VM) |
| `--replay TOKEN` | Reproduce un fallo concreto |
| `--trace TEST` | Traza de un caso VM (frames y últimos eventos) |
| `--show-output`, `--slowest N` | Muestra salida de `dbg` / los N más lentos |
| `--failed`, `--last` | Reejecuta fallos guardados / último informe |

Los tests que no pueden haber cambiado desde la última ejecución se muestran como `cached` y no se reejecutan. `blood test --update` es la única forma de que un test modifique fuentes (actualiza *snapshots*); no lo uses sin querer.

## Concurrencia estructurada

Blood tiene tareas dentro de un ámbito léxico (`std.tasks`). Las dos construcciones más útiles son `race` y `all`:

```blood
test "la réplica más rápida responde primero" {
    provide { std.tasks.Tasks.Deterministic } {
        let origen = race {
            { std.tasks.sleep(std.time.millis(40))?; "primaria" },
            { std.tasks.sleep(std.time.millis(10))?; "réplica" },
        }
        assert origen == "réplica"
    }
}

test "all une dos brazos" {
    provide { std.tasks.Tasks.Deterministic } {
        let (a, b) = all { 2u64 + 2, 3u64 * 3 }
        assert a == 4 && b == 9
    }
}
```

- `race { brazo, brazo }` se queda con el primer resultado, cancela a los demás y espera a que terminen. Si un brazo falla, se propaga el fallo.
- `all { a, b }` ejecuta los brazos en paralelo y devuelve una tupla con sus resultados.
- `race_ok` se queda con el primer éxito; los fallos no cancelan a los hermanos, y si todos fallan se lanza el primer error en orden de código.
- `provide { std.tasks.Tasks.Deterministic }` hace la planificación cooperativa determinista en tests: el sueño (`sleep`) avanza el reloj virtual y el resultado no depende de la máquina.
- En código nativo, `std.tasks.PoolTasks` (u otras capas de `Tasks`) ejecuta en varios núcleos; `par_map`, `par_for`, `par_for_chunks_mut` reparten trabajo.
- `fork`/`scope` lanzan tareas con handles `Task<T, E>` que se unen con `Task.join(move t)`. Las capturas deben ser `Shareable`; los valores no copiables se transfieren con `Channel` o `Shared<T>` (`x.share()` dentro de `fork`).
- Un ámbito espera a todas sus tareas antes de devolver, incluso si hay cancelación o error.

Para más detalle: `blood guide concurrency` y [`skills/blood/examples/concurrency.blood`](https://github.com/anomalyco/blood/blob/dev/skills/blood/examples/concurrency.blood).

## Rendimiento y perfilado

```powershell
blood bench                       # banco de pruebas del paquete
blood profile guia.main           # diagnóstico de rendimiento en una pantalla
blood test --release --slowest 10 # los 10 tests más lentos en -O3
blood build mi_app.main -o app --release
```

- `blood build` admite `--release`, `--opt`, `--lto`, `--pgo`, `--dev`, `--emit exe|dylib|cdylib|staticlib|ir`, `--target TRIPLE`.
- `@budget(max_heap_allocs: 0)` en un test comprueba que un camino no asigna memoria en el montón.
- `blood guide perf` explica SIMD, `@overflow(wrap)` (solo *wrap*) y cómo detectar clones ocultos.

## Siguiente paso

[07 · Recetas](07-recetas.md).
